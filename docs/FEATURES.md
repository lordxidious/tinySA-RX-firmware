# Features

[README](../README.md) · [Install](INSTALL.md) · [Reference](REFERENCE.md) · [Testing](TESTING.md) · [Building](BUILDING.md) · [Third-party files](../THIRD_PARTY)

Every stock feature stays. The new features only receive: none of them turns on the signal generator output. They run only on the ZS407.

SCANNER, WATCH and TOOLS sit on the top menu. LOGGING sits under STORAGE, and LISTEN OPTIONS under LEVEL.

## SCANNER

Steps through the channels of one plan and stops on a hit.

| Button | What it does |
|---|---|
| PLAN | 32 plans: FRS, GMRS, MURS, CB, one plan for each of 27 RXVANE decoders, and USER, read from CHANNELS.CSV on the SD card |
| LEARN | Sweeps the frequency range 10 times, writes the busy frequencies it finds (up to 16) to CHANNELS.CSV and picks the USER plan |
| CHANNEL | ALL, or one channel |
| SQUELCH | A level in dBm, or 0 for AUTO |
| KEEP LISTENING | How long it stays on a channel after the signal ends, 2 to 12 s |
| LISTEN ON HIT | Plays each channel it stops on |
| SKIP | Leaves the channel out of the scan |
| START SCAN | Starts or stops the scan |

## WATCH

Learns a baseline of the band, then flags what is new.

| Button | What it does |
|---|---|
| RANGE | FULL RANGE, or START, STOP and SEGMENT |
| PASSES | Sweeps in the baseline, 1 to 20 |
| START BASELINE | Learns the baseline |
| MARGIN | How far above the baseline counts as new, 5 to 30 dB |
| START WATCH | Starts or stops the watch |
| SAVE BASELINE / LOAD BASELINE | Keeps the baseline on the SD card, for after a restart |
| BEEP | A beep for each alert |

## TOOLS

| Button | What it does |
|---|---|
| FOX HUNT | Follows one signal, at the active marker or the center frequency, with a level history and a TONE |
| SURVEY | How busy each channel of a plan is, with PLAN and SQUELCH |
| SIGNAL ID | A 10-second look at one signal. Touch or press the jog button to close it |
| BURST CATCH | Catches the short bursts on a plan's channels, with their length, with PLAN and SQUELCH |
| PROFILES | 8 whole setups, kept on the SD card. SAVE PROFILE saves the setup now |

## LOGGING, Under STORAGE

| Button | What it does |
|---|---|
| LOG SWEEPS | Logs every sweep to the SD card |
| RANGE | FULL RANGE, or START, STOP and SEGMENT |
| LOG EVERY | Every SWEEP, or every 1, 5, 10 or 60 s |
| UTC OFFSET | Hours, -12 to +14 |
| USER NAME | Written in each log |

## LISTEN OPTIONS, Under LEVEL

| Button | What it does |
|---|---|
| SQUELCH | A level in dBm, 0 for OFF, 1 for AUTO |
| AUDIO BW | STOCK, or a narrower audio bandwidth |
| LEVEL METER | Shows the level while listening |

## On the SD Card

RX.CFG holds the new settings. CHANNELS.CSV (`NAME,FREQ MHz,MODE`) is the USER plan. Logs go to the SPECTRUM, SCANNER, WATCH, BASELINE, SURVEY and BURST folders as .csv files, in RXVANE's format.
