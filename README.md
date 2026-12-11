# AirPlay 2 & Sendspin for HouseWaves Astound-Two (Astound 2S)

Unofficial [airplay-esp32](https://github.com/rbouteiller/airplay-esp32) firmware build for the **HouseWaves Astound-Two (Astound 2S)** speaker. Adds native **AirPlay 2** (with multi-room sync) and **Sendspin** (for Music Assistant / Home Assistant).

### Hardware Configuration
- **MCU / Amp:** ESP32-S3 (8MB Flash, 8MB Octal PSRAM) + TAS5825M DSP Amp
- **USB-C PD:** CH224K capped at **15V max** (`GPIO42=0, GPIO40=1, GPIO41=1`) to prevent overheating

> [!CAUTION]
> **Load the crossover file (Step 4) BEFORE playing any audio.** The Astound 2S is actively bi-amped (`OUT_A` = Tweeter, `OUT_B` = Woofer). Playing audio without the crossover loaded can damage the tweeter.

---

## Before You Start

1. **Get a USB-C data cable** (not a charge-only cable) to connect the speaker to your computer.
2. **Download the firmware files** from the [Latest Release](https://github.com/PyriteFolf/airplay-HouseWaves/releases/latest):
   - `astound2s_airplay2_merged.bin`
   - `astound2s_crossover_lr4.json`
3. Put both files in an easy-to-find folder (like your **Downloads** folder).

---

## Step 1: Back Up & Flash the Firmware

You have two ways to flash the speaker:
- **Method A (Recommended):** Uses the command line so you can **back up your original HouseWaves firmware first**.
- **Method B (No Command Line):** Flashes directly from Chrome or Edge in a few clicks (does not create a backup).

### Method A: Command Line (Recommended — Includes Stock Backup)

#### 1. Install Python & `esptool`
1. Download and install **Python** from [python.org/downloads](https://www.python.org/downloads/).
   - **Windows users:** Check the box that says **"Add python.exe to PATH"** at the bottom of the installer before clicking Install.
2. Open a terminal:
   - **Windows:** Press the **Windows key**, type `cmd`, and press **Enter** to open Command Prompt.
   - **Mac:** Press `Cmd + Space`, type `Terminal`, and press **Enter**.
3. Install `esptool` by typing this command and pressing **Enter**:
   ```bash
   pip install esptool
   ```
   *(On Mac, if `pip` isn't found, use `pip3 install esptool`.)*

#### 2. Find Your Speaker's Port
Plug the speaker into your computer with the USB-C data cable.
- **Windows:** Right-click the **Start** button → **Device Manager** → expand **Ports (COM & LPT)**. Look for a new port like **`USB Serial Device (COM4)`** (yours may be a different number like `COM3` or `COM5`).
- **Mac:** In Terminal, type `ls /dev/cu.usb*` and press **Enter**. Look for a name like `/dev/cu.usbmodem1101`.

#### 3. Navigate to Your Downloads Folder
In your terminal, move into the folder where you saved the `.bin` file (usually Downloads):
```bash
cd Downloads
```

#### 4. Back Up Your Original Stock Firmware
Replace `COM4` with your speaker's port from Step 2 (on Mac, use `python3` and your `/dev/cu.usbmodem...` port):
```bash
python -m esptool --port COM4 --baud 921600 read-flash 0x0 0x800000 astound2s_stock_backup.bin
```
Wait for it to reach **100%**. This saves a full copy of your original HouseWaves firmware as `astound2s_stock_backup.bin` in your Downloads folder—keep this file somewhere safe.

#### 5. Flash the New Firmware
Replace `COM4` with your speaker's port and run:
```bash
python -m esptool --chip esp32s3 --port COM4 --baud 460800 write-flash 0x0 astound2s_airplay2_merged.bin
```
Wait for it to reach **100%** and say `Hard resetting via RTS pin...`.

---

### Method B: Easy Browser Flasher (No Command Line, No Backup)
1. Plug the speaker into your computer with a USB-C data cable.
2. Open [Espressif's Web Flasher](https://espressif.github.io/esptool-js/) in **Chrome** or **Edge**.
3. Under **Program**, click **Connect** and select the speaker's USB Serial port.
4. Once connected, set the **Flash Address** to `0x0`, click **Choose File**, and select `astound2s_airplay2_merged.bin`.
5. Click **Program** and wait for it to reach 100%.

---

## Step 2: Connect to Wi-Fi
1. On your phone or computer, join the **`ESP32-AirPlay-Setup`** Wi-Fi network.
2. Open `http://192.168.4.1` in your browser, enter your **2.4 GHz** Wi-Fi credentials, and save.
3. Wait for the speaker to reboot and note its new IP address (or use `http://esp32-airplay.local`).

---

## Step 3: ⚠️ Load the Tweeter Crossover (BEFORE Playing Audio)
1. Open `http://<speaker-ip>/bq` (or `http://esp32-airplay.local/bq`) in your browser.
2. Click **Import from file...** (bottom right) and select `astound2s_crossover_lr4.json` (4th-order Linkwitz-Riley 3000 Hz HP / 3250 Hz LP).
3. Click **Apply** (top left of the Filter Chain).
4. Click **Commit to flash** (bottom left) and confirm it says `In sync with flash`.

---

## Step 4: Power & Playback
1. Unplug from your computer and connect to your USB-C PD power supply (the **Speaker** tab should show ~`15.0 V` under Supply).
2. *(Optional)* On the **Speaker** tab, rename the speaker and enable **Sendspin** if using Music Assistant, then click **Restart now**.
3. *(Optional Stereo Pair)* If using two speakers, set **Output Channel** to **Left** on one speaker and **Right** on the other.

---

## Going Back to Stock Firmware
Nothing is permanently locked. To restore your speaker to the original HouseWaves firmware, plug it in over USB-C, open your terminal in the folder with your backup file, and run (replacing `COM4` with your port):
```bash
python -m esptool --chip esp32s3 --port COM4 --baud 460800 write-flash 0x0 astound2s_stock_backup.bin
```
*(You can also flash `astound2s_stock_backup.bin` at address `0x0` using the browser flasher in Method B.)*

---

## Credits & License
- Based on [rbouteiller/airplay-esp32](https://github.com/rbouteiller/airplay-esp32).
- Hardware pinout and crossover reference from HouseWaves' alt-firmware documentation.
- Licensed under **GPL-3.0-or-later** (see `LICENSE` and `LICENSE-EXCEPTION`). Not affiliated with Apple Inc. or HouseWaves.

---

<div align="center">

<img src="docs/assets/logo_airplay_esp32.png" alt="AirPlay ESP32" width="400">

# ESP32 AirPlay 2 Receiver

**Stream music from your Apple devices — or from any phone over Bluetooth — to any speaker for about $10**

[![GitHub stars](https://img.shields.io/github/stars/rbouteiller/airplay-esp32?style=flat-square)](https://github.com/rbouteiller/airplay-esp32/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/rbouteiller/airplay-esp32?style=flat-square)](https://github.com/rbouteiller/airplay-esp32/network)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v6.1+-red?style=flat-square)](https://docs.espressif.com/projects/esp-idf/)
[![Platform](https://img.shields.io/badge/platform-ESP32%20%7C%20S2%20%7C%20S3%20%7C%20C5-green?style=flat-square)](https://www.espressif.com/en/products/socs)

### [Documentation](https://rbouteiller.github.io/airplay-esp32/) · [Install from your browser](https://rbouteiller.github.io/airplay-esp32/getting-started/flashing/) · [Troubleshooting](https://rbouteiller.github.io/airplay-esp32/troubleshooting/)

</div>

---

## What is this?

This turns a cheap ESP32 board into a wireless AirPlay 2 speaker. Plug it into any
amplifier or powered speakers and it shows up on your iPhone, iPad or Mac just like a
HomePod or an AirPlay TV.

Works with **ESP32**, **ESP32-S2**, **ESP32-S3** and **ESP32-C5** chips, including the
[SqueezeAMP](https://github.com/philippe44/SqueezeAMP) (ESP32 + TAS5756) and
[Esparagus Audio Brick](https://sonocotta.com/espragus-audio-brick/) (ESP32 + TAS5825M)
boards, which have amplifiers built in.

ESP32-based boards also support **Bluetooth A2DP**, so anything that can pair with a
Bluetooth speaker can play to them when AirPlay is idle. The Esparagus Audio Brick
additionally supports **wired Ethernet** through an optional W5500 module.

**No cloud. No app. Just tap and play.**

## Quick start

The fastest route is the browser installer — no toolchain, no command line:

**[→ Install from your browser](https://rbouteiller.github.io/airplay-esp32/getting-started/flashing/)**

Building from parts instead? You need an ESP32-S3 dev board, a PCM5102A DAC and a female
pin header, roughly $10 total, and no soldering. See the
[getting started guide](https://rbouteiller.github.io/airplay-esp32/getting-started/).

Building from source:

```bash
git clone --recursive [https://github.com/rbouteiller/airplay-esp32](https://github.com/rbouteiller/airplay-esp32)
cd airplay-esp32
pio run -e esp32s3 -t upload
pio run -e esp32s3 -t uploadfs   # required — writes the web UI to SPIFFS
```

## Features

- **AirPlay 2** — appears natively in Control Center and every AirPlay-capable app
- **ALAC and AAC decoding** — live streaming (Siri, calls) and music playback
- **Multi-room** — PTP-based timing for synchronised playback
- **Bluetooth A2DP** — receive audio from phones and tablets (ESP32 boards only)
- **W5500 Ethernet** — wired networking with automatic WiFi failover
- **Web configuration** and **OTA updates** — USB is only needed for the first flash
- **48 kHz output** — optional 44.1 → 48 kHz conversion via a sinc resampler
- **Displays** — optional OLED or 320×170 colour TFT with track metadata
- **Hardware buttons** — optional play/pause, volume and track skip

Audio only, one speaker per board, and a decent WiFi signal is required.

## Documentation

| | |
| --- | --- |
| [Getting started](https://rbouteiller.github.io/airplay-esp32/getting-started/) | Shopping list, assembly, flashing, first boot |
| [Supported boards](https://rbouteiller.github.io/airplay-esp32/boards/) | SqueezeAMP, Esparagus Audio Brick, XIAO ESP32-C5, custom boards |
| [Features](https://rbouteiller.github.io/airplay-esp32/features/bluetooth/) | Bluetooth, Ethernet, displays, buttons, AirPlay tuning |
| [Reference](https://rbouteiller.github.io/airplay-esp32/reference/build-environments/) | Build environments, SPIFFS, OTA, architecture |
| [Troubleshooting](https://rbouteiller.github.io/airplay-esp32/troubleshooting/) | No sound, no setup WiFi, dropouts, build errors |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the
[contributing guide](https://rbouteiller.github.io/airplay-esp32/contributing/).
Documentation lives in [`docs/`](docs/) and is built with [Zensical](https://zensical.org/)
— every page on the site has an edit link that takes you straight to the GitHub editor.

## Acknowledgements

- [Shairport Sync](https://github.com/mikebrady/shairport-sync) — the reference AirPlay implementation
- [openairplay/airplay2-receiver](https://github.com/openairplay/airplay2-receiver) — Python AirPlay 2 implementation
- [Espressif](https://github.com/espressif) — ESP-IDF framework and codec libraries

## License

Copyright © 2026 Rémi Bouteiller and the airplay-esp32 contributors.

This program is free software: you can redistribute it and/or modify it under the terms of
the GNU General Public License as published by the Free Software Foundation, either
version 3 of the License, or (at your option) any later version. It is distributed in the
hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See [LICENSE](LICENSE) for the
full text.

[LICENSE-EXCEPTION](LICENSE-EXCEPTION) grants the additional permission needed to link
this firmware against Espressif's closed binary components — notably the `esp_audio_codec`
ALAC and AAC decoders, whose license restricts use to Espressif chips. Without it, neither
this project nor anyone downstream could ship a working binary.
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists the licenses of everything else
that ends up in the firmware.

Building a product on this? You may, including commercially, provided you release your
source under the GPL as well.

## Legal

This is an independent project based on protocol analysis. Not affiliated with Apple Inc.
Not guaranteed to work with future iOS or macOS versions. Provided as-is without warranty.
