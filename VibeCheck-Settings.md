# VibeCheck Settings

Press **Settings** at the bottom of the sidebar. Almost everything here saves the moment you change it; the tick in the status bar shows each save.

The page is in sections: **Toys**, **VRChat**, **General**, **Appearance**, **Troubleshooting** and **About**. Jump to one from the list on the left, or type in **Find a setting** at the top to show only matching settings (for example `port` or `scan`). Each setting has a short name; hover it for what it does.

![Settings page](images/settings.png)

## Toys

### Intensity

Turns every toy up or down at once, from 0 to 100%. Unlike lowering **Range**, it keeps the full range of feel, just gentler: at 60%, full power becomes 60% and half power becomes 30%.

- It changes straight away, even while toys are running.
- It also applies to the **Test** button.
- It works the same for toys that use **Flip input**: lower always means weaker.
- It's remembered when you restart VibeCheck.

To stop everything instead, use the [Panic Stop](https://github.com/SutekhVRC/VibeCheck/wiki/Panic-Stop).

### Scan time

How long **Look for toys** keeps searching before it stops by itself: 10 s, 30 s (the default), 1 min, 2 min, 5 min, or **Until stopped**.

- Toys show up as soon as they connect, so a longer scan never makes you wait. Press the button again to stop early.
- It also applies to **Rescan** and to turning VibeCheck on from your avatar.

### Rescan

When a toy drops out, VibeCheck searches for the [Scan time](#scan-time) to try to get it back.

### Auto-on

Pressing **Look for toys** also turns VibeCheck on. With it off, you need to turn VibeCheck on before you can search. Off by default.

### Toy connection

How VibeCheck reaches your toys:

- **Bluetooth**, the default: this computer's own Bluetooth (and the Lovense USB dongle).
- **Intiface**: through the Intiface Central app on your phone or a computer, for computers without Bluetooth. Enter the address Intiface shows in **Intiface address** and press **Enter**. See [Intiface Central](https://github.com/SutekhVRC/VibeCheck/wiki/Intiface-Central).

The light next to it shows how it's doing (hover it): Bluetooth ready or connected to Intiface, connecting, or why it isn't connected. Switching disconnects the toys on the old connection.

Intiface addresses that connected are remembered. Open the list next to the address to pick one again, give it a name (such as *Phone*), or forget it.

## VRChat

How VibeCheck and VRChat find each other. **Connect** has two choices, and its light shows whether VRChat's data is arriving.

### Automatic, the default

VibeCheck picks its own port and VRChat finds it on its own over OSCQuery, so VibeCheck doesn't clash with other OSC apps and you don't need a router app like VOR.

- **Listening** shows VibeCheck's port, with a button to copy it. It's picked once and kept, so it's the same every time you start VibeCheck.
- **VRChat** shows whether VRChat was found. Once it is, battery levels are sent to the port VRChat says it listens on.
- **Port 9001** is VRChat's default port. VRChat keeps sending there too, so VibeCheck holds it (and ignores what arrives) unless another app is using it. On Linux, VRChat stops sending OSC altogether if nothing listens on 9001.
  - **Let go** hands port 9001 to another app until VibeCheck restarts. Start that app soon: while nothing uses the port, VRChat's sends there fail, and on Linux VRChat can stop sending OSC until it restarts. **Hold again** takes it back.
- VRChat sends to your computer's network address rather than `127.0.0.1`, so in this mode VibeCheck's OSC port is reachable from your local network. Use **Manual** if you'd rather keep it on `127.0.0.1` only.
- If VRChat doesn't seem to send anything, turn OSC off and on again in VRChat's Action Menu (VRChat sometimes gets stuck when OSC is toggled), or check [Diagnostics](https://github.com/SutekhVRC/VibeCheck/wiki/Diagnostics).

### Manual

Set the addresses yourself. If you haven't changed VRChat's OSC ports, leave these alone.

| Setting | What it is | Default |
|---|---|---|
| **Listening** | Where VibeCheck listens for data from VRChat | `127.0.0.1:9001` |
| **Sending** | Where VibeCheck sends data to VRChat | `127.0.0.1:9000` |

Editing either one brings up **Apply** and **Revert** buttons. Applying reconnects VibeCheck straight away (toys stop briefly); there's no need to turn it off and on.

Switching between Automatic and Manual also reconnects on its own.

## General

Little quality-of-life switches.

| Setting | When it's on |
|---|---|
| **Minimize on exit** | Closing the window sends VibeCheck to the system tray instead of quitting it |
| **Notifications** | You get a desktop notification when a toy connects or disconnects |
| **Toy settings open** | A toy's page opens with its [Toy settings](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#toy-settings) (OSC data, anatomy, update rate) already showing |
| **Advanced** | Each motor's [More](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#more) settings (idle speed, flip input, smoothing) are already open |

Every setting on this page, including your theme and whether the sidebar is collapsed, is saved in VibeCheck's config file (`Config.json`). They're kept when you update, and come along if you copy your config to another computer.

## Appearance

Pick how VibeCheck looks. See [Themes](https://github.com/SutekhVRC/VibeCheck/wiki/Themes) for what's on offer, and how to make your own.

## Troubleshooting

### Reset VRChat OSC configs

VRChat saves a list of each avatar's parameters the first time you use that avatar with OSC, and it doesn't always notice when the avatar changes. This button deletes those saved lists so VRChat builds fresh ones.

Use it when your avatar's parameters stop reaching VibeCheck, or after you add new parameters to an avatar you've used before. Press **Reset**, then **Click again** within a few seconds to confirm. Reload your avatar in VRChat afterwards.

### Reset VibeCheck settings

Puts every setting on this page back to its default: intensity, scan time, the switches, toy connection (back to Bluetooth), the VRChat connection, theme and the sidebar. Press **Reset**, then **Click again** within a few seconds to confirm. VibeCheck turns off, so turn it back on afterwards.

- Your toys' settings are kept. To forget a toy, see [Removing a toy](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#removing-a-toy).
- The connection goes back to **Automatic**, but VibeCheck keeps the same port, so VRChat can still find it. If you used **Manual** with your own addresses (for example for VOR), set them again.

### Log files

VibeCheck keeps a log of what it's doing, for bug reports. Press **Open folder** next to **Logs** to find it.

- `VibeCheck.log` is the current session, and `VibeCheck.old.log` the one before. After a crash, restart VibeCheck and send `VibeCheck.old.log`.
- The folder is `~/.local/share/com.vibecheck/logs` on Linux and `%LOCALAPPDATA%\com.vibecheck\logs` on Windows. It never grows past about 10 MB.
- Before anything is written, VibeCheck leaves out personal details: your home folder and account name, your computer's name, IP and Bluetooth addresses, and VRChat user, avatar and world IDs. Toy names and avatar parameter names stay in, as they're needed to find problems. Have a look before posting it if you like; it's plain text.

## About

Shows which version of VibeCheck you have. When there's an update, the light next to it turns green and an **Update** button shows up here (the Settings icon in the sidebar gets a green light too). Press it and VibeCheck downloads the update, installs it and restarts.
