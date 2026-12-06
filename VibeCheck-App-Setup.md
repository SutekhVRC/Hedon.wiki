# VibeCheck App Setup

## A quick tour

The window has three parts: the **sidebar** on the left, the **main panel** on the right, and the **status bar** along the bottom.

VibeCheck says most things with icons and coloured lights rather than words: green is fine, amber is partly there, red is a problem, grey is off. **Hover any icon** for what it means.

### Sidebar

From top to bottom:

- **Logo**, with the button that **collapses the sidebar** next to it.
- **Power and Stop**, side by side:
  - **Power** (the ring) turns VibeCheck on or off. Its ring glows green while it's on, and part of it turns amber while VibeCheck reconnects.
  - **Stop** (the square in a red ring) is the [Panic Stop](https://github.com/SutekhVRC/VibeCheck/wiki/Panic-Stop): it stops every toy at once (also **Ctrl + Alt + P**). It then shows a ▶ until you click it again to resume.
- **Toys**: every toy VibeCheck knows, connected ones first. A green light means connected; on the right is its battery, coloured from red to green (hover it for the exact level). Toys that aren't connected are greyed out, with a sleeping icon instead of a battery, and you can still change their settings.
- **Look for toys**, under the toys: searches for toys. While it searches it shows the seconds left; click it again to stop.
- **Diagnostics**: live values from VRChat. See [Diagnostics](https://github.com/SutekhVRC/VibeCheck/wiki/Diagnostics).
- **Settings**: opens the [Settings page](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings). A small green light on its icon means an update is ready.

Collapsed, the sidebar is a narrow bar of icons; hover one to see what it is, and click the icon at the top to expand it again. VibeCheck remembers which you prefer.

![Sidebar](images/sidebar.png)

### Status bar

Along the bottom of the window, how things are going, as icons. Hover one for a short answer, click it for the details and a link to its settings.

| Icon | What its light says |
|---|---|
| **Saved** (a tick) | Your changes are saved; the tick draws itself each time something saves. Red if a change couldn't be saved |
| **VRChat** | Whether VRChat's data is arriving: green arriving, amber waiting for VRChat, red VRChat is running but nothing arrives, grey VibeCheck is off. Its panel shows the connection, the port and how many parameters your avatar has |
| **Toys** | Green while a toy is connected, with how many are connected beside it. Its panel lists your toys with their batteries |

On the right are links to the VRChat group, the Discord and GitHub, and **About**, which shows your version (and when an update is ready).

![Status bar](images/status-bar.png)

### Main panel

- With **no toys online**, it shows a getting-started checklist (below).
- Click a **toy** in the sidebar to open its settings. See the [Toy Options List](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List).
- Click **Settings** or **Diagnostics** at the bottom of the sidebar to open those pages.

## First-time setup

When no toys are online, the main panel shows three steps and ticks them off as you go:

![Home screen checklist](images/home-screen-checklist.png)

1. **Turn on VibeCheck.** Use the button in the checklist, or Power in the sidebar.
2. **Connect a toy.** [Set up your Bluetooth connection](https://github.com/SutekhVRC/VibeCheck/wiki/Connecting-Toys), switch your toy on, and press **Look for toys** (in the checklist, or under the toys in the sidebar).
   - VibeCheck needs to be on before it can search. To have the button turn it on for you, switch on **Auto-on** in **Settings > Toys**.
   - No Bluetooth on your computer? Use [Intiface Central](https://github.com/SutekhVRC/VibeCheck/wiki/Intiface-Central) on your phone.
3. **Set up your avatar.** Add contacts, or use SPS or TPS, so VRChat can drive your toys. **Guides** opens [Avatar Setup](https://github.com/SutekhVRC/VibeCheck/wiki/Avatar-Setup).

Then:

4. **Configure your toy.** Click it in the sidebar, pick a motor tab (for example *Vibrator 1*), and add the avatar parameters it should listen to under **Input > Parameters** (float and boolean parameters work). Use **Test** at the top right to feel the motor. All of this is explained in the [Toy Options List](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List).
5. **Enable OSC in VRChat** from the Action Menu (**Options > OSC**). If you have used OSC with your avatar before, or added new parameters, VRChat needs to refresh its saved OSC config for that avatar: go to **Settings > Troubleshooting**, press **Reset** next to *Reset VRChat OSC configs* (press again to confirm), then reload your avatar.
6. You should be all set now. Enjoyyyyyy ;}

There's nothing to set up for the connection: VibeCheck connects to VRChat on its own over OSCQuery, on a port of its own, so it works alongside other OSC apps. If you'd rather set the ports yourself, see [Settings > VRChat](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#vrchat).

Settings save automatically as you change them. There is no Save button: the tick in the status bar shows each save.

## Tips

- **Typing exact values:** every slider has its value shown next to it. Click the number to type an exact value, then press Enter. This is much easier than dragging a slider with a VR pointer.
- **Help on any setting:** settings have short names; hover one for what it does. Settings with a full guide have a small book icon next to their name that opens the matching wiki section.
- **Finding a setting:** type in **Find a setting** at the top of the Settings page.
- **If VRChat's data isn't arriving**, a yellow banner says so, with what to try. See the [FAQ](https://github.com/SutekhVRC/VibeCheck/wiki/FAQ).
- **Changing the look:** pick a theme in **Settings > Appearance**. See [Themes](https://github.com/SutekhVRC/VibeCheck/wiki/Themes).
