# Testing

[README](../README.md) · [Install](INSTALL.md) · [Features](FEATURES.md) · [Reference](REFERENCE.md) · [Building](BUILDING.md) · [Third-party files](../THIRD_PARTY)

## On a Real ZS407

| Version | Test | Result |
|---|---|---|
| 1.0.10 | Soak test, 2 hours | Passed: 10,918 rounds, no errors, slowest reply 0.42 s, every thread stack above 128 bytes free |
| 1.0.11 | Shell test, 14 checks (version, sweep, refusals, stacks) | Passed all 14 |
| 1.0.12, 1.0.13 | START BASELINE | Stepped through the range |

1.0.12 to 1.0.14 change the sweep loop, so the shell test and the soak test still need to run again on a newer version.

## Before Every Version, on the PC

Every version is built with Arm GNU Toolchain 11.3.Rel1 and checked before it is published:

1. A clean build, with its size compared with the last version.
2. The host tests: the pure logic (the .csv format, CRC-16, WATCH alert grouping, peak finding, the CHANNELS.CSV reader, the number printing) built and run with ordinary gcc.
3. A check that Erik Kaashoek's code it depends on has not changed under it.
4. The thread stack check, from the compiler's stack use of every function.
5. Fuzzing, 5 minutes each: Erik Kaashoek's number and command parsing, the channel plans and .csv code, the number printing, and the SD card file system.
6. Static analysis with gcc -fanalyzer and cppcheck.
7. A review of the change by a second reader.

The drawing on the screen and anything that needs the radio can only be proven on the ZS407.
