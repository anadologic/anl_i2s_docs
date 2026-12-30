# I²S verification

**v1.0.1 passed in QuestaSim 10.7c and Vivado XSim 2023.2 on 30 December 2026.** The RTL and testbenches are the v1.0.0 files, unchanged. Both RTL profiles compiled the core with VHDL-93 lint and synthesis checks and the benches with VHDL-2008. Quick and full Questa runs completed with zero errors and warnings. All counts below are simulated.

| Test | Checked outcome |
| --- | --- |
| Serial peer | 40 cases × 3 seed groups × 1,024 pairs = **122,880 pairs per direction**. Independent TX comparison and delayed RX drive with nonzero padding, no unexpected faults. |
| Recovery | Native and stream depths 2 and 16. Each reset at all 64 bit positions. Checked full simultaneous replacement, overrun preservation, silent underrun, event lengths, disabled directions and restart. |
| FIFO | Depths 2, 7, 16 and 1,024. Filled, wrapped and drained each queue, then ran 16,384 randomized steps per depth with an independent count and sequence model. |
| Negative controls | All six cases failed as expected. Delayed TX bit, channel swap, inverted LSB, invalid width/slot pair, odd divider and depth one. The runner requires the expected assertion message. |
| ZedBoard fixture | 36 I²C register writes and repeated-START readbacks, address and data NACKs, stuck clock timeout and incorrect readback. Both data interfaces exercised in digital, normal and swapped tone modes. |
| Capture decoder | Six captures with 4,800 PCM pairs and 256 independently decoded serial frames each. The delayed digital return matched bit for bit. The two tones measured −18.062 dBFS in the modeled path. |
| Host checks | Tcl stub exercised six modes and recovery, rejected a codec error and reproduced the snapshots. Corrupt BCLK, WS and TX traces were rejected. Additional release checks rejected mismatched fault counts and an unchanged signal in the cable removal control. |

The 36 base cases cross both interfaces, dividers 4/8/256 and sample/slot widths 16/16, 16/24, 16/32, 24/24, 24/32 and 32/32. Four more cases use 24/32 on both paths at nominal 44.1 and 96 kHz in addition to 48 kHz. The simulated periods are rounded to the 1 ps grid. The peer uses deterministic seeds 39/406/773 for TX and 4531/4724/4917 for RX, with fixed handshake jitter generators. Wait time and domain timing checks are independent of the engine state.

## Vivado XSim regression

The XSim script runs the same four VHDL benches as Questa: the serial peer, recovery, FIFO and ZedBoard fixture tests. All passed without changes to the benches, and every pass message with its counts was identical in both simulators. The six ZedBoard capture files were also byte-identical. The Python negative controls and capture decoder run with Questa. XSim supplies no coverage figure here.

Run `vivado -mode batch -source sim/xsim.tcl` from the implementation project root, or add `-tclargs quick` for a short run. Look for `I2S XSIM PASS`. XSim itself can exit with code 0 after a failed assertion, so the script checks the transcript, counts the completed cases and sets the exit code.

## Injected RTL faults

For v1.0.1, twelve isolated copies of the RTL each received one fault. The quick Questa regression rejected all twelve with exit code 1.

| Source | Injected faults |
| --- | --- |
| Native | WS one bit late, last received bit lost, overrun replacing the older pair, no direct transfer into an empty transmitter, missing underrun pulse, RX enable sampled within a frame, disabled TX discarding its pair |
| AXI4-Stream | RX sign extension removed, received lanes swapped |
| FIFO | Full FIFO blocking a simultaneous write, wrong address after wrap, reset leaving the count unchanged |

The XSim script was tried on the late WS and swapped lanes and rejected both with exit code 1. These runs are outside the coverage results below.

## Full merged coverage

| VHDL source | Statements | Branches | FEC condition terms | FEC expression terms | Toggle bins |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native | 55/55 | 35/35 | 16/16 | 5/5 | 818/818 |
| AXI4-Stream | 2/2 | — | — | — | 806/806 |
| FIFO | 17/17 | 18/18 | 6/6 | 4/4 | 275/275 |

Questa reported 100.00% for the enabled bins merged by source file under `out/sim/full/coverage.txt`. This metric excludes the board, vendor IP, and I²C snapshot. Merging different generic values can cover a line that an individual configuration never visits. It does not establish exhaustive functional correctness.

[Reproduction commands](reproduction.md) · [Physical test scope](validation.md)
