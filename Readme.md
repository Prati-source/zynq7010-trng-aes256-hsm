

# Real-Time 250 Mbps Hardware AES-256-GCM + Physical TRNG Pipeline on Zynq-7010

An end-to-end hardware-software cryptographic RF acquisition and telemetry pipeline engineered from scratch on an **AMD/Xilinx Zynq-7010 (`xc7z010clg400-1`, Red Pitaya STEMlab 125-14)**.

Every incoming `31.25 MSPS` (`8-bit` MSB) ADC sample stream is framed into **`32,764-byte` (`8,191-word`)** packets, encrypted and authenticated in real time at **`250.0 Mbps`** using custom `Verilog` **`AES-256-GCM`** (`GF(2^128)` `GHASH`) seeded by an on-chip **Ring-Oscillator `TRNG` + `SHA-256` conditioner**, transferred via **cyclic Scatter-Gather `AXI DMA`** into carved `DDR3` (`mem=480M`), and streamed by a **`2.19 MB` static `Rust` (`Tokio`)** server to a real-time browser **`WebCrypto` dual oscilloscope**.

---

## Why This Matters & What It Accomplishes

Modern drones, satellites, medical devices, and industrial sensors rely on high-speed analog-to-digital converters (ADCs) that generate massive streams of raw sensor data every second. Securing that data normally forces engineers into a painful trade-off: **encrypting it in software slows the system to a crawl, while leaving it unencrypted exposes live sensor feeds to eavesdropping and tampering.**

This project solves that bottleneck directly in silicon on a single, low-cost chip (`Zynq-7010`):

* **Zero-Lag Hardware Security (`250 Mbps` Line Rate):** Instead of burdening the main processor with heavy math, custom digital logic encrypts and digitally signs every single sensor packet the instant it leaves the ADC—running **10× faster** than the chip's onboard ARM processor could ever achieve in software.
* **Instant Tamper & Spoofing Detection:** Every `1.05 milliseconds`, the hardware attaches an unforgeable cryptographic seal (`GHASH` tag) and a fresh true-random number generated from physical chip noise. If an attacker alters even a single bit in transit—or tries to replay old data—the receiver rejects it immediately with zero leaked information.
* **Self-Destructing Hardware Key Protection:** Secret encryption keys are generated inside the chip's silicon fabric and protected by a "read-once" hardware vault that automatically erases itself if accessed improperly, preventing software malware from stealing keys from memory.
* **Proven Real-World Readiness:** Rather than stopping at a theoretical simulation, the entire pipeline is verified on physical hardware streaming live radio-frequency waveforms into a standard web browser with zero errors.

---

## Engineering Milestones & Deep-Dive Logs


| Phase | Subsystem | Key Technical Proof | Repository / Docs |
| :--- | :--- | :--- | :--- |
| **Phase 1** | **Dual-Source Physical TRNG (16-RO + ADC)** | `0.9056 – 0.9315 bits/bit` min-entropy (**NIST SP 800-90B**) & `188 / 188 PASS` (**SP 800-22**) at `15.63 Mbps`. | [`Dual Source TRNG`](trng_sha_conditioner.md) |
| **Phase 2a** | **On-Chip `RCT/APT` Health Guard & `SHA-256`** | `1.000000 bit/bit` (`256 / 256` Full Entropy), `188 / 188 SP 800-22 PASS`, `0` hard faults across `40.96M` windows at `7.8125 Mbps`. | [`Dual Source TRNG + Health Guard`](trng_sha_conditioner.md) |
| **Phase 2b** *(This Repo)* | **Full `250 Mbps` `AES-256-GCM` RF Pipeline** | Real-time `31.25 MSPS` ADC encryption + `GF(2^128)` `GHASH` + Read-Once Vault (`125.00 MHz`, `1.719 W`), `Rust` DMA & `WebCrypto` scope. | **Current Repository** |
| **Phase 3** *(Next)* | **`NIST FIPS 203` `ML-KEM-768` (`PQC`)** | On-chip post-quantum key encapsulation utilizing `80 / 80` free `DSP48E1` slices (`eliminating PS key readout`). | *In Design* |


---

## Live Silicon Demo (`WebCrypto` Dual Oscilloscope)

https://github.com/user-attachments/assets/2fad51a8-c1d0-4b2c-b53c-5c556e95bae0

