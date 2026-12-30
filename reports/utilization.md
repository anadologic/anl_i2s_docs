# Resource use

Vivado 2023.2, Zynq-7000 `xc7z020clg484-1`, post-route, 29 December 2026. Each core uses 24-bit samples, 32-bit slots and divider 4. The stream wrapper includes the native engine and two 16-pair queues.

| Design | Slice LUTs | Slice registers | Block RAM tiles | DSPs |
| --- | ---: | ---: | ---: | ---: |
| Native, out of context | 120 | 217 | 0 | 0 |
| AXI4-Stream, out of context | 294 | 243 | 0 | 0 |
| Combined ZedBoard image | 2,285 | 3,164 | 19.5 | 0 |

The combined image also uses one MMCM and three BUFGs. Its totals include both data paths, I²C configuration, test generator, sample RAM, trace RAM, counters, VIO, debug hub and PS7 integration. The 19.5 RAM tiles are part of the validation design. Neither standalone IP inferred block RAM in this configuration. The [IP Catalog checks](reproduction.md#ip-catalog-package) list the stream core in nine AMD families.

Run build/ooc.tcl and build/zedboard.tcl separately. Compare `out/ooc/<entity>/utilization.rpt` with `out/build/utilization.rpt` and `out/build/hierarchy.rpt`.
