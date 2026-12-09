# AirPlay 2 & Sendspin for HouseWaves Astound-Two (Astound 2S)

Unofficial [airplay-esp32](https://github.com/rbouteiller/airplay-esp32) firmware build for the **HouseWaves Astound-Two (Astound 2S)** speaker. Adds native **AirPlay 2** (with multi-room sync) and **Sendspin** (for Music Assistant / Home Assistant).

### Hardware Configuration
- **MCU / Amp:** ESP32-S3 (8MB Flash, 8MB Octal PSRAM) + TAS5825M DSP Amp
- **USB-C PD:** CH224K capped at **15V max** (`GPIO42=0, GPIO40=1, GPIO41=1`) to prevent overheating

---

## Flashing a New Speaker

### Prerequisites
- Python with `esptool` installed (`pip install esptool`)
- USB-C data cable connected to your PC
- Download `astound2s_airplay2_merged.bin` and `astound2s_crossover_lr4.json` from the [Latest Release](../../releases/latest)

### 1. Back Up Stock Firmware (Recommended)
Replace `COM4` with your speaker's serial port:
```bash
python -m esptool --port COM4 --baud 921600 read-flash 0x0 0x800000 astound2s_stock_backup.bin

```

### 2. Flash the Firmware
```bash
python -m esptool --chip esp32s3 --port COM4 --baud 460800 write-flash 0x0 astound2s_airplay2_merged.bin
```

### 3. Connect to Wi-Fi
1. Join the **`ESP32-AirPlay-Setup`** Wi-Fi network from your phone or PC.
2. Open `http://192.168.4.1`, enter your 2.4 GHz Wi-Fi credentials, and save.
3. Wait for the speaker to reboot and note its new IP address (or use `http://esp32-airplay.local`).

### 4. ⚠️ Load the Tweeter Crossover (BEFORE Playing Audio)
The Astound 2S is actively bi-amped (`OUT_A` = Tweeter, `OUT_B` = Woofer). **Do not play audio until the crossover is loaded**, or you risk damaging the tweeter.

1. Open `http://<speaker-ip>/bq` in your browser.
2. Click **Import from file...** (bottom right) and select `astound2s_crossover_lr4.json` (4th-order Linkwitz-Riley 3000 Hz HP / 3250 Hz LP).
3. Click **Apply** (top left of the Filter Chain).
4. Click **Commit to flash** (bottom left) and confirm it says `In sync with flash`.

### 5. Power & Playback
1. Unplug from your PC and connect to your USB-C PD power supply (the Speaker tab should show ~`15.0 V` under Supply).
2. *(Optional)* On the **Speaker** tab, rename the speaker and enable **Sendspin** if using Music Assistant, then click **Restart now**.
3. *(Optional Stereo Pair)* If using two speakers, set **Output Channel** to **Left** on one speaker and **Right** on the other.

---

## Credits & License
- Based on [rbouteiller/airplay-esp32](https://github.com/rbouteiller/airplay-esp32).
- Hardware pinout and crossover reference from HouseWaves' alt-firmware documentation.
- Licensed under **GPL-3.0-or-later** (see `LICENSE` and `LICENSE-EXCEPTION`). Not affiliated with Apple Inc. or HouseWaves.
