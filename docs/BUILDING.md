# Building

[README](../README.md) · [Install](INSTALL.md) · [Features](FEATURES.md) · [Reference](REFERENCE.md) · [Testing](TESTING.md) · [Third-party files](../THIRD_PARTY)

Each version's full source is the tinySA4_RX-x.y.z-source.zip beside its .bin.

1. Install Arm GNU Toolchain 11.3.Rel1 (arm-none-eabi-gcc 11.3.1 20220712), exactly this version: https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads
2. Unzip the source and open a terminal in its folder.
3. Build:
   ```
   make TARGET=F303
   ```
4. The firmware is `build/tinySA4.bin`. It matches the published .bin byte for byte, except the build time on the VERSION screen.

The source is GNU GPL version 3 or later (LICENSE). Erik Kaashoek's tinySA firmware is upstream: https://github.com/erikkaashoek/tinySA
