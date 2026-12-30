# AnadoLogic I²S release notes

## 1.0.1 · 30 December 2026

The RTL, testbenches, constraints and ZedBoard example are identical to 1.0.0. Existing designs need no change.

- **Simulation in Vivado.** A new script runs the quick or full self-checking regression and the ZedBoard bench in Vivado XSim 2023.2. The results match QuestaSim. See the [verification report](reports/verification.md#vivado-xsim-regression).
- **Vivado IP Catalog.** The AXI4-Stream core is supplied as a packaged IP with a configuration dialog and AXI4-Stream, clock and reset interfaces. See the [package checks](reports/reproduction.md#ip-catalog-package).
- **License.** Individuals can now purchase the IP as well as organizations. The text states that projects, products, units, sites and locations are unlimited and that redistribution, resale and sharing are prohibited. It adds a limitation of liability and governing law. Reuse of the four supplied I²C files is still included. The [license](LICENSE) is published with the public documentation so it can be read before purchase.

## 1.0.0 · 30 December 2026

Initial commercial release of the full-duplex stereo clock controller. The [datasheet](docs/anl_i2s_datasheet.pdf) covers the two interfaces, wire timing, resource use and ZedBoard measurements.

| Area | Included in v1.0.0 |
| --- | --- |
| [Native controller](docs/native.md) | Signed 16-, 24- and 32-bit PCM, selectable slot width, even divider from 4 to 256, independent pair handshakes, direction enables and fault pulses. |
| [AXI4-Stream](docs/axis.md) | One 64-bit stereo beat per transfer and separate TX and RX FIFOs, each configurable from 2 to 1,024 pairs. |
| [Verification](reports/verification.md) | 122,880 pairs per direction in the full wire regression, reset and FIFO stress, six negative controls, a modeled codec and an independent serial decoder. |
| [Implementation](reports/timing.md) | Routed standalone cores and a combined XC7Z020 design with a 12.288 MHz reference. See [resource use](reports/utilization.md). |
| [Hardware](reports/validation.md) | Both paths exercised over JTAG with 24-bit samples in 32-bit slots. Digital tags, recovery, ten-minute endurance, stereo cable loop, reversed tones and cable removal. See the [measurements](reports/zedboard_20261230.csv). |

### Integration limits

- The FPGA drives the I²S clocks. Use a target codec that accepts standard I²S framing. External clock input, justified formats and TDM are outside this release.
- A stall cannot stop the wire clocks. Supply TX data ahead of each launch and budget RX FIFO space for the longest service interruption.
- Provide any required packet boundaries, processor register interface or clock-domain crossing in the system design. The supplied bridge uses continuous AXI4-Stream.
- The physical measurements cover the identified board and clock configuration. Recheck pin delays, codec startup, timing and electrical margins on the target design.

### Delivery

The commercial license covers the implementation, board example, tests and the four included AnadoLogic I²C VHDL files. Those four files may be reused under the I²S terms in other designs. The standalone I²C delivery is separate. See [reproduction](reports/reproduction.md) for the required tools and input fingerprints.
