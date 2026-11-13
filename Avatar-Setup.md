# Avatar Setup

VibeCheck isn't tied to any Unity prefabs/setups. You can use VibeCheck with any animator logic you want to make; VibeCheck supports boolean and float parameters. This could be a single VRChat Contact Receiver, or a complex feature set where an animator sends different float/boolean values to different motors on a toy. This allows fun interactions with your avatar like slapping a butt or pulling a chain etc.

## OSC

- Each feature (motor) of a toy can be assigned to one or more OSC parameters. Add them on the toy's page under **Input > Parameters** (see the [Toy Options List](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#feature-settings)).
- VibeCheck toy input reads float and boolean parameters.
- If you add a parameter to an avatar you have used with OSC before, refresh VRChat's OSC config: in VibeCheck go to **Settings > Troubleshooting > Reset VRChat OSC configs**, then reload your avatar.

## Supported Penetration Systems

Choose a penetration system per feature with the **System** dropdown under **Input > Processor** on the toy's page, and its processing **Mode** next to it.

Switching avatars starts every processor over, so nothing from your old avatar (depths, sockets, plug lengths) carries over to the new one.

### TPS

VibeCheck reads [TPS](https://www.poiyomi.com/TPS/wizard) parameters under `TPS_Internal/`:

| Part | Depth parameter |
|---|---|
| Orifice | `Depth_In` |
| Penetrator | `RootRoot` |

- **Depth** goes from 0 at the entrance to full power all the way in.
- **Several orifices or penetrators:** the motor follows whichever is deepest. Pulling out of one leaves the other in charge.
- **Before any contact** nothing is sent, so Idle Speed doesn't start on its own.

#### TPS Input Filter

- Filter tags have no effect with TPS: every TPS orifice and penetrator is used.

### SPS

VibeCheck supports [SPS](https://vrcfury.com/sps/) in both its older form and **SPS 3** (newer VRCFury), including avatars that mix the two. It reads SPS parameters under `OGB/` and `VFH/Zone/`. VibeCheck's SPS support is its own implementation, written from how the SPS parameters behave.

What drives the motor:

| Reading | Comes from |
|---|---|
| **Depth** | Sockets and plugs, from your own body and from other people |
| **Touch** | Touch zones, and touch on sockets and plugs |
| **Frot** | Rubbing without going in (frot contacts on plugs and sockets) |

- **Strongest wins:** the motor follows the strongest reading from any zone your Input Filter lets through.
- **Linear toys** (strokers) follow depth only, since touch has no position to move to.
- **Touch speed:** on newer avatars, touch follows how fast the hand is moving (1 m/s is full power) instead of how close it is. A hand resting still gives 0. Use the `Raw` or `Smooth` [mode](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#modes) for this: the value is already a speed, so `Rate` would react to changes in speed instead, which feels odd.
- **SPS 3 depth** is worked out from the plug's real length, so it goes from 0 at the tip to full power at the base. VibeCheck reads the plug length and socket size from VRChat automatically (see below).
- **Haptics off:** if your avatar turns its SPS haptics off (`OGB/HapticsDisabled`), the motor drops to 0 (Idle Speed still applies).
- **Before any contact** nothing is sent, so Idle Speed doesn't start on its own.

#### SPS 3 and OSCQuery

VRChat only sends a parameter over OSC when it changes. A few SPS 3 values never change once the avatar loads (a plug's length, a socket's size), so VRChat never sends them. VibeCheck reads them from VRChat's **OSCQuery** instead, when it turns on and after each avatar change. You don't need to set anything up.

If an SPS 3 plug never reacts, VibeCheck probably can't reach VRChat's OSCQuery. See the [FAQ](https://github.com/SutekhVRC/VibeCheck/wiki/FAQ#avatar-issues).

#### SPS Input Filter

- **No filter tags:** every SPS zone is used.
- **One or more tags:** only zones whose **name** contains one of the tags are used.
- **A zone's name** is the socket's, plug's or touch zone's name: usually its menu label, if you left the labels the way the SPS script made them. For example, the tag `Mouth` matches a socket named `Mouth` or `Mouth Lower`.

Tags match the zone's name only, not the rest of the parameter. Older VibeCheck versions matched anywhere in the parameter name, so a tag that only matched part of a parameter may need changing to the zone's name.

### ?PS

We want to add more penetration systems! If you are making one or know of one you want added, let us know in the [Discord](https://discord.gg/C8ACSGSyfq), or file an issue on the GitHub page!
