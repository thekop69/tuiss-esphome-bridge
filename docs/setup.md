# Set up a bridge, step by step

This uses ESPHome Device Builder, the ESPHome add-on or app for Home Assistant. Button names can differ a little between versions.

**You need:** ESPHome 2026.7.4 or newer, an ESP32, a USB cable that carries data (some only charge), and blinds already set up in the Tuiss app.

## 1. Add your secrets

Open the secrets file (`secrets.yaml`) in ESPHome. Add the lines from [secrets.example.yaml](../examples/secrets.example.yaml) with your own values. If you already have `wifi_ssid` and `wifi_password`, keep those.

## 2. Find your blinds' addresses

1. Download [find-blinds.yaml](../examples/find-blinds.yaml).
2. In ESPHome, choose **Create device**, then **Import from File**, and pick it.
3. If your board isn't a common ESP32 dev board, change `board:`.
4. Plug the ESP32 in and choose **Install**. The first install has to be over USB.
5. Close the Tuiss app, put the ESP32 near the blinds, and open **Logs**. Within a minute you should see a line for each blind:

   ```
   TS5200  mac: "AA:BB:CC:DD:EE:01"  signal: -61 dBm
   ```

6. Write down each address. If you have several blinds, the strongest signal (closest to 0) is usually the nearest one.

Already have the address from the blind's tag? You can skip this and import the file from step 3 instead.

## 3. Install the bridge

1. Click **Edit** on the same device. Replace everything with [one-blind.yaml](../examples/one-blind.yaml) or [two-blinds.yaml](../examples/two-blinds.yaml).
2. Put your address in each `mac:`. Set `board:` if you changed it before.
3. Change the names if you like: `friendly_name`, `cover_name` and `prefix`. Leave `name` alone for now, so ESPHome can still find the device over Wi-Fi.
4. **Save**, then **Install** again. This time it can go over Wi-Fi.

For example, a bridge with a left and a right blind in a study would change these lines in `two-blinds.yaml`:

```yaml
esphome:
  name: tuiss-bridge
  friendly_name: Study Blinds
```

```yaml
      - path: blind.yaml
        vars:
          blind: left
          cover_name: "Blind Left"
          prefix: "Left "
          mac: "AA:BB:CC:DD:EE:01"
```

## 4. Add it to Home Assistant

Home Assistant usually finds the bridge by itself: **Settings → Devices & services**, then add the discovered ESPHome device. If it doesn't, choose **Add integration → ESPHome** and enter `tuiss-bridge.local` or the bridge's IP address. If it asks for an encryption key, use `tuiss_bridge_api_key`.

## 5. Try it

1. Wait about 5 minutes after the first start. The cover shows open until the bridge has asked the blind where it is, and Bluetooth needs a moment to settle.
2. Check that **Model** and **Signal Strength** have values, and that **Position** matches the blind.
3. Open, close and stop the blind from Home Assistant. **Status** should go Sending, Moving, then Idle.

If something's wrong, check what the [sensors](sensors.md) say, see the table in the [README](../README.md#good-to-know), and look at the bridge's logs in ESPHome.

## Rather have Claude do it?

Open this repo in [Claude Code](https://claude.com/claude-code), or give Claude the link to it, and say something like *"Help me set up a bridge for my two Tuiss blinds"*. [CLAUDE.md](../CLAUDE.md) tells it how. Keep your passwords and keys out of the chat: type them into `secrets.yaml` yourself.
