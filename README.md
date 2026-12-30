# AnadoLogic I²S

**Full-duplex stereo audio for native VHDL and AXI4-Stream systems**

`anl_i2s` · v1.0.1 · 30 December 2026

[**Open the datasheet (PDF)**](docs/anl_i2s_datasheet.pdf) · [Download v1.0.1 documentation](https://github.com/anadologic/anl_i2s_docs/releases/download/v1.0.1/anl_i2s_docs_v1.0.1.zip) · [Native ports](docs/native.md) · [AXI4-Stream](docs/axis.md) · [Board results](reports/validation.md) · [License](LICENSE) · [Release notes](CHANGELOG.md)

Play and record stereo PCM through an I²S codec. The FPGA drives bit clock and word select, with independent playback and capture enables. A single handshake transfers the left and right samples together. Choose 16-, 24- or 32-bit samples and a slot width at least as large as the sample. The package includes synthesizable VHDL-93 source, a Vivado IP Catalog package for the AXI4-Stream core and self-checking tests for Vivado XSim and QuestaSim.

![Native ready/valid ports or two stream FIFOs connect to the I²S clock controller and codec.](docs/images/architecture.svg)

## Choose an interface

| | Native | AXI4-Stream |
| --- | --- | --- |
| Typical connection | Sample generator, filter or custom logic | Streaming datapath or a packet adapter for DMA |
| One transfer | Two signed words | One 64-bit beat, left in the low lane |
| Buffering per direction | One pending pair | Two to 1,024 FIFO entries plus the native register |
| Standalone usage at 24 bits | 120 LUTs, 217 registers | 294 LUTs, 243 registers with 16-pair FIFOs |
| Flow control | Ready and valid per pair | TVALID and TREADY per beat |

A 12.288 MHz reference with divider 4 and two 32-bit slots gives a nominal 48 kHz stereo rate. WS changes one bit before the next MSB. Stalls leave both clocks running. A missing TX pair produces a silent frame. A full RX path keeps the older data and drops the incoming pair. Each fault generates a pulse.

![Timing at the transition from left to right for equal-width and padded slots.](docs/images/timing.svg)

## What was tested?

**Both interfaces passed on a ZedBoard with the onboard ADAU1761.** The board ran 24-bit samples in 32-bit slots. A cable connected green LINE OUT to light-blue LINE IN. The left and right tones exchanged channels on command.

| Test | Result |
| --- | --- |
| Full-duplex digital loopback | Each path exceeded 28.8 million consecutive pairs with zero mismatches and zero unexpected FIFO events. |
| Fault recovery | Both paths detected underrun and overrun and passed 20 consecutive resets per recovery run. |
| Analog loopback | Four connected captures, 4,800 pairs each. Separation ranged from 76.465 to 80.109 dB. No clipping. |
| Cable removal | All eight measured tones fell by at least 102.950 dB when LINE IN was disconnected. |
| RTL simulation | The regression passes in QuestaSim and Vivado XSim. The wire test checks 122,880 pairs per direction. QuestaSim covered 100% of the enabled bins across three RTL files. |

![Measured ADC samples for native and AXI4-Stream with both tone assignments.](docs/images/waveforms.svg)

[Bench photograph and test method](reports/validation.md) · [Measured data (CSV)](reports/zedboard_20261230.csv)

## Inspect the evidence

| Report | What to look for |
| --- | --- |
| [Verification](reports/verification.md) | Configurations, reset positions, FIFO tests, injected failures and coverage limits. |
| [Utilization](reports/utilization.md) | Standalone figures and the complete validation design, including debug and capture RAM. |
| [Post-route timing](reports/timing.md) | Positive setup and hold slack, input and output budgets and remaining warnings. |
| [Hardware validation](reports/validation.md) | Codec readbacks, tag comparisons, stereo tone measurements, control tests and scope. |
| [Reproduction](reports/reproduction.md) | Build environment, input fingerprints, independent rebuild results and the IP Catalog checks across nine AMD families. |

## Commercial package

The licensed package includes synthesizable VHDL-93, the Vivado IP Catalog package, self-checking tests, Vivado build scripts, the ZedBoard example and its host tools. Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it. The four supplied AnadoLogic I²C files may be reused in other designs under the same license.

The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law. This public repository contains documentation and test evidence. See the [documentation notice](NOTICE.md).

[AnadoLogic](https://www.anadologic.com/) · [Contact engineering](mailto:info@anadologic.com)
