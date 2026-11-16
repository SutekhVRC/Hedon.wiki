# Diagnostics

Not sure if VRChat is sending anything, or why a toy isn't reacting? The **Diagnostics** page shows everything VibeCheck receives from VRChat, live, and what each toy's settings make of it.

Open it with the pulse icon next to **Settings** at the bottom of the sidebar. In the collapsed sidebar it's the square above the Settings gear. VibeCheck needs to be **on** to show anything.

<!-- Screenshot needed: the Diagnostics page, Values tab, with avatar parameters and a toy. -->

## Why use it instead of an OSC tool

While VibeCheck is on, it listens on its OSC port (shown in **Settings > Connection**), so it already sees everything VRChat sends. You don't need to close VibeCheck and open another OSC tool to check.

Switching between tools while VRChat is running can leave the port with nobody listening for a moment. VRChat counts every failed send, and after a few it logs "OSC sending failed too often" and **stops sending OSC until you restart VRChat**. This is especially likely on Linux through Proton. Using Diagnostics avoids that completely.

## Values

**Avatar parameters** lists every parameter VRChat has sent since your avatar loaded:

| Column | What it shows |
|---|---|
| **Parameter** | The name, without `/avatar/parameters/`. Hover it for the full address, or click it to copy the name, ready to paste into a toy's parameter |
| **Value** | A bar and number from 0 to 1, or true/false |
| **Rate** | How many times a second it's arriving |
| **Changed** | How long ago it last changed |

Things to know:
- VRChat only sends a parameter when it **changes**. A parameter that's still at its default won't show up until it moves.
- The list starts over when you change avatar, so it only ever shows your current avatar.
- When VibeCheck turns on, and after each avatar change, it reads your avatar's current values from VRChat's OSCQuery, so toys match your avatar straight away (and SPS settings VRChat never sends, such as an SPS 3 plug's length, are known). Values read that way have a small **OSCQuery** tag, which goes away once VRChat sends the parameter itself.

Below that there's a section for **each connected toy**. For each motor, you can follow every input step by step:
- the input processor (SPS or TPS) or each parameter;
- what each step makes of it (its mode, such as Smooth or Rate, then its levels);
- what it last **sent** to the motor.

The sent value is before **Master intensity** is applied.

If the parameter is changing but the toy isn't, this shows where it stops: for example a parameter name that doesn't match, an SPS input filter that filters everything out, or a range that keeps the level at 0.

## OSC log

Every OSC message VibeCheck receives, newest first, including:
- parameters **no toy uses**, so you can find the name you need;
- values the toys can't use, such as Int or text values;
- avatar changes, highlighted;
- values VibeCheck read from VRChat's **OSCQuery**: SPS settings one by one, marked "from OSCQuery" in a different colour, and one line for how many other values were read. It also says if VibeCheck couldn't reach VRChat's OSCQuery. If you use SPS 3 and a plug or socket doesn't react, check here that its `LengthMult2` or `DepthRadius` was found;
- **events**, in italics: VRChat or a toy **connected** or **disconnected**, and a toy **started** or **stopped** moving. A toy counts as stopped once all its motors have been off for a second. Toys are shown by VibeCheck's internal name, such as `toy:lovense_lush:0`. If a toy stops when you didn't expect it to, look here for `vrchat disconnected` or the toy disconnecting.

## Tools

- **Filter:** type part of a name, such as `OGB/` for SPS or `Boop`, to show only matching values or messages.
- **Pause:** freezes the page so you can read it. VibeCheck keeps working while it's paused, and resuming shows the latest values.
- **Clear:** empties the page. Values come back as soon as they next change.
- **Copy:** copies what's shown as text, ready to paste into a bug report or the [Discord](https://discord.gg/C8ACSGSyfq).

Diagnostics only runs while the page is open, so it doesn't slow VibeCheck down the rest of the time.
