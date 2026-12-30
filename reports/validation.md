# I²S on the ZedBoard

**30 December 2026 · ZedBoard Rev E · XC7Z020 · Vivado 2023.2 · Windows**

Both native I²S and AXI4-Stream passed digital loopback, fault recovery and stereo loopback through the physical ADAU1761. The worst measured separation was **76.465 dB** against a 30 dB minimum.

These results were recorded for v1.0.0. Version 1.0.1 changes no RTL, constraint or board design file, so they apply to it as well. The board tests were not repeated for v1.0.1.

[Run data](zedboard_20261230.csv) · [Test procedure](reproduction.md#hardware-procedure) · [Timing](timing.md) · [Utilization](utilization.md) · [Simulation](verification.md)

## Hardware and method

<a href="../docs/images/zedboard.jpeg"><img src="../docs/images/zedboard.jpeg" width="405" alt="Powered ZedBoard with PROG and UART connected. The AUX plugs occupy green LINE OUT and light-blue LINE IN. The pink microphone and black headphone jacks are empty."/></a>

*The bench photograph shows the Rev E marking beside the barcode, the powered board and plugs in both line jacks. The measurements come from separate hardware captures.*

The operator connected green J6 LINE OUT to light-blue J8 LINE IN with a stereo AUX cable. Vivado saw one Digilent target with one XC7Z020. The runner used J17 USB-JTAG at 3 MHz for programming and data capture. The UART was connected and unused. Only the volatile FPGA configuration was programmed.

The two interfaces share one image, a nominal 48 kHz stereo rate, 24-bit samples and 32-bit slots. Each run checked the bitstream, eight VIO probes, implementation logs and [routed timing](timing.md). The FPGA reported clock lock, completed 36 masked register readbacks over I²C and ended codec setup at register `0x4026` with value `0xE6`.

| Signal | FPGA pin | Function in this setup |
| --- | --- | --- |
| GCLK | Y9 | 100 MHz reference input |
| AC_MCLK | AB2 | Forwarded 12.288 MHz reference |
| AC_GPIO2 / AC_GPIO3 | AA6 / Y6 | BCLK and word select outputs, nominally 3.072 MHz and 48 kHz |
| AC_GPIO0 / AC_GPIO1 | Y8 / AA7 | Playback to the DAC and return from the ADC |
| AC_SCK / AC_SDA | AB4 / AB5 | Open-drain I²C control |
| AC_ADR0 / AC_ADR1 | AB1 / Y5 | Both high, 7-bit codec address `0x3B` |

Every run saved 4,800 stereo pairs and a simultaneous internal trace of 256 frames. The decoder checked clock transitions, word select, TX padding, TX data and the match between serial RX bits and captured PCM. Frame counters continued during JTAG readout. The CSV gives cumulative counts before and after readout, which must not be added together.

## Digital loopback and recovery

The FPGA returned the tagged serial output to its own input and held DAC data low. Each interface had to receive at least one million stereo pairs, with every pair checked in hardware. The host also verified the entire saved tag sequence.

| Interface | Before capture | After readout | Mismatches | Unexpected FIFO events | Reset cycles passed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native | 1,000,445 | 2,361,711 | 0 | 0 | 20/20 |
| AXI4-Stream | 1,001,992 | 2,350,924 | 0 | 0 | 20/20 |

After readout each path detected a deliberate TX underrun and a separate RX overrun. The runner checked the direction of each fault. Each of the 20 subsequent resets cleared activity, counters and events. Every restart transferred at least 4,096 pairs without an error.

### Ten-minute endurance

Separate clean runs exceeded 28,800,000 consecutive pairs per interface at the nominal 48 kHz rate. Each run logged ten one-minute progress samples with the expected mode and clock lock. Both counters kept advancing during capture readout. No fault was injected in these runs.

| Interface | Pairs before capture | Pairs after readout | Mismatches | Unexpected FIFO events |
| --- | ---: | ---: | ---: | ---: |
| Native | 28,801,007 | 30,145,169 | 0 | 0 |
| AXI4-Stream | 28,801,744 | 30,116,548 | 0 | 0 |

### Exact fault counts

A second recovery pass on each interface captured two additional 4,800-pair windows. One window contained a TX starvation interval. The other blocked the receive sink and then released it. The core kept both serial clocks running. The first 256 frames of each window were clean and decoded independently.

| Interface | TX underruns / silent pairs | RX overruns / missing pairs | Older pairs retained | Restarts passed |
| --- | ---: | ---: | ---: | ---: |
| Native | 1,017 / 1,017 | 1,714 / 1,714 | 1 | 20/20 |
| AXI4-Stream | 1,110 / 1,110 | 1,290 / 1,290 | 17 | 20/20 |

Every missing TX pair yielded one zero pair. Valid tags resumed in sequence. When the sink stalled, existing samples were delivered first. The gap in the subsequent sequence equaled the overrun count. The stream path held its 16 FIFO entries and the native pending register. All 4,800 pairs in each window matched the expected sequence, including the disturbance.

The number of injected faults depends on the host and JTAG latency. During injection the normal tag comparator continues to expect an uninterrupted sequence and counts displaced pairs until reset. The host checks the exact gap and the data on both sides using the event counters. Clean traffic must still have zero errors.

## Analog loopback

The FPGA drove the DAC with two sine waves at −18.06 dBFS. It independently captured the ADC output after the line connection. Swapping the transmitted frequencies tested left and right routing in both directions.

| Interface | Left / right (Hz) | Left (dBFS) | Right (dBFS) | Left separation (dB) | Right separation (dB) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native | 1,000 / 1,500 | −20.679 | −20.610 | 76.465 | 79.704 |
| AXI4-Stream | 1,000 / 1,500 | −20.679 | −20.609 | 76.765 | 80.018 |
| Native | 1,500 / 1,000 | −20.678 | −20.611 | 80.104 | 76.569 |
| AXI4-Stream | 1,500 / 1,000 | −20.679 | −20.612 | 80.109 | 76.848 |

All four captures passed the −45 to −3 dBFS level limits without clipping. Separation is the difference between the intended tone level and the other tone level in the same channel. A separate 4,800-point FFT confirmed the strongest bin and both levels for each channel. These are measurements of the complete loop at the two selected frequencies.

![First four milliseconds of measured left and right ADC samples for both paths. Four cycles at 1 kHz and six at 1.5 kHz exchange channels in the swapped runs.](../docs/images/waveforms.svg)

### Cable removal control

The operator unplugged only J8. The FPGA continued transmitting the same two tones. For each interface and channel order, the host compared another 4,800 received pairs with the matching connected recording. It checked the target, image, transmitted sequence, receive trace and ADC activity. All eight tone measurements dropped by at least **102.950 dB**, exceeding the 20 dB requirement.

| Interface | Left / right (Hz) | Left drop (dB) | Right drop (dB) |
| --- | ---: | ---: | ---: |
| Native | 1,000 / 1,500 | 116.667 | 103.301 |
| AXI4-Stream | 1,000 / 1,500 | 118.020 | 113.969 |
| Native | 1,500 / 1,000 | 113.408 | 111.381 |
| AXI4-Stream | 1,500 / 1,000 | 108.823 | 102.950 |

Each value is the connected level minus the disconnected level at one frequency, calculated before rounding. The negative control establishes that the measured tones depend on the external cable. These narrowband differences do not measure the codec's broadband signal-to-noise ratio or dynamic range.

## Scope and evidence

The CSV uses the timestamp in `out/test/<run>/` as its key. The SHA-256 column identifies the original `capture.txt` bytes. Each local run directory also holds `result.json` and `test.log`. The same bitstream served both interfaces.

- `recovery` identifies the original fault flag and reset tests. `endurance` records the longer runs. `fault_capture` records the later repeat with additional sample windows during each fault.
- `connected` and `swapped` identify the two tone assignments. For a `disconnected` row, `connected_reference` links to its baseline. Compare each channel at the listed frequency.
- The error and event columns describe clean traffic. Intentional fault counts have separate columns. Empty cells indicate measurements outside that test. Hashes identify local evidence without publishing host logs.

The board revision comes from the photograph. JTAG did not record the boot jumper settings. The serial trace shares the FPGA reference clock. Independent clock accuracy, pin timing margins and analog performance across the full audio band remain unmeasured.

## Build identification

Generated on 29 December 2026. Vivado timestamps can change the bitstream hash on rebuild.

| Artifact under `out/build/` | SHA-256 |
| --- | --- |
| `zed_i2s.bit` | `abb548ca8184232d41d0b0b757bf07e4b75d3ffae157e925c40fccb1eb62093b` |
| `zed_i2s.ltx` | `7cac9ca948925fd83cbae254ace9bae18a0835e5f1d806c3b5b1fe348946a418` |