> **Demo Video:** [`assets/zynq7010_aes256gcm_demo.mp4`](assets/zynq7010_aes256gcm_demo.mp4)  
> *Note: View 2 plots real-time `8-bit` MSB-quantized ADC samples (`adc_dat_0[13:6]`, `7.8 mV/LSB` at `31.25 MSPS`) decrypted directly in the browser via `WebCrypto`.*
>
> 1. **Wrong-Key Rejection (`0:01 – 0:07`):** Left scope displays raw `AES-256-GCM` ciphertext noise; `2,725` `GHASH` authentication failures (`TAG FAIL`) are rejected with `0` leaked plaintext bytes.  
> 2. **Instant `256-Bit` TRNG Key Lock (`0:10 – 0:13`):** Pasting the live session key drops `GHASH` errors to `0`, saturates the **`100BASE-TX` Ethernet link at `~95.8 Mbps`** (`100 µs` WebCrypto decryption), and recovers the clean `8-bit` RF sine wave (`-65 .. +59`).  
> 3. **Real-Time Generator Tracking (`0:15 – 0:30`):** Opening WaveForms side-by-side and adjusting amplitude (`500 mV → 200 mV → 500 mV`) and waveform shape (**Sine → Triangle**) updates the decrypted trace instantaneously across `14,500+` verified frames (`0` tag errors).

---

## Key Verified Benchmarks (`Real Zynq-7010 Silicon`)

| Metric | Measured Result | Verification Method |
| :--- | :--- | :--- |
| **Cryptographic Core Peak Capacity** | **`326.5 Mbps`** (`40.82 MB/s`) | `128 bits / 49 cycles` at `125.00 MHz` (`FCLK_CLK0`) |
| **Live `PL` `ADC → AES-GCM → DMA` Rate** | **`250.0 Mbps`** (`31.25 MSPS × 8b`) | Continuous `DECIM_FACTOR = 4` `4×8-bit` MSB packing |
| **On-Board `ARM Cortex-A9` Loopback** | **`132.9 – 164.9 Mbps`** | `100.0 MiB` (`3,200` frames) captured in `6.31 s` (`0` `GHASH` errors) |
| **Off-Board Ethernet (`100BASE-TX` Link)** | **`~96.0 Mbps`** (`100%` wire saturation) | Live streaming to Chrome/Edge `WebCrypto` dual oscilloscope |
| **Setup & Hold Timing Closure (`125.00 MHz`)** | **`WNS = +0.037 ns`, `WHS = +0.029 ns`** | `0` failing endpoints across `40,458` setup & `40,378` hold paths |
| **On-Chip Power & Junction Temp** | **`1.719 W`** (`44.8 °C`) | `40.2 °C` thermal margin with dual ADCs + crypto active |
| **Host `Rust` Daemon Footprint** | **`2.19 MB` RSS** (`0.5%` RAM) | Lock-free `/dev/mem` cyclic `AXI DMA` descriptor polling |

---

## Throughput Hierarchy & Host Resource Telemetry

### 1. End-to-End Bottleneck Analysis (PL -> ARM -> Ethernet)

Because the Programmable Logic (`PL`) pipeline generates authenticated `32,764-byte` packets deterministically at **`250.0 Mbps` (`31.25 MSPS × 8-bit`)**, end-to-end streaming rate is governed strictly by the narrowest downstream transport stage—never by the cryptographic hardware:

| Pipeline Stage | Measured Throughput | Governing Hardware / OS Bottleneck | Behavior Under Saturation |
| :--- | :---: | :--- | :--- |
| **1. `PL` Cryptographic Core** (`125.00 MHz`) | **`326.5 Mbps`** (`Peak`)<br>**`250.0 Mbps`** (`Live ADC`) | Fixed `DECIM_FACTOR = 4` `4×8-bit` ADC sample packing (`128b / 49 cyc` AES-GCM). | Runs continuously with `0` backpressure stalls and `0` timing violations. |
| **2. On-Board `ARM Cortex-A9` Loopback (`lo`)** | **`132.9 – 164.9 Mbps`** | **`667 MHz` Dual-Core Cortex-A9 Kernel TCP/Syscall Limit:** Dispatching single `32 KB` WebSocket frames (`~610–955` syscalls/s) saturates Linux `sk_buff` copies and `NET_TX_SOFTIRQ` (`~27.5% si`). | Cyclic `AXI DMA` ring cleanly overwrites unread `32 KB` descriptors between frames; `100%` of delivered packets pass `GHASH`. |
| **3. Off-Board Local WebView (`100BASE-TX`)** | **`~96.0 Mbps`** | **Physical `100 Mbps` Ethernet Wire Ceiling:** `100BASE-TX` link overhead (`Ethernet + IPv4 + TCP + WebSocket` framing) caps TCP payload at `~95.8 Mbps` (`100%` wire saturation). | Browser `WebCrypto` decrypts every arriving packet in `~100 µs` with `0` `GHASH` errors; skipped frames are tracked via hardware `pkt_cnt`. |

