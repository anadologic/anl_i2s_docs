# Native stereo controller

[Datasheet](anl_i2s_datasheet.pdf) · [Stream wrapper](axis.md) · [Verification](../reports/verification.md) · [Hardware measurements](../reports/validation.md)

Use one rising-edge `clk` domain. The controller runs synchronous [I²S](https://www.nxp.com/docs/en/user-manual/UM11732.pdf#page=5). It drives both clocks and supports stereo two's-complement PCM. It accepts neither external serial clocks nor TDM, left-justified or right-justified frames.

| Generic | Default | Limits |
| --- | ---: | --- |
| `C_DATA_BITS` | 24 | 16, 24 or 32 |
| `C_SLOT_BITS` | 32 | 16, 24 or 32, at least the data width |
| `C_BCLK_DIV` | 4 | Even integer 4 through 256 |

BCLK frequency equals clk divided by C_BCLK_DIV. The stereo rate equals BCLK divided by twice C_SLOT_BITS. Supply the required reference externally. With divider 4 and 32-bit slots, 11.2896, 12.288 and 24.576 MHz target 44.1, 48 and 96 kHz respectively. Codec MCLK, converters, control bus and clock generation belong to the application.

## Ports

| Port | Dir | Contract |
| --- | --- | --- |
| `clk`, `rstn` | In | Rising edge, synchronous active-low reset. Assert across at least one rising edge before use. |
| `tx_enable_i`, `rx_enable_i` | In | Sampled at the falling BCLK edge launching the left MSB. Changes take effect for one whole frame. |
| `tx_left_i`, `tx_right_i` | In | Each C_DATA_BITS bits, signed bit pattern, MSB first on the wire. |
| `tx_valid_i`, `tx_ready_o` | In / Out | On a rising clk edge with both high, the pair is accepted. Keep valid and data stable until acceptance. |
| `rx_left_o`, `rx_right_o` | Out | A complete received pair, each C_DATA_BITS wide, valid while rx_valid_o is high. |
| `rx_valid_o`, `rx_ready_i` | Out / In | The receiver holds both samples until a rising clk edge with both high. |
| `bclk_o`, `ws_o` | Out | Serial clock and word select. Both continue through stalls and disabled directions. |
| `sdo_o`, `sdi_i` | Out / In | Transmit to peer and receive from peer. Constrain as source-synchronous I/O. |
| `frame_o` | Out | One clk pulse on launch of the left MSB, including silent frames. |
| `tx_underrun_o`, `rx_overrun_o` | Out | One clk pulse for each missing TX pair at launch or discarded RX pair at completion. |

## Wire timing and recovery

![Word select rises on the last left slot bit. The next falling BCLK edge launches the right MSB.](images/timing.svg)

Reset clears all state and pending pairs. BCLK and TX go low and WS goes high. The first falling BCLK after release announces left. The second falling edge launches the first left MSB. Change TX and WS on falling edges and sample on rising edges. The RX handshake becomes available after the final right-slot sampling edge. Each new MSB follows the WS change by one bit period.

| Falling edge relative to right MSB | −2 | −1 | 0 | +1 |
| --- | --- | --- | --- | --- |
| WS | 0 | 1 | 1 | 1 |
| 24-bit PCM in 32-bit slots | Left padding 7 | Left padding 8 | Right bit 23 | Right bit 22 |
| 32-bit PCM in 32-bit slots | Left bit 1 | Left bit 0 | Right bit 31 | Right bit 30 |

Transmit pads unused bits with zero. Receive ignores padding. One TX pair can wait behind the current frame. A full buffer can accept its replacement exactly at launch. An empty one can use a simultaneous transfer directly. Empty enabled TX emits one silent stereo frame and signals underrun. Disabled TX emits silence and keeps its pending pair. It can still accept a pair if empty.

One completed RX pair may wait. On concurrent consumption and completion the next pair replaces it. When blocked, preserve the older pair and drop the new pair on overrun. Disabling RX stops new capture and leaves a pending pair readable. Reset is the explicit flush mechanism. A reset mid-frame truncates serial activity. Resynchronize the peer at the next left boundary.

## Bringing up a codec

1. Supply a stable reference. Assert reset, then keep playback and capture disabled while configuring the external codec as the clock target. Avoid simultaneous drivers on BCLK and WS.
2. After reset, offer the first left and right samples together and keep them stable through acceptance. Set RX ready when there is space for both samples.
3. Enable each direction before the desired left MSB launch. If the current frame is already active, the new enable takes effect on the next frame.
4. Count the single-cycle fault outputs. A late TX pair can be accepted on the launch edge. If that opportunity is missed the entire frame is silent. The next accepted pair stays aligned.
5. Constrain input and output delays for the actual clock phase, peer and PCB. Review the [ZedBoard timing assumptions](../reports/timing.md) before porting the example.
