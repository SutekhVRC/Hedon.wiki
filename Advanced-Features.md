# Hedon OSC API

Your avatar can control Hedon, not just your toys. With a few parameters you can turn Hedon on from your expression menu, switch groups of toys on and off, stop every toy in an emergency, or show a toy's battery on your avatar.

The API is still young and only has a few endpoints so far. Ideas for more are welcome in the [Discord](https://discord.gg/C8ACSGSyfq).

## Before you start

The parameters you use need to be **synced** parameters. That means either:

- listed in your avatar's VRCExpressionParameters, or
- driven by a Contact or PhysBone component.

All the addresses below are avatar parameter names. On the wire they start with `/avatar/parameters/`, so `hedon/api/state` is really `/avatar/parameters/hedon/api/state`. On your avatar you just use the short name.

## At a glance

| What it does | Parameter | Type | Direction |
|---|---|---|---|
| [Turn Hedon on (and scan) or off](#turning-hedon-on-and-off) | `hedon/api/state` | bool | Avatar to Hedon |
| [Switch toys by anatomy](#switch-toys-by-anatomy) | `hedon/api/anatomy/{ANATOMY}/enabled` | bool | Avatar to Hedon |
| [Panic stop](#panic-stop) | `hedon/api/panic` | bool | Avatar to Hedon |
| [Toy battery](#toy-battery) | `hedon/osc_data/{toy_name}/{toy_duplicate_id}/battery` | float | Hedon to avatar |

## Turning Hedon on and off

`hedon/api/state` (bool)

| Set it to | While Hedon is | What happens |
|---|---|---|
| `true` | **Off** | Hedon turns on and scans for toys for the [Scan time](https://github.com/SutekhVRC/Hedon/wiki/Hedon-Settings#scan-time) set in Settings > Toys (30 seconds by default) |
| `false` | **On** | Hedon turns off and stops any scan in progress |

Anything else does nothing: `true` while it's already on, or `false` while it's already off. That makes it safe to wire to a menu toggle.

Before 0.9.0, when the app was called VibeCheck, these parameters started with `vibecheck/` instead of `hedon/` (e.g. `vibecheck/api/state`). Rename them on your avatar to the `hedon/` names above. Older versions also used `vibecheck/state` to turn the app on: use `hedon/api/state` instead.

## Switch toys by anatomy

`hedon/api/anatomy/{ANATOMY}/enabled` (bool)

Turns every motor on every connected toy with that [anatomy tag](https://github.com/SutekhVRC/Hedon/wiki/Toy-Options-List#anatomy) on (`true`) or off (`false`). Works while Hedon is on. Motors turned off stop straight away.

For example, `hedon/api/anatomy/Vagina/enabled` set to `false` turns off every toy tagged `Vagina`. Pair it with your SPS socket toggles so the toys follow whichever sockets are active.

`{ANATOMY}` can be any of these (capitals don't matter):

```
Anus        Breasts     Buttocks    Chest       Clitoris
Face        Feet        FootL       FootR       HandLeft
HandRight   Hands       Labia       Mouth       NA
Nipples     Penis       Perineum    Testicles   Thighs
Vagina      Vulva       Wrist
```

## Panic stop

`hedon/api/panic` (bool)

Set it to `true` to stop every toy at once, exactly like the **Stop** button in the sidebar or **Ctrl + Alt + P**. A float of `0.5` or more also counts as `true`. Works while Hedon is on.

It can only stop: setting it back to `false` does nothing, so toys stay stopped until you press **Resume** in the app. That way a parameter that gets stuck or flips by accident can never start your toys again.

A menu button or a "safe word" contact works well for this. More in [Panic Stop](https://github.com/SutekhVRC/Hedon/wiki/Panic-Stop).

## Toy battery

`hedon/osc_data/{toy_name}/{toy_duplicate_id}/battery` (float, `0.0` to `1.0`)

Hedon sends the toy's battery level to your avatar, where `0.0` is empty and `1.0` is full. Turn it on per toy with **OSC data** in [Toy settings](https://github.com/SutekhVRC/Hedon/wiki/Toy-Options-List#osc-data).

The easy way to get the name right is to click the clipboard icon next to *OSC Data* while the toy is connected. If you're writing it by hand:

- `toy_name` is the toy's name in lowercase, with spaces turned into underscores.
- `toy_duplicate_id` tells two of the same toy apart. It starts at `0`, so with only one of that toy it's always `0`. Keep it in mind if you own a matching pair.