### 2. Host CPU & Kernel Overhead (adc_to_dma @ 667 MHz Cortex-A9)

Measured via `top` during sustained `160+ Mbps` WebSocket streaming (`~610–955` single `32,764-byte` packets/sec, `0%` CPU cycles spent on cryptography):

| Metric | Measured Value | Architectural Breakdown |
| :--- | :---: | :--- |
| **Total Process CPU (`adc_to_dma`)** | **`104.8% – 132.1%`** *(of `200%` 2-core max)* | Lock-free `DMA` polling thread pins Core 0 (`100%`) for sub-1.1 ms `TLAST` turnaround without IRQ jitter, while `Tokio` WebSocket I/O uses `~5%–32%` of Core 1. |
| **User-Space (`%us`)** | **`49.0% – 49.5%`** | Deterministic `O_SYNC` `/dev/mem` descriptor ring polling + `tungstenite` WebSocket frame dispatch. |
| **Kernel Syscalls (`%sy`)** | **`8.3% – 17.6%`** | Per-packet `write_all` user-to-kernel `sk_buff` copies (`32 KB` chunks). |
| **Kernel SoftIRQ (`%si`)** | **`23.5% – 27.5%`** | Linux `NET_TX_SOFTIRQ` TCP/IP checksum & packet segmentation overhead on loopback/NIC. |
| **System Idle (`%id`)** | **`9.8% – 14.7%`** | Remaining dual-core headroom (`~20%–30%` of Core 1 free for system control & telemetry). |
| **Resident Memory (`RSS`)** | **`2,196 KB` (`2.19 MB`)** | Static `Rust` binary (`0.5%` of system RAM) with zero dynamic heap churn during streaming. |

---

## System Architecture

![System Architecture](assets/aes_gsm_256_architecture.png)

### Wire Packet Format (`32,764 Bytes / 8,191 × u32 Words`)

Every `TLAST`-delimited `AXI4-Stream` packet is self-contained and independently authenticated, enabling graceful whole-packet decimation under downstream network saturation without losing cryptographic sync:

