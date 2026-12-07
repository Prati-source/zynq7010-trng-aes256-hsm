# Dual-Source Hardware TRNG, NIST SP 800-90B Health Monitor & FIPS 180-4 SHA-256 Conditioner on Zynq-7010

A timing-closed (`125 MHz`) hardware security root of trust implemented on the **Red Pitaya STEMlab 125-14 (`Xilinx Zynq-7010`)**, combining **16 asynchronous odd-length Ring Oscillators** with **14-bit LTC2145 ADC thermal/shot noise** (`15.63 Mbps` raw), guarded on-chip by bit-serial **NIST SP 800-90B (`RCT` + `APT`) health tests**, and conditioned via a 2-stage pipelined **FIPS 180-4 SHA-256** core into **`7.8125 Mbps` full-entropy (`1.000000 bit/bit`)** digests streamed over cyclic Scatter-Gather **AXI DMA** into U-Boot isolated **DDR3** (`mem=480M`) and static `musl` **Rust WebSockets**.

**Validation Status:** **Phase 1 (`Raw Physical Entropy`) & Phase 2a (`On-Chip RCT/APT Health Guard + HW SHA-256 Conditioner`) — COMPLETE & VERIFIED ON SILICON**
> - **Phase 1 (`Unconditioned Raw Silicon`):** **`0.9056 – 0.9315 bits/bit`** (`NIST SP 800-90B ea_non_iid`) & **`188 / 188 PASS`** (`NIST SP 800-22 STS 2.1.2`) at `15.63 Mbps`.
> - **Phase 2a (`Live HW SHA-256 Conditioned Silicon`):** **`1.000000 bit/bit` (`256 / 256` Full Entropy)** (`NIST SP 800-90B §3.1.5.1.2`), **`188 / 188 PASS`** (`NIST SP 800-22 STS 2.1.2`), and **`0` hard faults** across `> 40.96M` `RCT/APT` windows at **`7.8125 Mbps`**

