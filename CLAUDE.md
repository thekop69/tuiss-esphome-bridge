# Instructions for Claude

This repo is an ESPHome template that turns an ESP32 into a Bluetooth bridge for Tuiss SmartView blinds. People open it with you either to **set up their own bridge** or to **change the template**.

## Files

- `bridge.yaml`: settings for the whole ESP32. Included once.
- `blind.yaml`: one blind. Included once per blind, with its own `blind` id and `mac`.
- `examples/`: complete device files that import the two above from GitHub, `find-blinds.yaml` to discover addresses, and `secrets.example.yaml`.
- `docs/setup.md`: the setup steps for people. Follow the same order.
- `docs/sensors.md`: what every sensor, status and button means. Update it when you add or change an entity.

## Setting up a bridge for someone

1. Ask how many blinds the bridge will control, which ESP32 board they have, and how they run ESPHome (Home Assistant or the command line). Check that it's 2026.7.4 or newer.
2. If they don't know the blinds' addresses, start with `examples/find-blinds.yaml`. An iPhone app can't show them, because iOS hides Bluetooth addresses.
3. Write their device file from `one-blind.yaml` or `two-blinds.yaml`. Keep the GitHub import rather than copying `blind.yaml` into it. Their changes belong in their own file.
4. Check it with `esphome config <file>` if you can run it. Otherwise ask them to use Validate.
5. Help them install it, add it to Home Assistant and test it.

Rules:
- **Never ask for passwords or keys, and don't read their `secrets.yaml`.** Use `!secret` names and let them fill in the values.
- **Ask before flashing a board or moving a blind.** Something may be in the blind's way.
- Don't guess a MAC address or a blind model.
- `blind` ids are lower case letters, digits and underscores, start with a letter, and differ within a bridge. `prefix` ends with a space.
- To change one thing from the template, use ESPHome's `!extend` or `!remove` in their own file.

## Finding a fault

Start with the bridge's logs (tag `tuiss`) and these entities:

| Clue | Likely cause |
|---|---|
| Status `Failed`, log "couldn't connect" | The Tuiss app or another Bluetooth proxy is connected, the signal is weak, or the bridge started less than 3 minutes ago |
| Status `No response` | The blind took the command but its arrival report was lost. Refresh Position shows where it is |
| Last Heard rising | Flat battery, out of range, or a wrong `mac` |
| Model empty, Signal Strength fine | Set `scan_active: true` for `bridge.yaml` |
| Position wrong after using the app or the remote | Expected: the bridge can't see those moves. Press Refresh Position |

## Changing the template

- Keep it general. No names, rooms, real MAC or IP addresses, or keys. Example addresses start `AA:BB:CC:DD:EE:`.
- `bridge.yaml` and `blind.yaml` can't use `!secret`: ESPHome refuses it in files imported from GitHub.
- Every id in `blind.yaml` starts with `${blind}_`, so that it can be included more than once. Renaming an entity or a saved global breaks existing users' dashboards or loses their saved position.
- Keep these protections, which each fixed a real fault:
  - `on_disconnect` stops the connect and battery scripts. ESPHome never finishes a script whose Bluetooth write was cut off, and that blocked every later command.
  - `ble_connect_owner` lets one blind connect at a time. Two at once both failed.
  - `connect` waits until the ESP32 gives up by itself. Giving up earlier left the attempt running in the background, so the retry was refused, and a link that opened late was closed again.
  - `connect` sets the client's state to `DISCOVERED` instead of using `ble_client.connect`. That action skips the steps where ESPHome stops scanning and gives Bluetooth priority over Wi-Fi, and passes on the wrong address type (public; the blinds' are random).
  - `motion_timeout` clears a move that never reports arriving, and closes the link.
- To test local changes, copy an example and replace the GitHub block with `!include` entries: `file:` plus the same `vars:`. Run `esphome config` on one and two blinds, then `esphome compile`. Passing `config` doesn't check the C++ in the lambdas.
- Only call a blind model tested once someone has moved a real one with this template.

## Bluetooth commands

Write to characteristic `00010405-…-1910`, and listen on `00010304-…-1910`, both in service `00010203-0405-0607-0809-0a0b0c0d1910`. The commands match [Tuiss2HA](https://github.com/pink88/Tuiss2HA).

| Bytes | Meaning |
|---|---|
| `FF 03 03 03 03 78 78 78 78 78 78` | Sent after connecting, to keep the link open |
| `FF 78 EA 41 BF 03 lo hi` | Move to a position in tenths of a percent (1000 = open, 0 = closed) |
| `FF 78 EA 41 5F 03 01` | Stop |
| `FF 78 EA 41 D1 03 01` | Ask for the position |
| `FF 78 EA 41 F0 03 01` | Ask for the battery status |

In a reply, byte 4 says what it is: `D1` position, `D2` arrival or battery, `D4` command accepted. The position is `(byte 7 + 256 × byte 8) / 10`.
