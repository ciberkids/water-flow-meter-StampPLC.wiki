# Water Flow Meter — StampPLC

An eight-channel water flow monitor on an M5Stack StampPLC (ESP32-S3), with a 240 × 135 panel, Modbus
RTU, MQTT and Home Assistant discovery.

**Documentation lives in the repository and is versioned with the code.** This wiki is orientation
only — every page here points at the file that actually holds the detail, so there is nothing for the
two to disagree about.

> ⚠️ **Every page here is generated, and edits made in this editor will be destroyed.** CI republishes
> the whole wiki on each push to `main`, so a correction typed here survives until the next merge and
> then vanishes with nothing reporting it. Edit the source instead:
> `tools/wiki/sync.sh` for these orientation pages, `tools/wiki/pages/*.md` for the long ones, and
> `tools/wiki/gen-registers.mjs` for the register reference — which reads the firmware headers, so an
> address is corrected by correcting the header.

## Start here

| If you want to | Read |
| --- | --- |
| See everything the project offers: its purpose, meter configuration, communication and the web app | [[Features and Capabilities]] |
| Edit anything about the panel's screens | [[UI Dataset Contract]] — **read this first**, two of the four JSON files are generated |
| See every screen and how to move between them | [[Screen Navigation]] — the menu tree, generated from the dataset |
| See what every screen looks like | [[Screen Gallery]] — a picture of each, from the web designer |
| Understand the interaction model | `docs/Requirements/feature addition/Display_UI_Requirements.md` |
| See a specific screen's agreed layout | `docs/Requirements/feature addition/Display_Per_Screen_Spec.md` |
| Wire something new into the firmware | `docs/Requirements/feature addition/UI_Firmware_Interface.md` |
| Put a menu pack on the SD card | [[SD Card]] — the card's file layout, and what is not built yet |
| Switch the device to a different UI | Hold **UP + DOWN + ENTER for 3 s** — the Select Menu. It is firmware-drawn and in no screen table, so nothing on the panel advertises it; `docs/Requirements/Gesture_Reference.md` §3.6 |
| Integrate over Modbus | [[Modbus Registers]] — the whole map, generated from the firmware headers |
| Read telemetry into Home Assistant | [[MQTT]] |
| Get a device onto a network | [[WiFi]] |
| Choose between the three | [[Communications]] |

## The one thing worth knowing before you edit

Four JSON artefacts describe the panel and **two of them are generated**:

| File | |
| --- | --- |
| `docs/Requirements/feature addition/screens/<id>.json` | authored — one per screen, the agreed geometry |
| `ui_value_catalogue.cpp` + `ui_settings_types.cpp` | authored (C++) — what the UI may reference |
| `web/mockup/src/data/actionManifest.json` | **generated** from the C++ above |
| `web/mockup/src/data/screens.json` | **generated** from the requirement files + the manifest |

Editing a generated file works locally and then vanishes the next time the generator runs, with CI
reporting a diff nobody expected. [[UI Dataset Contract]] says which to edit instead.
