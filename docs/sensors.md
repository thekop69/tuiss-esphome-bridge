# Sensors and what they tell you

**Where to find them:** in Home Assistant, go to **Settings → Devices & services → ESPHome** and open your bridge. Those marked *diagnostic* are in the page's **Diagnostic** section. With two blinds on a bridge, each blind's names start with its `prefix`, such as "Left Model".

They're easier to check here than in ESPHome's logs. The bridge logs most sensor values at a level the template hides, and some, like Model, only once after a restart.

## For each blind

| Sensor | What it shows | Updated |
|---|---|---|
| **Status** | What the bridge is doing with the blind (see below) | On each change |
| **Position** | Where the blind last said it was. 100 is open, 0 is closed | After a move, a battery check or Refresh Position |
| **Battery Status** | Normal or Low. The blinds don't give a percentage | After each move, on `battery_interval`, and every 6 hours while Low |
| **Battery Last Updated** | When the blind last answered a battery check | With Battery Status |
| **Signal Strength** | How well the bridge hears the blind, in dBm. Closer to 0 is better: above -75 is good, below -90 expect failed moves | At most once a minute, and only for a change of 3 dB or more |
| **Last Heard** (*diagnostic*) | Minutes since the bridge last heard anything from the blind | Every 15 minutes, or at once when a quiet blind comes back |
| **Model** (*diagnostic*) | What the blind calls itself, such as TS5200 | When the blind is first heard after a restart |

### Status

| Status | Meaning |
|---|---|
| Idle | Nothing to do. The last move finished |
| Sending | Connecting to the blind to send a command |
| Retrying | The connection failed, and it's trying again, up to twice |
| Moving | The blind has the command and is on its way |
| Stopped | Stop was pressed, and the bridge is finding out where the blind is |
| Failed | It couldn't connect, so the blind never got the command |
| No response | The blind got the command but didn't report arriving within 2 minutes, or couldn't be asked where it stopped |

## For the bridge

| Sensor | What it shows | Use it to |
|---|---|---|
| **Wi-Fi Signal** (*diagnostic*) | The bridge's own Wi-Fi signal in dBm, every minute | Tell weak Wi-Fi from weak Bluetooth |
| **Wi-Fi Network** (*diagnostic*) | The network it's on | Check it joined the right one |
| **Wi-Fi Access Point** (*diagnostic*) | The address of the access point it's on | See which mesh node it picked |
| **Last Restart** (*diagnostic*) | When the bridge last started | Tell a restart from a Wi-Fi drop: if the bridge went unavailable and this didn't change, it was the connection |

## Buttons

| Button | What it does |
|---|---|
| **Refresh Position** (each blind) | Asks the blind where it is, without moving it. Use it after moving the blind with the Tuiss app or its remote |
| **Check Battery** | Asks every blind on the bridge for its battery status |
| **Restart** | Restarts the bridge |

## Get told when something's wrong

- **Last Heard above 60** for a blind usually means a flat battery or a blocked signal.
- **Status** changing to Failed or No response means a move may not have happened.
- **Battery Status** changing to Low means it's time to charge.

For example, as a Home Assistant automation. Use your own entity names:

```yaml
alias: Blind not heard for an hour
triggers:
  - trigger: numeric_state
    entity_id: sensor.tuiss_bridge_last_heard
    above: 60
actions:
  - action: persistent_notification.create
    data:
      title: Blind not heard for an hour
      message: Check the blind's battery and that the bridge is close enough.
```