| Word Offset | Byte Offset | Size | Field | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0 .. 1` | `0x0000 .. 0x0007` | `8 B` | **`trng_salt[63:0]`** | Fresh per-packet physical TRNG entropy (`SHA-256` conditioned) |
| `2` | `0x0008 .. 0x000B` | `4 B` | **`pkt_cnt[31:0]`** | Hardware monotonic packet sequence counter (`96-bit` GCM IV = `salt \|\| pkt_cnt`) |
| `3 .. 8186` | `0x000C .. 0x7FEB` | `32,736 B` | **`ciphertext`** | `AES-256-CTR` encrypted `4 × 8-bit` signed ADC samples (`8,184` words) |
| `8187 .. 8190` | `0x7FEC .. 0x7FFB` | `16 B` | **`ghash_tag[127:0]`** | `NIST SP 800-38D` `GF(2^128)` authentication tag over `32,736 B` ciphertext |

---

## Hardware Security & RTL Engineering Highlights

* **Read-Once `AXI4-Lite` Key Vault (`0x84A3_0000`):** Latches a `256-bit` session key directly from the `SHA-256` TRNG conditioner inside `PL`. Each of the eight `32-bit` key words (`0x00..0x1C`) can be read **at most once** by software; upon the 8th read—or on any duplicate/premature read attempt—hardware immediately zeroizes the shadow register (`0x0000_0000`) and asserts `tamper_alert`.
* **Timing-Optimized `SHA-256` & `AES-256-GCM`:**
  * Uses a **`4:2` Wallace / Carry-Save Adder (`CSA`) compressor tree** in the `SHA-256` round datapath (`t1 = h + Σ1(e) + Ch + K_t + W_t`) to collapse 4 additions into a single `CARRY4` propagation chain.
  * Forces fast fabric flip-flops (`(* shreg_extract = "no" *)`) on the `W[0:15]` message schedule to eliminate `SRL16E` LUTRAM routing bottlenecks.
  * Uses an active-low `1-bit` `AND` reset interlock (`peripheral_aresetn & axi_control_reset_n`) to cleanly clear the `ADC -> TRNG -> AES-GCM` pipeline without hanging `AXI Interconnect` or `AXI DMA` handshakes.

---

## Client-Side `WebCrypto` Dual Oscilloscope (`web/encrypted_oscilloscope.html`)

The repository includes a zero-dependency single-file HTML5 Canvas dual oscilloscope (`web/encrypted_oscilloscope.html`) that receives binary `32,764-byte` WebSocket frames from the `Zynq-7010` and verifies every packet in real time (`~100 µs/frame`) using native browser **`WebCrypto` (`crypto.subtle.decrypt`)**:

* **Atomic `GHASH` Tag Verification:** Each incoming packet (`[12B Nonce || 32,736B Ciphertext || 16B GHASH Tag]`) is passed to `crypto.subtle.decrypt({ name: "AES-GCM", iv: nonce, tagLength: 128 }, cryptoKey, ctAndTag)` (backed by `BoringSSL` `AES-NI` / `PCLMULQDQ` instructions). If the key is incorrect or a single bit is altered in transit, `WebCrypto` throws an `OperationError` before releasing any plaintext bytes.
* **Side-by-Side Visualization (`60 FPS`):**
  * **View 1 (Amber):** Plots raw on-wire `AES-256-GCM` ciphertext bytes (confirming uniform cryptographic noise).
  * **View 2 (Green):** Plots `GHASH`-authenticated `8-bit` signed ADC samples (`-128 .. +127`) only after cryptographic tag verification succeeds.

---

## Silicon Verification & Vivado Implementation Signoff

### 1. Live `Zynq-7010` TRNG Key Vault & `100 MiB` Capture Log
![Live TRNG and Capture Log](assets/aes_gsm_capture_log.png)


### 2. Vivado Implementation & Power Summary (`xc7z010clg400-1`)
![Vivado Project Summary](assets/aes_gsm_vivado_summary.png)

| Resource | Used | Available | Utilization |
| :--- | :---: | :---: | :---: |
| **Slice LUTs** | `10,560` | `17,600` | **`60%`** |
| **LUTRAM** | `840` | `6,000` | **`14%`** |
| **Slice Registers (`FF`)** | `15,136` | `35,200` | **`43%`** |
| **Block RAM (`BRAM36`)** | `7` | `60` | **`12%`** |
| **`DSP48E1` Slices** | `0` | `80` | **`0%`** *(Reserved for Phase 3 ML-KEM-768)* |

### 3. Post-Route Design Timing Summary (`125.00 MHz`)
![Vivado Design Timing Summary](assets/aes_gsm_vivado_timing.png)

| Timing Check | Worst Slack | Total Negative Slack | Failing Endpoints | Total Endpoints |
| :--- | :---: | :---: | :---: | :---: |
| **Setup (`WNS`)** | **`+0.037 ns`** | `0.000 ns` | **`0`** | `40,458` |
| **Hold (`WHS`)** | **`+0.029 ns`** | `0.000 ns` | **`0`** | `40,378` |
| **Pulse Width (`WPWS`)** | **`+1.000 ns`** | `0.000 ns` | **`0`** | `16,557` |

---

## Repository Layout

* **`assets/`** - Architecture diagrams (`trng_test.png`, `trng_and_sha256.png`), Vivado post-implementation timing/utilization reports (`trng_vivado.png`, `trng_sha256_vivado.png`), live oscilloscope capture (`trng_oscilloscope.png`), and Zynq-7010 SSH execution logs (`live_silicon_execution.png`).Also other assets as ( `aes_gsm_256_architecture.png`, `aes_gsm_capture_log.png`, `aes_gsm_vivado_summary.png`, `aes_gsm_vivado_timing.png`, `zynq7010_aes256gcm_demo.mp4`).
* **`reports/`** - Verbatim official C/C++ **NIST SP 800-90B** (`official_nist_sp800_90b_report.txt`, `live_hw_sha256_sp800_90b_report.txt`) and **NIST SP 800-22** (`official_nist_sp800_22_report.txt`, `live_hw_sha256_sp800_22_report.txt` ) evaluation outputs.
* **`samples/`** - `SHA-256`-checksummed `1,000,000`-byte sequential hardware captures (`mode0_1m.bin`, `mode1_1m.bin`, `mode2_1m.bin`, and `mode2_sha256_1m.bin`) for independent NIST benchmark reproduction.
* **`web/`** - Html5 Canvas `.html` file with which the oscilllscope view was captured 

---

## Contact & Collaboration

> **Source Code & Live Hardware Walkthrough:** Complete Verilog/Vitis HLS RTL, Vivado block design, and Rust DMA firmware are available for live code review and end-to-end hardware demonstration during technical or consulting discussions.

📧 **Email:** pramodsb884@gmail.com