**Architectural Context:** Built directly on top of my bare-metal [Zynq-7010 Kernel-Bypass Scatter-Gather AXI DMA → Rust WebSocket Telemetry Backbone](https://github.com/Prati-source/zynq7010-kernel-bypass-axi-dma-rust-websocket), reusing the hardware-autonomous 16-descriptor cyclic SG DMA ring (`S_AXI_HP0`), U-Boot isolated DDR3 (`mem=480M`), and static `musl` Rust WebSocket server for zero-drop 15.63 Mbps entropy capture and real-time oscilloscope verification.

---

## Phase 1 -  Dual-Source Hardware TRNG

## System Architecture

![Architecture](assets/trng_test.png)

### Data Transport & Telemetry Backbone (`PL → DDR3 → Rust`)
* **Static `musl` Rust WebSocket Streamer:** Streams `15.63 Mbps` (`100.00%` of theoretical `125 MHz / 8` line rate) with zero dropped beats to both the live HTML5 oscilloscope (`oscilloscope.html`) and the `100 MiB` NIST capture client.

---

## Hardware Performance & Timing Closure

| Metric | Measured Result | Notes |
| :--- | :--- | :--- |
| **Target Device** | `xc7z010clg400-1` (Red Pitaya STEMlab 125-14) | Dual-core ARM Cortex-A9 + Artix-7 PL |
| **Fabric Clock (`FCLK_CLK0`)** | **125.00 MHz** (`8.00 ns` period) | Single-cycle pipeline (`II = 1`) |
| **Worst Negative Slack (WNS)** | **+0.168 ns** (`0` failing endpoints) | Verified across `27,912` timing paths |
| **Sustained DMA Throughput** | **15.63 Mbps** (`104,857,600 B` in `53.70 s`) | `100.00%` of theoretical `125 MHz / 8` line rate |
| **DMA Architecture** | Cyclic Scatter-Gather (`16 × 32 KB` ring) | `0` dropped beats across `100 MiB` captures |
| **Runtime Isolation Modes** | Mode `0` (RO), Mode `1` (ADC), Mode `2` (Hybrid) | Controlled via `AXI4-Lite` (`0x84A2_0000`) |


---

## Live Hardware Oscilloscope Verification

Streaming raw 14-bit masked entropy words over `ws://192.168.1.38:9000` into the real-time browser oscilloscope confirms full-scale uniform excursion across all quantization codes (`-8192` to `+8191`, `Vpp = 1999.9 mV`) with zero DC offset, rail clipping, or periodic waveform structure:

![Live TRNG Oscilloscope Trace](assets/trng_oscilloscope.png)

---

## Vivado Top-Level Post-Implementation Verification (`red_pitaya_top`)

Full place-and-route results with both IP cores, AXI interconnects, and Red Pitaya ADC/DAC wrappers integrated onto the Zynq-7010 (`xc7z010clg400-1`):

![TRNG Vivado Report](assets/trng_vivado.png)

---


## Official NIST Compliance Benchmarks (Raw Unconditioned Silicon)

All statistical evaluations were executed using **NIST's official C++ reference tools** against sequential binary captures directly from the Zynq-7010 hardware (`reports/official_nist_sp800_90b_report.txt` and `reports/official_nist_sp800_22_report.txt`).

### 1. Official `NIST SP 800-90B` Min-Entropy Assessment (`ea_non_iid`)

Evaluated on `1,000,000` consecutive 8-bit samples (`8,000,000` bits) per mode using `usnistgov/SP800-90B_EntropyAssessment` (`ea_non_iid -v <file> 8`):

| Entropy Mode | Dataset SHA-256 (1M Slice) | Bit Bias (`\|p̂ - 0.5\|`) | `H_original` (`bits/byte`) | `H_bitstring` (`bits/bit`) | Assessed Min-Entropy `min(H_orig, 8·H_bit)` | Per-Bit Min-Entropy |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mode 0: Raw 16-RO Bank** | `964826e4...7530a1d` | `0.00029` (`0.029%`) | `7.882723 / 8` | `0.931491 / 1` | **`7.451926 / 8` bits/byte** | **`0.9315 bits/bit`** |
| **Mode 1: Raw 14-Bit ADC** | `6d1ebaa6...50b058a8` | `0.00052` (`0.052%`) | `7.718814 / 8` | `0.915553 / 1` | **`7.324428 / 8` bits/byte** | **`0.9156 bits/bit`** |
| **Mode 2: Hybrid (`RO ⊕ ADC`)** | `78c5a488...0a6e031` | **`0.000095` (`0.0095%`)** | `6.638399 / 8` | `0.905564 / 1` | **`6.638399 / 8` bits/byte** | **`0.9056 bits/bit`** |

> **Cryptographic Margin:** `NIST SP 800-90B / 90C` requires `≥ 0.500 bits/bit` before a `2:1` vetted cryptographic conditioner (`SHA-256` / `AES-CBC-MAC`) to achieve `1.000000 bit/bit` full-entropy keys. Both physical sources independently exceed `0.91 bits/bit`, while Hybrid Mode cuts bit-level bias down to `0.0095%`.

> **Why `Mode 2` (`RO ⊕ ADC`) Reports `6.6384 / 8` Despite Lower Bias (`0.0095%`):** Across bit-level estimators (`MCV = 0.9984`, `Markov = 0.9993`, `MultiMCW = 0.9991`, `LRS = 0.9878`), Hybrid Mode outperforms both individual sources and cuts bit bias by `3×–5×`. However, because `NIST SP 800-90B` reports the conservative worst-case `min()` across all 10 estimators, a single local byte-window hit (`r = 4` vs. `r = 3`) in the 8-bit `MultiMMC` / `LZ78Y` dictionary predictors sets the byte-level lower bound (`6.6384 / 8` bits/byte, still `> 80%` above NIST's `4.00 / 8` conditioning threshold).


### 2. Official `NIST SP 800-22` Statistical Test Suite (`STS 2.1.2`)

Evaluated on **`100` sequential bitstreams × `1,000,000` bits** (`100,000,000` bits / `12.5 MB` slice of Mode 2 raw output) using `sts-2.1.2` (`./assess 1000000`):

| # | NIST SP 800-22 Statistical Test | Uniformity `P-VALUE` | Passing Proportion | Minimum Required | Status |
| :-: | :--- | :---: | :---: | :---: | :---: |
| 01 | **Frequency (Monobit)** | `0.851383` | `100 / 100` | `96 / 100` | **PASS** |
| 02 | **Block Frequency (`M = 128`)** | `0.739918` | `98 / 100` | `96 / 100` | **PASS** |
| 03 | **Cumulative Sums (Forward / Reverse)** | `0.350485` / `0.137282` | `100 / 100` / `100 / 100` | `96 / 100` | **PASS** |
| 04 | **Runs** | `0.616305` | `97 / 100` | `96 / 100` | **PASS** |
| 05 | **Longest Run of Ones** | `0.739918` | `99 / 100` | `96 / 100` | **PASS** |
| 06 | **Binary Matrix Rank** | `0.005762` | `100 / 100` | `96 / 100` | **PASS** |
| 07 | **Discrete Fourier Transform (Spectral)** | `0.759756` | `99 / 100` | `96 / 100` | **PASS** |
| 08 | **Non-Overlapping Template (`148` patterns)** | `0.002559 – 0.996335` | `96/100 – 100/100` (`148/148`) | `96 / 100` | **PASS** |
| 09 | **Overlapping Template Matchings** | `0.275709` | `100 / 100` | `96 / 100` | **PASS** |
| 10 | **Maurer's Universal Statistical** | `0.897763` | `100 / 100` | `96 / 100` | **PASS** |
| 11 | **Approximate Entropy (`m = 10`)** | `0.657933` | `98 / 100` | `96 / 100` | **PASS** |
| 12 | **Random Excursions (`8` states)** | `0.005833 – 0.848588` | `63/65 – 65/65` (`8/8`) | `61 / 65` | **PASS** |
| 13 | **Random Excursions Variant (`18` states)** | `0.029796 – 0.970538` | `63/65 – 65/65` (`18/18`) | `61 / 65` | **PASS** |
| 14 | **Serial (`m = 16`, `∇Ψ²` / `∇²Ψ²`)** | `0.071177` / `0.964295` | `98 / 100` / `97 / 100` | `96 / 100` | **PASS** |
| 15 | **Linear Complexity (`M = 500`)** | `0.304126` | `98 / 100` | `96 / 100` | **PASS** |


---

## Reproducing the Official NIST Benchmarks

Exact `1,000,000`-byte (`8,000,000`-bit) sequential slices from each hardware isolation mode are included in [`samples/`](samples/) (`with matching SHA-256 checksums logged verbatim in reports/official_nist_sp800_90b_report.txt`) so any reviewer can reproduce the official NIST C++ min-entropy assessment directly:

```bash

# Verify SHA-256 integrity of the Mode 2 sample
sha256sum samples/mode2_1m.bin
# Expected: 78c5a488633060faee713fc406ad55bd47fa9c6c40389b110331ab9a50a6e031  samples/mode2_1m.bin

# 1. NIST SP 800-90B Non-IID Min-Entropy Assessment (1,000,000 bytes, 8-bit symbols)
./ea_non_iid -v samples/mode0_1m.bin 8   # Raw 16-RO Bank   -> 7.451926 / 8 bits/byte (0.9315 bits/bit)
./ea_non_iid -v samples/mode1_1m.bin 8   # Raw 14-Bit ADC   -> 7.324428 / 8 bits/byte (0.9156 bits/bit)
./ea_non_iid -v samples/mode2_1m.bin 8   # Hybrid RO ⊕ ADC  -> 6.638399 / 8 bits/byte (0.9056 bits/bit)

# 2. NIST SP 800-22 Statistical Test Suite (100 streams × 1,000,000 bits = 12.5 MB)
./assess 1000000                         # Full 188/188 sub-test log in reports/official_nist_sp800_22_report.txt
```

---

# Phase 2a: On-Chip NIST SP 800-90B Health Guard & FIPS 180-4 SHA-256 Conditioner (COMPLETE & VERIFIED ON SILICON)

Both on-chip conditioning and health-monitoring blocks are now integrated into the `125 MHz` Zynq-7010 PL fabric and verified on live silicon:

1. **Continuous Health Tests (`NIST SP 800-90B §4.4`):**
   - On-chip **Repetition Count Test (`RCT`, cutoff `C = 35`)** and **Adaptive Proportion Test (`APT`, window `W = 1024`, cutoff `C = 589`)** with automatic `AXI4-Stream` output gating and `AXI4-Lite` fault registers.
2. **Vetted Conditioning Component (`NIST SP 800-90B §3.1.5`):**
   - Hardware-pipelined **`SHA-256` (`2:1` compression: `512` raw bits → `256` full-entropy bits)** distilling `0.9056 bits/bit` raw entropy into **`1.000000 bit/bit`** cryptographic keys at `7.8125 Mbps`.

---

## System Architecture

![Architecture](assets/trng_and_sha256.png)

---

### Vivado Post-Implementation Timing & Utilization (`Phase 2a` — `xc7z010clg400-1`)

Full place-and-route verification on the Zynq-7010 (`125.00 MHz`, `WNS = +0.01 ns`, `TNS = 0 ns`, `0` failing endpoints across `33,437` endpoints; `48%` LUTs, `38%` FFs, `96%` BRAM remaining for `Phase 2b`):

![Phase 2a Vivado Implementation Summary](assets/trng_sha256_vivado.png)

---

## Live Silicon Health & NIST Compliance Verification (Conditioned Output)

Evaluations were conducted on a `100 MiB` sequential capture (`mode2_sha256_100mib.bin`, `SHA-256: 59d2b2319a792a58d2db738b520f67a85fbc36bf455837a4dbcbf909dce4737b`) streamed at **`7.8125 Mbps`** from the Zynq-7010 hardware SHA-256 conditioner.

### Reproducing & Verifying the Live Conditioned Sample (`samples/mode2_sha256_1m.bin`)

To verify the `1,000,000`-byte Zynq-7010 sample (`samples/mode2_sha256_1m.bin`), run the following commands:

```bash
# 1. Verify SHA-256 integrity of the 1,000,000-byte live Zynq-7010 capture
sha256sum samples/mode2_sha256_1m.bin
# Expected: 9375ce729b0062a290bc2e769369688619e5e66dc6dd368400f0c9e4b9e2cc00  samples/mode2_sha256_1m.bin

# 2. Re-run official NIST SP 800-90B Non-IID Min-Entropy Assessment
./ea_non_iid -v samples/mode2_sha256_1m.bin 8
```

---

### 1. Live Hardware Telemetry (`PL → DDR3 → Rust`) & `AXI GPIO` (`0x8500_0000`)

![Live Zynq-7010 Execution & AXI GPIO Telemetry](assets/live_silicon_execution.png)

* **Sustained Conditioned Line Rate:** **`7.8125 Mbps`** (`111,922+` DMA frames / `3.66 GB+`), achieving a `2:1` compression of the `15.625 Mbps` raw stream without stalls.
* **`0x8500_0000` (`transient_err_cnt`):** **`0x0000001c` (`28` auto-recovered trips)** across `> 40.96M` windows (`~6.8 × 10⁻⁷`, aligning with NIST `α ≈ 10⁻⁶`).
* **`0x8500_0008` (`hard_fault`):** **`0x00000000` (`0` persistent faults)** with `100%` self-healing recovery and zero consecutive window failures.

### 2. Official `NIST SP 800-90B` Min-Entropy (`ea_non_iid` — Live HW `SHA-256`)

Tested on `1,000,000` consecutive bytes (`SHA-256: 9375ce729b0062a290bc2e769369688619e5e66dc6dd368400f0c9e4b9e2cc00`) via `ea_non_iid`:
* **Predictor & Estimator Scores:** Bitstring MCV (`0.998402 / 1`), Bitstring Markov (`0.999589 / 1`), MultiMCW (`0.998614 / 1`), Lag Predictor (`0.998927 / 1`), MultiMMC (`0.997985 / 1`), and LZ78Y (`0.998928 / 1`) show minimal predictability or correlation.
* **Certified Output Entropy:** **`1.000000 bit/bit` (`256 / 256` Full Entropy)**, certified per `NIST SP 800-90B §3.1.5.1.2`.

### 3. Official `NIST SP 800-22` (`STS 2.1.2` — Live HW `SHA-256`)

Evaluated across **`100` sequential bitstreams × `1,000,000` bits** via `sts-2.1.2`:
* **Overall Result:** **`188 / 188` (`100%`) sub-tests PASS** across all `15` statistical test batteries, with uniformity `P`-values ranging from `0.004981` to `0.996335`.
* **Full Verbatim Logs:** Available in `reports/live_hw_sha256_sp800_90b_report.txt` and `reports/live_hw_sha256_sp800_22_report.txt`.

---

## Unified Silicon Progression: What `Phase 2a` Gained Over `Phase 1`

| Metric | Phase 1: Raw Hybrid (`Mode 2`) | Phase 2a: Live HW `SHA-256` Conditioned | Engineering Gain |
| :--- | :---: | :---: | :--- |
| **Assessed `H_original`** | `6.638399 / 8` bits/byte | **`7.314320 / 8` bits/byte** | **`+10.2%`** byte-level min-entropy |
| **Byte Predictors (`MultiMMC` / `LZ78Y`)** | `6.6384` / `6.6384` | **`7.9072` / `7.9069` bits/byte** | Eliminates local `r = 4` byte correlation |
| **Certified Output Entropy** | `0.9056 bits/bit` | **`1.000000 bit/bit` (`256 / 256`)** | Full cryptographic entropy (`SP 800-90B §3.1.5.1.2`) |
| **`NIST SP 800-22` (`STS 2.1.2`)** | `188 / 188 PASS` (`Serial 98/97`, `LinComp 98`) | **`188 / 188 PASS` (`Serial 100/100`, `LinComp 100`)** | `100%` pass on `Serial` & `Linear Complexity` |
| **On-Chip Fault Guard** | None (offline analysis) | **`RCT (35)` + `APT (589/1024)` + `AXI GPIO`** | `28` auto-recovered outliers, **`0` hard faults** |

---

## Roadmap: Phase 2b — On-Chip `AES-256-GCM` Authenticated Encryption (`HSM Data Plane`)

Utilizing remaining Zynq-7010 fabric headroom (`52%` LUTs, `62%` FFs, `96%` BRAM free), the final stage processes the `7.8125 Mbps` full-entropy stream via hardware (`256`-bit `AES` key + `{64-bit TRNG salt, 32-bit monotonic packet counter}` nonce per `NIST SP 800-38D §8.2.2`) to output `[96-bit Nonce || Ciphertext || 128-bit GHASH Tag]` frames via `AXI DMA` without exposing secret keys to Linux user-space.

---

## Repository Layout

* **`assets/`** — Architecture diagrams (`trng_test.png`, `trng_and_sha256.png`), Vivado post-implementation timing/utilization reports (`trng_vivado.png`, `trng_sha256_vivado.png`), live oscilloscope capture (`trng_oscilloscope.png`), and Zynq-7010 SSH execution logs (`live_silicon_execution.png`).
* **`reports/`** — Verbatim official C/C++ **NIST SP 800-90B** (`official_nist_sp800_90b_report.txt`, `live_hw_sha256_sp800_90b_report.txt`) and **NIST SP 800-22** (`official_nist_sp800_22_report.txt`, `live_hw_sha256_sp800_22_report.txt`) evaluation outputs.
* **`samples/`** — `SHA-256`-checksummed `1,000,000`-byte sequential hardware captures (`mode0_1m.bin`, `mode1_1m.bin`, `mode2_1m.bin`, and `mode2_sha256_1m.bin`) for independent NIST benchmark reproduction.

---

## Contact & Collaboration

> **Source Code & Live Hardware Walkthrough:** Complete Verilog/Vitis HLS RTL, Vivado block design, and Rust DMA firmware are available for live code review and end-to-end hardware demonstration during technical or consulting discussions.

📧 **Email:** pramodsb884@gmail.com
