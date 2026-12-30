# Timing and constraints

**Vivado 2023.2 build 4029153 · xc7z020clg484-1 · 29 December 2026**

The combined project completed implementation and bitstream generation. The final synthesis and implementation runs reported zero errors and zero critical warnings. All 4,820 routable nets routed. Setup and hold total negative slack were both zero.

| Routed paths | Worst setup (ns) | Worst hold (ns) |
| --- | ---: | ---: |
| Complete ZedBoard design including debug hub | +27.139 | +0.037 |
| Audio to audio | +69.791 | +0.037 |
| BCLK to audio, ADC serial input | +37.931 | +3.615 |
| Audio to BCLK, DAC data and WS | +71.969 | +71.368 |
| Native only, out of context | +76.751 | +0.132 |
| AXI4-Stream only, out of context | +73.666 | +0.028 |

The two out-of-context runs use a nominal 81.380 ns clock. Their results cover internal paths only. The [IP Catalog checks](reproduction.md#ip-catalog-package) give routed results at 100 MHz for nine AMD families. Vivado warns about port locations and clock sources for these standalone modules. The integrated board design is the reference for pin timing. No frequency sweep was performed.

## Timing review

- The XDC starts with a 10.000 ns input. The MMCM uses 5, 48 and 78.125 as the input divider, feedback multiplier and output divider. Vivado reports 81.380 ns audio/MCLK and 325.521 ns BCLK periods. The whole-design setup minimum is in the debug clock domain.
- [ADAU1761 Rev. F, Table 7](https://www.analog.com/media/en/technical-documentation/data-sheets/adau1761.pdf#page=9) specifies 5 ns setup and hold for WS and DAC data and up to 25 ns delay for ADC data at 3.3 V. The example adds 2 ns output margin and 3 ns return allowance. The estimates need review for other layouts.
- Data and WS change on falling BCLK. The receiver samples on the next rising edge two audio cycles later. The output check requires one full audio cycle on each side of the sampling edge. The hold exception is scoped to those two outputs and applied at implementation. Revisit it if the divider or launch logic changes. The raw ADC trace samples on every audio cycle, including earlier than the payload capture enable.
- No unconstrained internal endpoints were reported. The output clocks have generated clock definitions. Only the asynchronous I²C pad inputs are excluded from the input timing checks. The build checks their first-stage fanout and bounds the open-drain output paths. The lock pipe uses asynchronous clear followed by a synchronous register before driving the capture logic.
- CDC reported 11 CDC-3 and two CDC-9 informational entries. The four bus skew checks passed. Methodology reports four LUTAR-1 warnings in the generated debug hub and two TIMING-18 warnings for DAC data and WS relative to MCLK. The codec samples those outputs with BCLK. The routed BCLK paths were checked. DRC reports three PDCN-1569 and one RTSTAT-10 warning in generated debug logic. The two fixed address pins and the ignored high TX lane bits also produce expected synthesis notices.

Review `out/build/timing.rpt`, `check_timing.rpt`, `input_timing.rpt`, `output_timing.rpt`, `cdc.rpt`, `skew.rpt`, `methodology.rpt` and `drc.rpt` after rebuilding. Clock accuracy and physical margins require measurements.
