# Install

[README](../README.md) · [Features](FEATURES.md) · [Reference](REFERENCE.md) · [Testing](TESTING.md) · [Building](BUILDING.md) · [Third-party files](../THIRD_PARTY)

For the tinySA Ultra+ ZS407 only (hardware V0.5.4). On any other model the firmware shows WRONG MODEL: STOCK FEATURES ONLY and the new features stay off.

## Check the Download

Every .bin comes with a .sha256 file. The two must match before you install.

Windows (Command Prompt, in the download folder):

```
certutil -hashfile tinySA4_RX-1.0.17.bin SHA256
```

Linux or macOS:

```
sha256sum -c tinySA4_RX-1.0.17.bin.sha256
```

## First Install, Over USB

Stock firmware refuses this file from the SD card, so the first install goes over USB in DFU mode.

1. Switch the tinySA off. Hold the jog button down while switching it on. The screen shows DFU mode.
2. Connect it with USB. Check that exactly one DFU device is listed:
   ```
   dfu-util -l
   ```
3. Back up the whole flash first and keep this file. It holds your settings and calibration:
   ```
   dfu-util -d 0483:df11 -a 0 -s 0x08000000:262144 -U tinySA_backup.bin
   ```
4. Flash the firmware. The tinySA restarts when it is done:
   ```
   dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D tinySA4_RX-1.0.17.bin
   ```

Windows needs the WinUSB driver for the DFU device (Zadig).

## Later Updates, From the SD Card

Once RX firmware is installed, STORAGE, MORE, UPDATE FIRMWARE accepts newer RX files on the ZS407, and stock files on any unit.

1. Copy the new .bin to the SD card's root folder.
2. STORAGE, MORE, UPDATE FIRMWARE, pick the file and confirm.

## Check the Version

1. On the tinySA: CONFIG, then VERSION. The Version line reads tinySA4_RX-1.0.17.
2. Over USB: the command `version` answers tinySA4_RX-1.0.17 first. The command `caps` answers RXVANE-EXT 1 and the features built in.

## Back to Stock

1. SD card: copy Erik Kaashoek's stock .bin to the SD card's root folder, then STORAGE, MORE, UPDATE FIRMWARE, pick it and confirm.
2. USB: enter DFU mode as above and flash the stock .bin, or put your backup back:
   ```
   dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D tinySA_backup.bin
   ```
