# VibeCheck Settings

Press **Settings** at the bottom of the sidebar. Almost everything here saves the moment you change it.

![Settings page](images/settings.png)

## Connection

How VibeCheck and VRChat find each other. **Connect to VRChat** has two choices; switching turns VibeCheck off, so turn it back on afterwards.

### Automatic (OSCQuery), the default

VibeCheck picks its own port and VRChat finds it on its own over OSCQuery, so VibeCheck doesn't clash with other OSC apps and you don't need a router app like VOR.

- **VibeCheck listens on** shows the port. It's picked once and kept, so it's the same every time you start VibeCheck.
- **Port 9001** is VRChat's default port. VRChat keeps sending there too, so VibeCheck holds it (and ignores what arrives) unless another app is using it. On Linux, VRChat stops sending OSC altogether if nothing listens on 9001.
- **VRChat** shows whether VRChat was found. Once it is, battery levels are sent to the port VRChat says it listens on.
- VRChat sends to your computer's network address rather than `127.0.0.1`, so in this mode VibeCheck's OSC port is reachable from your local network. Use **Manual** if you'd rather keep it on `127.0.0.1` only.
- If VRChat doesn't seem to send anything, turn OSC off and on again in VRChat's Action Menu (VRChat sometimes gets stuck when OSC is toggled), or check [Diagnostics](https://github.com/SutekhVRC/VibeCheck/wiki/Diagnostics).

If you updated from a version before 0.6.8 and had changed the addresses below (for example for VOR), VibeCheck stays on **Manual** for you.

### Manual

Set the addresses yourself. If you haven't changed VRChat's OSC ports, leave these alone.

| Setting | What it is | Default |
|---|---|---|
| **OSC Bind** | Where VibeCheck listens for data from VRChat | `127.0.0.1:9001` |
| **OSC Remote** | Where VibeCheck sends data to VRChat | `127.0.0.1:9000` |

Editing either one brings up **Apply** and **Revert** buttons. Applying turns VibeCheck off, so turn it back on afterwards.

## Toys

### Toy connection

How VibeCheck reaches your toys:

- **This computer (Bluetooth)**, the default: VibeCheck's own Bluetooth connection (and the Lovense USB dongle).
- **Intiface Central**: through the Intiface Central app on your phone or a computer, for computers without Bluetooth. Enter the address Intiface shows and press **Enter**. See [Intiface Central](https://github.com/SutekhVRC/VibeCheck/wiki/Intiface-Central).

The line underneath shows how it's doing: **Bluetooth ready** or **Connected to Intiface**, **Connecting…**, or why it isn't connected. Switching disconnects the toys on the old connection.

### Master intensity

Turns every toy up or down at once, from 0 to 100%. Unlike lowering **Range**, it keeps the full range of feel, just gentler: at 60%, full power becomes 60% and half power becomes 30%.

- It changes straight away, even while toys are running.
- It also applies to the **Test** button.
- It works the same for toys that use **Flip Input**: lower always means weaker.
- It's remembered when you restart VibeCheck.

To stop everything instead, use the [Panic Stop](https://github.com/SutekhVRC/VibeCheck/wiki/Panic-Stop).

### Scan length

How long **Look for toys** keeps searching before it stops by itself: 10 seconds, 30 seconds (the default), 1 minute, 2 minutes, 5 minutes, or **Until I stop it**.

- Toys show up as soon as they connect, so a longer scan never makes you wait. Press the button again to stop early.
- It also applies to **Scan On Disconnect** and to turning VibeCheck on from your avatar.
- It's saved in VibeCheck's config, so it's remembered when you restart.

## General

Little quality-of-life switches.

| Setting | When it's on |
|---|---|
| **Scan On Disconnect** | If a toy drops out, VibeCheck scans to try to get it back, for the [Scan length](#scan-length) |
| **Minimize On Exit** | Closing the window sends VibeCheck to the system tray instead of quitting it |
| **Desktop Notifications** | You get a notification when a toy connects or disconnects |
| **Open toy settings by default** | A toy's page opens with its [Toy settings](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#toy-settings) (OSC Data, Anatomy, Update Rate) already showing |
| **Expand advanced feature options** | The **Advanced** section of the [feature settings](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#advanced) (Idle Speed, Flip Input, mode levels) is already open |
| **Turn on when scanning** | Pressing the scan button also turns VibeCheck on. With it off, you need to turn VibeCheck on before you can scan. Off by default |

Every setting on this page, including your theme, *Turn on when scanning* and whether the sidebar is collapsed, is saved in VibeCheck's config file (`Config.json`). They're kept when you update, and come along if you copy your config to another computer.

## Theme

Pick how VibeCheck looks. See [Themes](https://github.com/SutekhVRC/VibeCheck/wiki/Themes) for what's on offer, and how to make your own.

## Troubleshooting

### Reset VRChat OSC configs

VRChat saves a list of each avatar's parameters the first time you use that avatar with OSC, and it doesn't always notice when the avatar changes. This button deletes those saved lists so VRChat builds fresh ones.

Use it when your avatar's parameters stop reaching VibeCheck, or after you add new parameters to an avatar you've used before. Press **Reset**, then press it again within a few seconds to confirm. Reload your avatar in VRChat afterwards.

### Reset VibeCheck settings

Puts every setting on this page back to its default: connection, toy connection (back to this computer's Bluetooth), master intensity, scan length, the General switches, theme and the sidebar. Press **Reset**, then press it again within a few seconds to confirm. VibeCheck turns off, so turn it back on afterwards.

- Your toys' settings are kept. To forget a toy, see [Removing a toy](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#removing-a-toy).
- The connection goes back to **Automatic (OSCQuery)**, but VibeCheck keeps the same port, so VRChat can still find it. If you used **Manual** with your own addresses (for example for VOR), set them again.

### Log files

VibeCheck keeps a log of what it's doing, for bug reports. Press **Open log folder** to find it.

- `VibeCheck.log` is the current session, and `VibeCheck.old.log` the one before. After a crash, restart VibeCheck and send `VibeCheck.old.log`.
- The folder is `~/.local/share/com.vibecheck/logs` on Linux and `%LOCALAPPDATA%\com.vibecheck\logs` on Windows. It never grows past about 10 MB.
- Before anything is written, VibeCheck leaves out personal details: your home folder and account name, your computer's name, IP and Bluetooth addresses, and VRChat user, avatar and world IDs. Toy names and avatar parameter names stay in, as they're needed to find problems. Have a look before posting it if you like; it's plain text.

## About

Shows which version of VibeCheck you have. When there's an update, an **Update** button shows up here. Press it and VibeCheck downloads the update, installs it and restarts.
