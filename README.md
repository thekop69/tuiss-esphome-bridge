# Tuiss blinds on ESPHome

An ESPHome template that turns an ESP32 into a bridge for **Tuiss SmartView** Bluetooth blinds. The ESP32 talks to the blinds itself, and Home Assistant sees ordinary covers. Everything stays on your own network.

> **Status: early version.** Tested on a TS5200 and a TS5100 (22 Dec 2026). On the TS5100, Stop has a known problem (see below). Two blinds on one bridge haven't been tested with this version yet.

## Is this the right one for you?

| | This template | [Tuiss2HA](https://github.com/pink88/Tuiss2HA) |
|---|---|---|
| What it is | Firmware settings for an ESP32 | A Home Assistant integration, installed with HACS |
| Bluetooth | The ESP32 connects to the blinds and does the retries | Home Assistant connects, through Bluetooth proxies or its own adapter |
| Good for | A dedicated ESP32 near one or two blinds | Many blinds, or if you already have Bluetooth proxies |
| Speed, limits, timers, presets | No | Yes |

Don't use both on the same blind: a blind takes one Bluetooth connection at a time.

## Blinds

| Model | Status |
|---|---|
| TS5200 | Tested |
| TS5100 | Tested, except Stop. The blind stops, but its Status and Position don't update until its next move, and Refresh Position and Check Battery do nothing for up to 2 minutes after the move began. A fix is being tested |
| TS5300 | Not tested yet. Tuiss2HA lists it next to the TS5200 as working with the same commands |
| Others | Not tested. Tuiss2HA lists TS3000, TS2600, TS2900, TS5001 and TS5101 as working |

The **Model** sensor shows what your blind calls itself.

## Hardware

![USB power to an ESP32 in a plastic case, Wi-Fi to Home Assistant, Bluetooth to one or two blinds](docs/how-it-connects.svg)

There's nothing to wire or solder. The ESP32 only needs USB power, and it reaches the blinds over Bluetooth.

| Part | Notes | Buy |
|---|---|---|
| ESP32 board | Set as `esp32dev`. An ESP32-S3 or C3 should work with its own `board` name, but isn't tested. The ESP32-S2 has no Bluetooth | [The one used here (AliExpress)](https://www.aliexpress.com/item/1005008897879198.html) |
| Case | Plastic. Metal blocks Wi-Fi and Bluetooth. ESP32 boards come in different widths and pin counts, so check that yours fits | [The one used here (Amazon UK)](https://www.amazon.co.uk/dp/B0CQZ229QY) |
| USB cable and 5 V supply | Any phone charger | |

Put it in the same room as the blinds. A blind's **Signal Strength** above about -75 dBm is good; below -90 dBm expect failed moves.

## Set up

You need ESPHome 2026.7.4 or newer.

**[Step-by-step guide](docs/setup.md)**, from an empty ESP32 to a working blind. In short:

1. Set the blind up in the Tuiss app, including its top and bottom limits.
2. Add your [secrets](examples/secrets.example.yaml) to ESPHome.
3. Install [find-blinds.yaml](examples/find-blinds.yaml) over USB. Its log shows each blind's address and model.
4. Replace it with [one-blind.yaml](examples/one-blind.yaml) or [two-blinds.yaml](examples/two-blinds.yaml), with your addresses in it.
5. Add the bridge to Home Assistant, and close the Tuiss app. While the app is connected to a blind, the bridge can't be.

Or let Claude help: give it this repo and ask it to set up your blinds. It follows [CLAUDE.md](CLAUDE.md).

ESPHome fetches the template from GitHub when it builds. To choose when you get changes, set `ref:` to a release instead of `main`.

### Settings for each blind

| Setting | Default | What it does |
|---|---|---|
| `blind` | `blind` | Short id, lower case. Must differ for each blind on the bridge |
| `mac` | none | The blind's Bluetooth address |
| `cover_name` | `Blind` | The cover's name in Home Assistant |
| `prefix` | empty | Goes before the other names. End it with a space: `"Left "` |
| `battery_interval` | `168h` | How often to check the battery when the blind isn't moving |

`bridge.yaml` takes `board` and `scan_active` (see the file).

## What you get

- For each blind: a **cover** with open, close, stop and position, plus its **Status**, **Position**, **Battery Status**, **Signal Strength** and a **Refresh Position** button.
- Diagnostic sensors: each blind's **Model** and **Last Heard**, and the bridge's Wi-Fi and last restart.

**[What every sensor means](docs/sensors.md)**, where to find it, and how to get an alert from it.

## Good to know

- **The cover jumps to its new position at the end.** The blind only reports when it arrives, so until then you see opening or closing.
- **A move can take up to a minute or so**, because the bridge connects first. It stays disconnected in between to save the blind's battery.
- **On its very first start the cover shows open**, whatever the blind is doing. The bridge asks the blind from 3 minutes after that start, and corrects it.
- **Just after a restart, moves can fail** for two or three minutes while the ESP32's Bluetooth settles.
- **Blinds on one bridge connect one at a time.** Two connects at once tended to both fail. More than two blinds isn't tested.

| You see | Try |
|---|---|
| Status "Failed" | Close the Tuiss app, then check Signal Strength and move the bridge closer |
| Status "No response" | The blind took the command but didn't report arriving. Press Refresh Position |
| Last Heard keeps rising | The blind's battery may be flat, or the bridge is too far away |
| Model is empty | Set `scan_active: true` for `bridge.yaml` |

## Credits and licence

The Bluetooth commands match those in [Tuiss2HA](https://github.com/pink88/Tuiss2HA) by pink88 and contributors (GPL-3.0). This template is also [GPL-3.0](LICENSE). It isn't made or endorsed by Tuiss or Blinds 2go.
