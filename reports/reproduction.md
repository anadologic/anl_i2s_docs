# Reproducing I²S results

Version 1.0.1 leaves every RTL, testbench, constraint and board design file of v1.0.0 unchanged. It adds the XSim script, the IP packaging script and the [checks below](#v101-package-checks). The [v1.0.0 rebuild](#v100-independent-rebuild) remains the record for the FPGA image, which was not rebuilt for v1.0.1.

The implementation package supplies all build inputs. The public documentation contains the test method and results. The workstation used 64-bit Windows, Python 3.13.5 with Tcl/Tk, QuestaSim 10.7c, vcover and Vivado 2023.2 build 4029153. Install Xilinx 7-series support, processing_system7 5.5, VIO 3.0 and the cable drivers. No sibling project or separately installed board definition is required.

## Offline checks

Extract the customer ZIP to a short writable path. From the root of that directory run the following in a Vivado shell with Python, vsim and vcover on PATH. Run the strict package check before creating files.

```powershell
python -I -B verify_package.py --strict
vivado -mode batch -source sim/xsim.tcl
vsim -c -do "do sim/run.do quick"
vsim -c -do "do sim/run.do full"
python sim/negative.py
vsim -c -do "do sim/zedboard.do"
python examples/zedboard/test/analyze.py --sim
python examples/zedboard/test/check_host.py
```

The first simulation command runs the full regression in Vivado XSim and ends with `I2S XSIM PASS profile=full`. The Questa commands follow. The two Questa profiles have isolated libraries, per-bench UCDBs and merged code reports under `out/sim/<profile>/`. The negative script checks six specific simulator failure messages. The board simulation supplies six snapshots to the host tests. The Tcl stubs use Python's tkinter module.

## Hardware builds

```powershell
vivado -mode batch -source build/ooc.tcl
vivado -mode batch -source build/zedboard.tcl
python examples/validate.py
python -I -B verify_package.py
```

The builds write to `out/ooc/` and `out/build/`. These commands leave the hardware untouched. The core RTL is independent of Xilinx. Four unchanged AnadoLogic I²C files from revision `2a12f33aa8947932281dbcd6254efea900258d83` supply the board example's master, I/O wrapper, input synchronizers and package. The supplied I²S license covers all four, including reuse in other designs.

## v1.0.1 package checks

Run on 30 December 2026 with QuestaSim 10.7c, Vivado 2023.2 and Python 3.13.5 on the development PC, from a fresh extraction of the customer ZIP.

| Check | Result |
| --- | --- |
| File integrity | All 52 listed files matched the manifest. |
| Quick, full and ZedBoard Questa benches | Passed with zero errors and warnings. The merged coverage totals match v1.0.0. |
| Full Vivado XSim regression | Passed, with the same pass messages and counts as Questa. |
| Fault detection | All six negative controls stopped with the expected message. The benches also rejected twelve RTL copies, each with one injected fault. See the [verification report](verification.md#injected-rtl-faults). |
| Capture decoder and host checks | Passed on all six modeled captures. |

### IP Catalog package

The IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. The catalog entry was instantiated, synthesized, placed and routed out of context at 100 MHz for one part in each listed family, with default parameters. That clock is about eight times the 12.288 MHz audio reference.

| Family | Part | LUTs | Registers | Setup slack (ns) | Hold slack (ns) |
| --- | --- | ---: | ---: | ---: | ---: |
| Zynq-7000 | `xc7z020clg484-1` | 294 | 243 | +4.693 | +0.028 |
| Artix-7 | `xc7a100tcsg324-1` | 294 | 243 | +4.605 | +0.028 |
| Spartan-7 | `xc7s50csga324-1` | 295 | 243 | +4.820 | +0.028 |
| Kintex-7 | `xc7k70tfbv676-1` | 294 | 243 | +6.249 | +0.040 |
| Virtex-7 | `xc7vx485tffg1157-1` | 294 | 243 | +6.409 | +0.040 |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 286 | 243 | +6.316 | +0.054 |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 286 | 243 | +8.271 | +0.043 |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 286 | 243 | +7.844 | +0.047 |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 286 | 243 | +7.717 | +0.012 |

These runs contain the core alone. They cover paths between registers and exclude paths through the ports, so slack in a complete design will differ. They make no claim about hardware behavior. Only the Zynq-7000 design ran on a board, using the same VHDL as an entity.

The configuration dialog accepted all six sample and slot width pairs. It rejected a slot narrower than the sample, a 20-bit sample, an odd divider, dividers of 2 and 258 and FIFO depths of 1 and 1,025.

The catalog IP was also placed in a Vivado block design with an AMD AXI4-Stream Data FIFO that returned captured audio to playback. The design validated. In XSim, a separate bench sent 1,000 stereo pairs of 24-bit samples in 32-bit slots into the serial input at a 12.288 MHz reference. All 1,000 returned from the serial output in order and unchanged after two silent start frames. This is a behavioral simulation, and the block design is not part of the delivery.

## v1.0.0 independent rebuild

On 30 December 2026 both standalone cores and the ZedBoard project were rebuilt in a separate directory with the 26 build, example, RTL, simulation and testbench inputs of v1.0.0. Their combined SHA-256, calculated as described below, is `a807f46c12c01e9eba37e849c489c274cbd80d8163292d0fc3ecb1022c39edc4`. The results matched the [timing](timing.md) and [resource](utilization.md) tables. The complete image preflight passed. Only the date and time fields differed between the bitstreams. The debug probes and configuration data from the sync word at byte offset 151 were identical.

| Evidence | SHA-256 |
| --- | --- |
| Programmed image, built 29 Dec | `abb548ca8184232d41d0b0b757bf07e4b75d3ffae157e925c40fccb1eb62093b` |
| Independent build, 30 Dec | `f48f5940949e07cbaf305c6e68483be5711a9fbc39c49c8daf6fcd52a8fc84df` |
| Configuration from sync word, both builds | `63e203e95ecba57796822f20020da99e97df4f34c95fd3fe2c7a212c470968e2` |
| Debug probes, both builds | `7cac9ca948925fd83cbae254ace9bae18a0835e5f1d806c3b5b1fe348946a418` |

## Source and evidence fingerprints

For each source group, sort relative paths by name using forward slashes. For every path, append the UTF-8 path bytes, a zero byte and the file contents with LF line endings to one SHA-256 digest. Include only files ending in `.vhd`, `.xdc`, `.tcl`, `.py`, `.do` or `.xml` under the named directories. The final two rows use whole-file SHA-256. The `rtl` digest is the same as in v1.0.0.

| Scope | SHA-256 |
| --- | --- |
| 3 inputs under rtl | `d4f08329324218d763132e040d5886c98f00d8546dca16945063fcacb53af93e` |
| 11 under rtl, sim and tb | `21a91c89b44e0ea4a44011a91943dc08cbc7d2f92cbf657027073ea722fecae0` |
| 28 adding build and examples | `17c90ceba315620aa92e4a42b56dc62c72fa9d675d9ef014974636432de3f61b` |
| 5 under ip | `cab0f05dcaf4b94e54a453fc347056dc4bfed3e336c52074f8b0b3797a02f985` |
| [Bench photograph](../docs/images/zedboard.jpeg) | `d14694afbb5201aec9a49db4d14caa15ccc530f145905a749fca7cc4d4fd3d3f` |
| [Hardware CSV](zedboard_20261230.csv), LF | `77e69bffa5a8ec506c4b331032b0ba5ab2992ca3b8ff10d1254363d35b3664d1` |

## Hardware procedure

Connect the board supply and J17 USB-JTAG. Use cascaded JTAG, select JTAG boot and attach only the intended XC7Z020. With power applied, run the following commands for each interface, substituting `axis` for `native` on the second pass. The `--program` option replaces the volatile FPGA configuration. For analog tests use a stereo TRS lead from J6 LINE OUT to J8 LINE IN.

```powershell
python examples/validate.py native --program --recovery
python examples/validate.py native --program --pairs 28800000
python examples/validate.py native --program --analog
python examples/validate.py native --program --analog --swap
```

Keep the timestamped output directories. Disconnect the lead at J8 after the connected captures. Repeat each analog command with `--disconnected-from` followed by the matching connected directory. Use the same image, interface, channel order and target. Archive the logs, snapshots and results. The [hardware report](validation.md) explains the counters, acceptance limits and physical test scope.
