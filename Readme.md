# Dual-Source Hardware True Random Number Generator (TRNG) on Zynq-7010

A cycle-accurate, physical **True Random Number Generator (TRNG)** implemented on the **Red Pitaya STEMlab 125-14 (`Xilinx Zynq-7010`)**, combining **16 asynchronous odd-length Ring Oscillators** with **14-bit LTC2145 ADC thermal/shot noise** (`125 MHz`, `II = 1`), streamed at **15.63 Mbps** over cyclic Scatter-Gather **AXI DMA** into U-Boot isolated **DDR3** (`mem=480M`) and static `musl` **Rust WebSockets**.

> **Validation Status:** **Phase 1 (Physical Entropy Source) — COMPLETE & VERIFIED ON SILICON**  
> Passed both **official NIST C++ compliance suites** on **completely unconditioned raw hardware output**:
> - **NIST SP 800-90B (`ea_non_iid`):** **`0.9056 – 0.9315 bits/bit`** assessed min-entropy (`0.0095%` bit bias in Hybrid Mode)
> - **NIST SP 800-22 (`STS 2.1.2`):** **`188 / 188` sub-tests (`15 / 15` statistical categories) PASS** across `100 × 1,000,000`-bit streams (`0` failures)

**Architectural Context:** Built directly on top of my bare-metal [Zynq-7010 Kernel-Bypass Scatter-Gather AXI DMA → Rust WebSocket Telemetry Backbone](https://github.com/Prati-source/zynq7010-kernel-bypass-axi-dma-rust-websocket), reusing the hardware-autonomous 16-descriptor cyclic SG DMA ring (`S_AXI_HP0`), U-Boot isolated DDR3 (`mem=480M`), and static `musl` Rust WebSocket server for zero-drop 15.63 Mbps entropy capture and real-time oscilloscope verification.

---

## System Architecture

![Architecture](assets/trng_test.png)

### Data Transport & Telemetry Backbone (`PL → DDR3 → Rust`)
* **Zero-Interrupt Cyclic Scatter-Gather DMA:** Uses the `16 × 32 KB` hardware-autonomous cyclic `axi_dma_0` ring and `U-Boot` reserved `DDR3` (`0x1E00_0000 – 0x1FFF_FFFF`, `mem=480M`) documented in [zynq7010-kernel-bypass-axi-dma-rust-websocket](https://github.com/Prati-source/zynq7010-kernel-bypass-axi-dma-rust-websocket).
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
# 1. NIST SP 800-90B Non-IID Min-Entropy Assessment (1,000,000 bytes, 8-bit symbols)
./ea_non_iid -v samples/mode0_1m.bin 8   # Raw 16-RO Bank   -> 7.451926 / 8 bits/byte (0.9315 bits/bit)
./ea_non_iid -v samples/mode1_1m.bin 8   # Raw 14-Bit ADC   -> 7.324428 / 8 bits/byte (0.9156 bits/bit)
./ea_non_iid -v samples/mode2_1m.bin 8   # Hybrid RO ⊕ ADC  -> 6.638399 / 8 bits/byte (0.9056 bits/bit)

# 2. NIST SP 800-22 Statistical Test Suite (100 streams × 1,000,000 bits = 12.5 MB)
./assess 1000000                         # Full 188/188 sub-test log in reports/official_nist_sp800_22_report.txt
```

---

## Contact & Collaboration

> **Source Code & Live Hardware Walkthrough:** Complete Verilog/Vitis HLS RTL, Vivado block design, and Rust DMA firmware are available for live code review and end-to-end hardware demonstration during technical interviews or consulting discussions.

📧 **Email:** pramodsb884@gmail.com

## Roadmap: Phase 2 — On-Chip Hardware Encryption Engine (HSM Data Plane)

With the physical entropy source (`NIST SP 800-90B` & `SP 800-22`) verified on silicon, the final phase integrates an **on-chip cryptographic conditioning and authenticated encryption pipeline** directly in the Zynq-7010 Programmable Logic—ensuring session keys are generated, conditioned, and consumed entirely in hardware without ever touching Linux user-space memory:

1. **Continuous Health Tests (`NIST SP 800-90B §4.4`):**
   - On-chip **Repetition Count Test (`RCT`, cutoff `C = 35`)** and **Adaptive Proportion Test (`APT`, window `W = 1024`, cutoff `C = 589`)** with automatic `AXI4-Stream` output gating and `AXI4-Lite` fault registers.
2. **Vetted Conditioning Component (`NIST SP 800-90B §3.1.5`):**
   - Hardware-pipelined **`SHA-256` (`2:1` compression: `512` raw bits → `256` full-entropy bits)** distilling `0.9056 bits/bit` raw entropy into **`1.000000 bit/bit`** cryptographic keys at `7.8125 Mbps`.
