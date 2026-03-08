# CLAUDE.md — LowCostLoRaGw Codebase Guide

This file provides context for AI assistants working in this repository.

---

## Project Overview

**LowCostLoRaGw** is an open-source LoRa IoT gateway project developed at the University of Pau, France. It runs on a Raspberry Pi and receives LoRa wireless transmissions from low-power end-devices (Arduino-based sensors), then forwards the data to cloud platforms.

- **Hardware target:** Raspberry Pi 1B+, 2, or 3 with an SX1272/SX1276 LoRa radio module
- **Protocol:** Custom LoRa packet format + optional native LoRaWAN
- **License:** GNU GPL v3+
- **Project website:** http://cpham.perso.univ-pau.fr/LORA/RPIgateway.html

---

## Repository Structure

```
LowCostLoRaGw/
├── README.md                    # Top-level project documentation
├── Arduino/                     # Arduino sketches for end-devices
│   ├── Arduino_LoRa_Gateway/    # Arduino-based gateway sketch (not the Pi gateway)
│   ├── Arduino_LoRa_Simple_temp/
│   ├── Arduino_LoRa_Generic_Sensor/
│   ├── Arduino_LoRa_Ping_Pong/
│   ├── Arduino_LoRa_InteractiveDevice/
│   ├── Arduino_LoRa_ucamII/
│   └── libraries/
│       ├── SX1272/              # Core LoRa radio driver (Arduino version)
│       ├── Base64/
│       ├── LowPower/
│       ├── RTCZero/
│       └── uCam/
└── gw_full_latest/              # Main Raspberry Pi gateway implementation
    ├── lora_gateway.cpp         # Core gateway program (C++, 1847 lines)
    ├── SX1272.cpp / SX1272.h    # SX1272 radio chip driver (C++, ~8400 lines)
    ├── arduPi.cpp / arduPi.h    # GPIO/SPI abstraction for RPi 1
    ├── arduPi_pi2.cpp / .h      # GPIO/SPI abstraction for RPi 2/3
    ├── LoRaActivitySharing.cpp  # LoRa Activity Sharing (LAS) feature
    ├── makefile                 # Build system
    ├── radio.makefile           # Radio-specific compiler flags
    ├── gateway_conf.json        # Main gateway configuration
    ├── clouds.json              # Cloud integration config
    ├── start_gw.py              # Gateway launcher script
    ├── post_processing_gw.py    # Data post-processing pipeline (Python, 1229 lines)
    ├── log_gw.py                # Log management
    ├── loraWAN.py               # LoRaWAN packet handling
    ├── clouds_parser.py         # Dynamic cloud loader
    ├── libSMS.py                # SMS utility library
    ├── Cloud*.py                # One file per cloud integration
    ├── key_*.py                 # API credentials (NOT committed; create locally)
    ├── scripts/
    │   ├── basic_config_gw.sh   # Minimal setup (sets gateway ID from MAC)
    │   ├── config_gw.sh         # Full setup (WiFi AP, Bluetooth, MongoDB, Apache)
    │   ├── start_gw.sh          # Shell-level startup
    │   └── update_gw.sh         # Auto-update from repository
    ├── gw_web_admin/            # Web-based admin dashboard
    │   └── admin/
    │       ├── index.php
    │       ├── libs/python/     # Python backend called by PHP
    │       ├── libs/sh/         # Shell helpers
    │       └── libs/js/         # Frontend JavaScript
    ├── downlink/                # Downlink message support
    ├── aes-python-lib/          # LoRaWAN AES encryption
    ├── sensors_in_raspi/        # DHT22 and other RPi-side sensor support
    ├── php/                     # PHP data visualization scripts
    ├── 3GDongle/                # 3G/cellular connectivity
    ├── ucam-images/             # Micro camera image support
    └── rapidjson/               # Embedded JSON parser (C++)
```

---

## Languages and Technologies

| Language    | Used For                                              |
|-------------|-------------------------------------------------------|
| C++         | Core gateway program, radio driver, GPIO abstraction  |
| Python 2/3  | Post-processing pipeline, cloud integrations, tools   |
| Arduino/C++ | End-device sketches                                   |
| Bash        | System configuration and startup scripts              |
| PHP         | Web admin backend                                     |
| JavaScript  | Web admin frontend (jQuery, SB Admin 2 template)      |
| JSON        | Configuration files                                   |

---

## Architecture and Data Flow

```
[LoRa End-Device] --radio--> [SX1272 chip]
                                  |
                           lora_gateway (C++)          # low-level radio receive
                                  |  (stdout pipe)
                     post_processing_gw.py             # parse, filter, route
                                  |  (stdout pipe)
                           log_gw.py                   # write logs
                                  |
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
              Cloud*.py scripts          MongoDB (local)
          (ThingSpeak, Firebase, etc.)
```

