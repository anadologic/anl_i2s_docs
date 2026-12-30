# AXI4-Stream stereo bridge

[Datasheet](anl_i2s_datasheet.pdf) · [Serial interface](native.md) · [Resource use](../reports/utilization.md) · [Board results](../reports/validation.md)

Use this wrapper between streaming logic and an I²S peripheral. Each stream beat carries a complete stereo pair. This permits one handshake per frame at the audio sample rate. The wrapper adds independent TX and RX queues. The clocks, wire format, enable semantics and events follow the native controller.

| Direction | Signals | Meaning |
| --- | --- | --- |
| Playback into the core | `s_axis_tdata[63:0]`, `s_axis_tvalid`, `s_axis_tready` | Hold valid and both lanes stable until ready is sampled high. |
| Capture from the core | `m_axis_tdata[63:0]`, `m_axis_tvalid`, `m_axis_tready` | A stalled beat stays stable. Data changes only after acceptance. |

Both interfaces use rising `aclk` and synchronous active-low `aresetn`. For W = C_DATA_BITS, the left payload is bits W−1 through 0 and the right payload is bits 31+W through 32. Each lane represents a signed, right-aligned 32-bit integer. TX ignores unused high bits. RX sign-extends. A 24-bit left sample of −1 and right sample of +2 appear as `0x00000002_FFFFFFFF`.

The stream has no packets or optional sidebands. Every beat has both lanes. Add a packetizer for sinks requiring TLAST and a clock converter for another clock domain. Codec setup runs independently of sample transport. The example uses I²C for that purpose. There is no AXI4-Lite register bank.

`C_FIFO_DEPTH` selects 2–1024 stereo pairs per FIFO, default 16. Any integer depth in the range is supported. Each native pending register holds one more pair. At the default, a stopped consumer can accumulate 17 complete RX pairs from empty before the next completion overruns. A FIFO supports full simultaneous dequeue/enqueue. Writes to an empty FIFO are visible on the next cycle. Prime TX before enabling, allowing at least one clock before the first launch. Disabling one direction preserves queued beats. Reset flushes both queues.

For the 48 kHz example each stream carries 384,000 bytes/s including lane extension. An uninterrupted stream cannot pause the physical clocks. Count `tx_underrun_o` and `rx_overrun_o` in system logic if software needs fault history.

## Vivado IP Catalog

The customer package includes this wrapper in its `ip/` folder as `anadologic.com:ip:anl_i2s_axis:1.0`. Add that folder as an IP repository in Vivado. Playback and capture appear as the AXI4-Stream interfaces `s_axis` and `m_axis`, both associated with `aclk` and `aresetn`. The dialog sets the four generics and rejects unsupported combinations. The streams have no TLAST. The stream source and sink must run on the audio reference clock or cross to it through a clock converter such as an asynchronous AXI4-Stream FIFO.

## Signed lane examples

| Sample bits | Left PCM | Right PCM | RX TDATA, most significant lane first |
| ---: | ---: | ---: | --- |
| 16 | −32,768 | 32,767 | `0x00007FFF_FFFF8000` |
| 24 | 8,388,607 | −8,388,608 | `0xFF800000_007FFFFF` |
| 32 | −1 | 2 | `0x00000002_FFFFFFFF` |

The serial engine takes the left lane first. `C_DATA_BITS`, `C_SLOT_BITS` and `C_BCLK_DIV` follow the [native limits](native.md). The serial pins, direction enables, `frame_o` and both event outputs keep the same names and behavior. The wrapper adds only `C_FIFO_DEPTH` and replaces the sample ports with the two streams.

## Sizing for service gaps

At 48 kHz, a 250 µs pause spans 12 stereo periods. An initially empty default RX path has room for 17 pairs. Deduct existing occupancy before budgeting a pause and leave margin for service jitter. Prime the TX queue independently. A full FIFO accepts a new beat on the same clock as a dequeue. The receiver must resume service fast enough to recover the free space.
