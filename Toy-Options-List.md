# Toy Options List

This is where you decide how your toy reacts to your avatar: what it listens to, how hard it goes, and how it behaves when nothing is happening. Everything saves as soon as you change it, so feel free to poke at things while the toy is running.

## The toy page

Click a toy in the sidebar to open its page.

- **The header** shows the toy's name and its battery. On the right:
  - **Test** (the ▶) runs the motor you picked (see [The motor switch and Test](#the-motor-switch-and-test)).
  - **Toy settings** (the toy icon) shows the [settings for the whole toy](#toy-settings).
  - **More** (the three dots) has **Copy its OSC battery address** and **Delete toy** ([Removing a toy](#removing-a-toy)).
- **The motor tabs** sit under the header, one per motor (*Vibrator 1*, *Rotator 1* and so on), each with its motor's icon. A light on the icon shows whether that motor is on, and the number beside its name is how many parameters drive it. Hover a tab to see, while VibeCheck runs, how hard the motor is going. The motor's **On/Off** switch is at the right end of the tabs.
- **Under the tabs** are the settings for the motor you picked, in two sections: **Input** and **Output**.

![Toy page](images/toy_page.png)

Every slider shows its number next to it. Click the number to type an exact value.

### Removing a toy

To forget a toy you no longer use, open it while it's offline, click **More** (the three dots) in the header, then **Delete toy**. It changes to **Click again to delete**; click it to remove the toy and its saved settings. Closing the menu cancels it.

- Only offline toys can be removed, so turn the toy off or disconnect it first.
- Toys of the same model share their settings, so removing one forgets the settings for all of them.
- If the toy connects again later, it comes back with default settings.

## Quick start: get a motor reacting

1. Pick a motor tab.
2. Under **Input > Parameters**, click the **+ Add a parameter** box and pick an avatar parameter from the list, for example a contact receiver called `boop`. (The list needs VRChat running; you can always type the name instead.)
3. Leave the mode on `Raw` for now.
4. Go into VRChat and touch the contact. The toy should respond.

That's all you need to get going. The rest of this page is about tuning the feel.

## Toy settings

These apply to the whole toy rather than one motor. Press **Toy settings** (the toy icon) in the header to show them above the motor's settings. If you'd rather they were always open, switch on **Toy settings open** in [Settings > General](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#general).

### OSC data

Sends the toy's battery level to your avatar, so you can show it in a menu or on a little HUD. To copy the parameter name, use **More > Copy its OSC battery address** in the header.

It looks like this:

```
vibecheck/osc_data/{toy_name}/{toy_duplicate_id}/battery
```

- `toy_name` is the toy's name in lowercase, with spaces turned into underscores.
- `toy_duplicate_id` tells two of the same toy apart. It starts at `0`, so if you only have one of that toy it's always `0`.

The value is a float from `0.0` (empty) to `1.0` (full). Battery is the only thing sent right now. More detail is on the [OSC API page](https://github.com/SutekhVRC/VibeCheck/wiki/Advanced-Features#vibecheck-osc-api).

### Anatomy

A label saying where the toy goes. On its own it does nothing. It becomes useful with the [OSC API](https://github.com/SutekhVRC/VibeCheck/wiki/Advanced-Features#vibecheck-osc-api), which can switch every toy with a given label on or off at once. For example, an avatar with several toggleable SPS sockets could turn on everything tagged `Vagina` and turn off everything tagged `Anus` from a single menu toggle.

### Update rate

How many times per second VibeCheck talks to the toy over Bluetooth, from 1 to 20 Hz. Higher feels snappier, but uses more battery, and some toys can't keep up.

If your toy stutters, freezes or acts up (linear/stroker toys are the usual suspects), turn this down. Most toys are happy somewhere around 10 to 20.

## Motor settings

Each motor has its own settings, in two sections: **Input** (what drives the motor) and **Output** (how strong it can get, with **More** for fine tuning).

### The motor switch and Test

- **On/Off**, at the right end of the motor tabs, turns this motor on or off. A motor that's off ignores everything. Turning it off while it's running stops it straight away (a stroker returns to the bottom).
- **Test**, in the header, runs the motor at a power you choose, so you can feel it without going into VRChat. Switch the test on, drag **Test power**, and it stops when you close the panel. Test is greyed out if the toy isn't connected or if **Idle speed** is above 0. Hover over it to see which. Test follows **Intensity** from [Settings > Toys](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#intensity), and does nothing while a [Panic Stop](https://github.com/SutekhVRC/VibeCheck/wiki/Panic-Stop) is on.

### Input

#### Parameters

The avatar parameters that drive this motor. Floats and booleans both work.

**Picking a parameter.** While VRChat is running with OSC on, VibeCheck reads your current avatar's parameters, and clicking into a parameter's box lists them:

- With nothing typed, it shows your avatar's own parameters (contacts, toggles and so on). Type to search everything, including SPS, TPS, VRCFury-generated and VRChat built-in parameters. Capitals don't matter when searching.
- Pick one with a click, or with the arrow keys and Enter.
- Whole-number (int) parameters are listed but greyed out: VibeCheck can only use floats and booleans.
- Parameters this motor already uses are marked "in use".

You can always type a name yourself (after the `/avatar/parameters/` prefix shown in the box), for example to set a toy up for another avatar. The **Input** heading shows whether VibeCheck can see your avatar ("Your avatar: 142 parameters", or "Avatar parameters unavailable: VRChat not found"), with a button to read it again. It notices avatar changes by itself.

**Warnings.** Once you leave the box, VibeCheck checks the parameter against your current avatar:

- **"Your current avatar has no parameter named …"**: the toy won't react to it on this avatar. If you probably meant one that exists (different capitals, or a letter or two off), it offers **Use …** to fix it in one click. Parameter names are case-sensitive in VRChat.
- **Int parameters** get a note that VibeCheck can't use them.
- **Generated by VRCFury**: parameters VRCFury makes (names like `VF12_Something`) can change when the avatar is rebuilt. If a toy stops reacting after you update your avatar, pick the parameter again.

Warnings are just warnings: if you set the toy up for a different avatar, ignore them.

Add as many as you like in the **+ Add a parameter** box, and remove one with its X. When several parameters are active, the motor follows whichever one sent a value most recently. A handful is no problem at all; a very large number can cause lag, depending on your hardware.

Each parameter has its own [mode](#modes), picked from the dropdown next to it.

#### Processor

Ready-made support for penetration systems, so you don't have to wire up the parameters yourself. Pick one under **Processor**, then pick a [mode](#modes) for it.

| Processor | Use it when |
|---|---|
| **None** | You only want your own parameters to drive the motor |
| **SPS** | Your avatar uses [SPS](https://vrcfury.com/sps/), older or SPS 3. See [Avatar Setup](https://github.com/SutekhVRC/VibeCheck/wiki/Avatar-Setup#sps) |
| **TPS** | Your avatar uses [TPS](https://www.poiyomi.com/TPS/wizard). Follows the deepest orifice or penetrator |

You can use a processor and your own parameters together on the same motor.

If the processor you pick isn't on your current avatar (for example **SPS** on an avatar without SPS), the Processor shows a warning, since the motor won't react to it.

#### Input filter

Narrows a processor down to specific sockets or penetrators. This is how you get "this toy reacts to my mouth, that toy reacts to everything else".

- Type a tag and press Enter to add it. Click a tag's X to remove it.
- An SPS socket, plug or touch zone is used if its **name** *contains* any of your tags.
- With no tags, everything from the processor is used.
- Tags are case-sensitive, so `mouth` won't match a socket called `Mouth`.
- A tag that matches no zone on your current avatar turns amber, with a note underneath. The usual causes are a typo, different capitals, or a toy set up for another avatar.

If you left your SPS expression menu labels the way the SPS script made them, a zone's name is its menu label, so you can type the label as it appears in the menu. Otherwise, find the names by typing `OGB/` into any parameter box: the list shows your avatar's SPS parameters, and a zone's name is the part after `OGB/Socket/`, `OGB/Plug/` and so on (for example `OGB/Socket/Mouth/...` is the zone `Mouth`). You can also find them in your avatar's controller parameters in Unity play mode. Filters only work with SPS; TPS ignores them.

#### Modes

A mode decides how an incoming value becomes motor power. The processor and every parameter each pick their own.

| Mode | Feels like | Good for |
|---|---|---|
| `Raw` | The motor follows the value exactly | Most contacts and sliders |
| `Smooth` | Like Raw, but eases into changes instead of jumping | Values that jump around a lot |
| `Rate` | Follows how *fast* the value moves: slow strokes are gentle, quick strokes are strong. Winds down smoothly when the movement stops | Stroking, rubbing, anything where speed matters more than depth |
| `Constant` | A set power while on, off otherwise | Booleans: toggles, "is touching" contacts, buttons |

A few details worth knowing:

- **Constant** treats a boolean `true` as on. For floats, `0.5` and above counts as on.
- **Smooth** with a level of 2 is a good place to start. Go higher for slow, dreamy changes.
- **Rate** keeps going through full pull-outs, so a stroke that goes all the way out doesn't cut the motor each time. Small wobbles in the value are ignored.
- **SPS 3 touch** already measures speed, so use `Raw` or `Smooth` for it rather than `Rate`.
- Each motor has one strength value per mode. If two parameters on the same motor both use Smooth, they share the same Smooth level.
- These strength values live under **More** and only appear once something on the motor uses that mode.

### Output

#### Range

The weakest and strongest the motor will go, from 0 to 100. Anything above the top is capped, and anything weaker than the bottom (but not zero) gets bumped up to it. Lower the top if the toy is too intense, or raise the bottom so light touches still register. Drag either end, or click the numbers to type.

**Intensity** in [Settings > Toys](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#intensity) applies on top of this, to every toy.

If you see an arrows icon next to the name, **Flip input** is on.

#### Linear speed

Only for linear (stroker) motors: how quickly to ask the toy to move, in milliseconds (10 to 1000). It's a request; the toy has the final say on how fast it actually moves.

### More

Click **More** at the bottom of **Output** to open these. To keep it open, switch on **Advanced** in [Settings > General](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#general).

| Setting | What it does | Range | Shows up when |
|---|---|---|---|
| **Idle speed** | Power to use when no input is coming in | 0 to 100 | Always |
| **Flip input** | Turns float values upside down after processing | On / off | Always |
| **Smooth level** | How long to smooth changes over. Higher is smoother but slower to react | 1 to 20 | Something uses Smooth |
| **Rate sensitivity** | How strongly stroke speed turns into power. Higher reaches full power with slower strokes | 0.25 to 4 | Something uses Rate |
| **Rate wind-down** | How quickly the motor winds down once you stop moving. Higher stops sooner | 0.1 to 2 | Something uses Rate |
| **Constant level** | Power used in Constant mode. `0.65` means 65% | 0.01 to 1 | Something uses Constant |

**Idle speed** starts as soon as VibeCheck knows the parameter is at 0: when VibeCheck turns on (it reads your avatar's current values from VRChat), after an avatar change, or when VRChat sends a 0. With VibeCheck off, the toy stays off. While Idle Speed is above 0, the **Test** button is unavailable.

**Flip input** is for toys that work backwards, where 0 is full power and 100 is off. If your toy does the opposite of what you expect, try this.

**Smooth level** is a length of time. Low levels take the edge off, high levels make long, slow changes:

| Smooth level | Smooths over about |
|---|---|
| 1 | 0.25 seconds |
| 2 | 0.4 seconds |
| 5 | 0.75 seconds |
| 10 | 1.25 seconds |
| 20 | 2 seconds |

**Rate sensitivity** sets how fast you need to stroke for full power. At 1, about one full in-and-out stroke per second is full power, and slower strokes are gentler. Raise it if you'd rather not stroke that fast, lower it if everything feels maxed out.

**Rate wind-down** sets how long the motor lingers after you stop. At the default of 0.4 it fades to about a third in under half a second and stops within a couple of seconds. Lower it for a longer tail, raise it for a quicker stop. The motor always winds down on its own once the movement stops, even if your avatar stops sending new values.

## Recipes

**A boop that buzzes.** Add your contact's boolean parameter, set it to `Constant`, then pick a power with **Constant level**.

**A toy that follows your SPS socket.** Set **Processor** to **SPS**, its mode to `Raw` or `Smooth`, and add the socket's menu label as an **Input filter** tag.

**Two toys, two holes.** Give each toy the **SPS** processor, and give each one a different **Input filter** tag for its socket.

**A gentle background hum.** Set **Idle speed** to something low like 5 to 10. It starts once VibeCheck is on and keeps going between interactions.

**The toy is too much.** Lower the top of **Range**. The motor still follows the input, it just caps out lower. To turn *every* toy down while keeping the full range of feel, use **Intensity** in [Settings](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#toys).

**I need it to stop, now.** Press the **Stop** button (the square) in the sidebar, or **Ctrl + Alt + P**. See [Panic Stop](https://github.com/SutekhVRC/VibeCheck/wiki/Panic-Stop).

**Speed, not depth.** Set the mode to `Rate`, then tune **Rate sensitivity** until your usual stroke speed feels right.

**A stroker that glitches.** Lower **Update rate** in Toy settings.
