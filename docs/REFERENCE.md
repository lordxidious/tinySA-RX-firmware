# Reference

[README](../README.md) · [Install](INSTALL.md) · [Features](FEATURES.md) · [Testing](TESTING.md) · [Building](BUILDING.md) · [Third-party files](../THIRD_PARTY)

The USB serial commands the RX firmware adds to the stock ones, and the binary frame of `stream`. RXVANE uses them.

## USB Commands

| Command | Answer |
|---|---|
| `caps` | `RXVANE-EXT 1` and the features built in |
| `chscan plan {name}` / `start` / `stop` / `skip` | |
| `chscan status` | `{state} {plan} {channel} {MHz} {dBm}` |
| `chscan hits` | one line per hit: `{channel},{MHz},{count},{s ago},{max dBm}` |
| `rxmode scan\|learn\|survey\|burst\|fox\|off` | starts or stops a mode |
| `watch passes {n}` / `margin {dB}` / `base` / `start` / `stop` / `save` / `load` | |
| `watch status` | `{state} {pass} {alerts open}` |
| `watch alerts` | one line per alert: `{MHz},{kHz},{dBm},{delta dB},{sweeps seen},{type}` |
| `listen squelch {dBm\|auto\|off}` / `bw {kHz\|stock}` / `agc on\|off` / `meter on\|off` | |
| `listen level` | the level now in dBm |
| `rxset utc {minutes}` / `user {name}` / `log on\|off` / `every {0\|1\|5\|10\|60}` | |
| `peaks {count} {dB above floor}` | one line per peak of the last sweep, strongest first: `{MHz},{dBm}` |
| `bandpower {start Hz} {stop Hz}` | total power in that band of the last sweep, dBm |
| `stream {start Hz} {stop Hz} {points}` | binary frames, below |

## Stream Frame

`stream` sweeps without stopping and sends one frame per sweep. Any byte from the PC stops it after the frame being sent, then the prompt follows. All integers are little-endian.

| Bytes | Field |
|---|---|
| 1 | `S` |
| 4 | sweep counter, from 0 |
| 4 | start Hz |
| 4 | stop Hz |
| 2 | points (2 to 65535) |
| 2 per point | level, the same encoding and point spacing as `scanraw` (dBm x 32, plus the ext zero level; point i at start + i x (stop - start) / points) |
| 2 | CRC-16/CCITT-FALSE (poly 0x1021, init 0xFFFF) of every byte from `S` to the last level |