`start_gw.py` reads `gateway_conf.json` and assembles this pipeline at runtime:
```
sudo ./lora_gateway [flags] | python post_processing_gw.py [flags] | python log_gw.py
```

---

## Key Configuration Files

### `gw_full_latest/gateway_conf.json`

Controls all runtime behavior:

```json
{
  "radio_conf": {
    "mode": 1,        // LoRa mode (1–10, determines BW/CR/SF)
    "bw": 500,        // Bandwidth in kHz
    "cr": 5,          // Coding rate
    "sf": 12,         // Spreading factor
    "ch": -1,         // Channel (-1 = use freq directly)
    "freq": -1        // Frequency in MHz (-1 = use channel)
  },
  "gateway_conf": {
    "gateway_ID": "000000XXXXXXXXXX",  // Set by basic_config_gw.sh from MAC
    "wappkey": false,    // Application key filtering
    "raw": false,        // Pass raw bytes to post-processing
    "aes": false,        // Enable AES decryption
    "downlink": 0,       // Downlink support (0=off)
    "dht22": 0,          // Local DHT22 sensor (0=off)
    "status": 600,       // Status report interval (seconds)
    "log_post_processing": true
  },
  "alert_conf": {
    "use_mail": false,   // Email alerts
    "use_sms": false     // SMS alerts
  }
}
```

### `gw_full_latest/clouds.json`

Lists cloud integrations. Each entry has:
- `"script"`: Python script to invoke
- `"enabled"`: `true`/`false` to activate
- `"write_key"`: API key (or use `key_*.py` credential files)

Top-level keys: `"clouds"`, `"encrypted_clouds"`, `"lorawan_encrypted_clouds"`

---

## Build System

All compilation happens inside `gw_full_latest/`. Compiler flags come from `radio.makefile` (defines `PA_BOOST`, `MAX_DBM`, etc.).

### Common make targets

```bash
# Standard RPi 1
make lora_gateway

# RPi 2 or 3 (most common; creates symlink lora_gateway -> lora_gateway_pi2)
make lora_gateway_pi2

# RPi 2/3 with downlink support
make lora_gateway_pi2_downlink

# LoRa Activity Sharing variant
make lora_las_gateway_pi2

# Clean build artifacts
make clean
```

### Key compiler flags

| Flag               | Meaning                            |
|--------------------|------------------------------------|
| `-DRASPBERRY`      | Raspberry Pi target                |
| `-DRASPBERRY2`     | RPi 2/3 optimized GPIO             |
| `-DIS_RCV_GATEWAY` | Receive-mode gateway               |
| `-DIS_SEND_GATEWAY`| Transmit-mode (testing only)       |
| `-DDOWNLINK`       | Enable downlink feature            |
| `-DLORA_LAS`       | Enable LoRa Activity Sharing       |
| `-DWINPUT`         | Enable stdin commands at runtime   |
| `-DW_NET_KEY`      | Enable network key filtering       |
| `-DPABOOST`        | Use PA_BOOST amplifier pin         |
| `-DMAX_DBM=14`     | Limit TX power (regulatory)        |

---

## Running the Gateway

```bash
# Recommended: use the launcher
cd gw_full_latest
sudo python start_gw.py

# Or directly (bypasses start_gw.py config parsing)
sudo ./lora_gateway --mode 1 | python post_processing_gw.py | python log_gw.py

# Interactive command interface (start/stop/configure from shell)
./cmd.sh
```

### Initial Setup

```bash
# Minimal setup (sets gateway_ID from MAC address)
sudo ./scripts/basic_config_gw.sh

# Full setup (WiFi AP, Bluetooth, MongoDB, Apache)
sudo ./scripts/config_gw.sh
```

After setup, the gateway auto-starts on reboot.

---

## Cloud Integrations

Each cloud is a standalone Python script named `Cloud<ServiceName>.py`. They are dynamically loaded by `post_processing_gw.py` based on `clouds.json`.

| Script                   | Platform            |
|--------------------------|---------------------|
| `CloudThingSpeak.py`     | ThingSpeak          |
| `CloudFireBase.py`       | Firebase (plain)    |
| `CloudFireBaseAES.py`    | Firebase (AES)      |
| `CloudFireBaseLWAES.py`  | Firebase (LoRaWAN)  |
| `CloudGroveStreams.py`    | GroveStreams         |
| `CloudMongoDB.py`        | Local MongoDB       |
| `CloudSMS.py`            | SMS notifications   |
| `CloudOrion.py`          | WAZIUP Orion        |

**Adding a new cloud integration:**
1. Create `gw_full_latest/Cloud<YourService>.py` implementing the standard interface
2. Add an entry in `clouds.json` with `"enabled": true`
3. Create `key_<YourService>.py` with credentials (never commit this file)

See `gw_full_latest/README-NewCloud.md` for the full integration guide.

