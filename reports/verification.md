# I²S verification

**Passed in QuestaSim 10.7c on 29 December 2026 and repeated from an isolated extraction on 30 December.** Both RTL profiles compiled the core with VHDL-93 lint and synthesis checks and the benches with VHDL-2008. Quick and full runs completed with zero errors and warnings. All counts below are simulated.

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

## Full merged coverage

| VHDL source | Statements | Branches | FEC condition terms | FEC expression terms | Toggle bins |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native | 55/55 | 35/35 | 16/16 | 5/5 | 818/818 |
| AXI4-Stream | 2/2 | — | — | — | 806/806 |
| FIFO | 17/17 | 18/18 | 6/6 | 4/4 | 275/275 |

Questa reported 100.00% for the enabled bins merged by source file under `out/sim/full/coverage.txt`. This metric excludes the board, vendor IP, and I²C snapshot. Merging different generic values can cover a line that an individual configuration never visits. It does not establish exhaustive functional correctness.

[Reproduction commands](reproduction.md) · [Physical test scope](validation.md)
