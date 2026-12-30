# Reproducing I²S v1.0.0

The implementation package supplies all build inputs. The public documentation contains the test method and results. The workstation used 64-bit Windows, Python 3.13.5 with Tcl/Tk, QuestaSim 10.7c, vcover and Vivado 2023.2 build 4029153. Install Xilinx 7-series support, processing_system7 5.5, VIO 3.0 and the cable drivers. No sibling project or separately installed board definition is required.

## Offline checks

Extract the customer ZIP to a short writable path. From the root of that directory run the following in a Vivado shell with Python, vsim and vcover on PATH. Run the strict package check before creating files.

```powershell
python -I -B verify_package.py --strict
vsim -c -do "do sim/run.do quick"
vsim -c -do "do sim/run.do full"
python sim/negative.py
vsim -c -do "do sim/zedboard.do"
python examples/zedboard/test/analyze.py --sim
python examples/zedboard/test/check_host.py
```

The two profiles have isolated libraries, per-bench UCDBs and merged code reports under `out/sim/<profile>/`. The negative script checks six specific simulator failure messages. The board simulation supplies six snapshots to the host tests. The Tcl stubs use Python's tkinter module.

## Hardware builds

```powershell
vivado -mode batch -source build/ooc.tcl
vivado -mode batch -source build/zedboard.tcl
python examples/validate.py
python -I -B verify_package.py
```

The builds write to `out/ooc/` and `out/build/`. These commands leave the hardware untouched. The core RTL is independent of Xilinx. Four unchanged AnadoLogic I²C files from revision `2a12f33aa8947932281dbcd6254efea900258d83` supply the board example's master, I/O wrapper, input synchronizers and package. The supplied I²S license covers all four, including reuse in other designs.

## Independent rebuild

On 30 December 2026 both standalone cores and the ZedBoard project were rebuilt in a separate directory with the 26 inputs identified below. The results matched the [timing](timing.md) and [resource](utilization.md) tables. The complete image preflight passed. Only the date and time fields differed between the bitstreams. The debug probes and configuration data from the sync word at byte offset 151 were identical.

| Evidence | SHA-256 |
| --- | --- |
| Programmed image, built 29 Dec | `abb548ca8184232d41d0b0b757bf07e4b75d3ffae157e925c40fccb1eb62093b` |
| Independent build, 30 Dec | `f48f5940949e07cbaf305c6e68483be5711a9fbc39c49c8daf6fcd52a8fc84df` |
| Configuration from sync word, both builds | `63e203e95ecba57796822f20020da99e97df4f34c95fd3fe2c7a212c470968e2` |
| Debug probes, both builds | `7cac9ca948925fd83cbae254ace9bae18a0835e5f1d806c3b5b1fe348946a418` |

## Source and evidence fingerprints

For each source group, sort relative paths by name using forward slashes. For every path, append the UTF-8 path bytes, a zero byte and the file contents with LF line endings to one SHA-256 digest. Include only files ending in `.vhd`, `.xdc`, `.tcl`, `.py` or `.do` under the named directories. The final two rows use whole-file SHA-256.

| Scope | SHA-256 |
| --- | --- |
| 3 inputs under rtl | `d4f08329324218d763132e040d5886c98f00d8546dca16945063fcacb53af93e` |
| 10 under rtl, sim and tb | `9e0792c6c7603be7da40bed5a0c11ad4b206c0bda37fcff3776bb84932049d8e` |
| 26 adding build and examples | `a807f46c12c01e9eba37e849c489c274cbd80d8163292d0fc3ecb1022c39edc4` |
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