---

## API Credential Files

Files matching `key_*.py` contain cloud API keys and must be created locally. They are not tracked in git. Examples:

- `key_ThingSpeak.py` — `CHANNEL_ID`, `WRITE_API_KEY`
- `key_FireBase.py` — `FIREBASE_URL`, `FIREBASE_SECRET`
- `key_GroveStreams.py` — `CS_API_KEY`

---

## Arduino End-Device Sketches

Located in `Arduino/`. Each subfolder is a self-contained Arduino sketch:

| Sketch                          | Purpose                              |
|---------------------------------|--------------------------------------|
| `Arduino_LoRa_Simple_temp`      | Periodic temperature sensor          |
| `Arduino_LoRa_Generic_Sensor`   | Configurable multi-sensor            |
| `Arduino_LoRa_Ping_Pong`        | Bidirectional test with ACK          |
| `Arduino_LoRa_InteractiveDevice`| Manual command sender                |
| `Arduino_LoRa_ucamII`           | Micro camera image transmission      |
| `Arduino_LoRa_Gateway`          | Arduino acting as gateway (not RPi)  |

The `SX1272` Arduino library in `Arduino/libraries/SX1272/` is the Arduino-side counterpart to `gw_full_latest/SX1272.cpp`.

---

## Web Admin Interface

- **URL:** `http://192.168.200.1/admin` (over WiFi AP) or gateway LAN IP
- **Stack:** Apache2 + PHP5 + Python backend + jQuery frontend
- **Template:** SB Admin 2 Bootstrap dashboard
- **Location:** `gw_full_latest/gw_web_admin/admin/`
- PHP calls Python scripts in `libs/python/` and shell scripts in `libs/sh/` to manage the gateway

---

## WiFi Access Point

When configured, the gateway creates:
- **SSID:** `WAZIUP_PI_GW_XXXXXXXXXX` (where X is the gateway ID)
- **IP:** `192.168.200.1`
- **Password:** `loragateway` (default)
- **Services:** dnsmasq (DHCP), hostapd

---

## Naming Conventions

| Item                    | Convention                              | Example                      |
|-------------------------|-----------------------------------------|------------------------------|
| Cloud modules           | `Cloud<ServiceName>.py`                 | `CloudThingSpeak.py`         |
| Credential files        | `key_<ServiceName>.py`                  | `key_ThingSpeak.py`          |
| Configuration files     | `<name>_conf.json` or `<name>_conf.sh`  | `gateway_conf.json`          |
| Setup scripts           | `<action>_<component>.sh`               | `config_gw.sh`               |
| Arduino sketches        | `Arduino_LoRa_<Purpose>/`               | `Arduino_LoRa_Simple_temp/`  |
| Compiled binaries       | `lora_gateway[_variant]`                | `lora_gateway_pi2_downlink`  |

---

## Testing

There is no automated test framework. Manual testing is done via:

- **LoRaWAN unit tests:** `gw_full_latest/test-loraWAN-1.py`, `-2.py`, `-3.py`
- **Ping-pong test:** Flash `Arduino_LoRa_Ping_Pong` sketch; verifies round-trip LoRa communication
- **Smoke test:** Run `sudo python start_gw.py` and observe log output

---

## Important Notes for AI Assistants

1. **No requirements.txt:** Python dependencies are documented in README.md and installed via `scripts/config_gw.sh`. Do not create a requirements.txt unless asked.

2. **Python 2 compatibility:** The Python scripts were originally written for Python 2 and may use `print` statements, `urllib2`, etc. Be careful with Python 3 migration.

3. **Credential files are sensitive:** Never add `key_*.py` files or populate passwords/API keys in JSON configs. The `.gitignore` currently only excludes `.DS_Store` — flag this if adding secrets.

4. **Hardware-specific code:** `arduPi.cpp` and `SX1272.cpp` contain direct hardware register access. Do not refactor without understanding the RPi GPIO/SPI peripheral model.

5. **Compiled binary symlink:** `make lora_gateway_pi2` deletes `lora_gateway` and replaces it with a symlink to `lora_gateway_pi2`. Always use `sudo ./lora_gateway` regardless of RPi model.

6. **Pipe-based IPC:** The three processes (`lora_gateway`, `post_processing_gw.py`, `log_gw.py`) communicate via Unix pipes (stdout → stdin). Changes to output format in C++ must be matched in Python parsing logic.

7. **Dynamic cloud loading:** `post_processing_gw.py` reads `clouds.json` and calls enabled cloud scripts as subprocesses. Adding a cloud only requires adding the script and a JSON entry — no changes to core pipeline code needed.

8. **Gateway ID:** Derived from the RPi MAC address by `basic_config_gw.sh`. It is stored in `gateway_conf.json` as `gateway_ID` and also written to `gateway_id.txt`. Do not hardcode this value.
