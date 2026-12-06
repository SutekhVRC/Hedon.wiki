# General VibeCheck Issues

# Problems with the app

- **How do I report a bug?**
  - Open an issue on [GitHub](https://github.com/SutekhVRC/VibeCheck/issues) or ask in the [Discord](https://discord.gg/C8ACSGSyfq), and attach your log file: **Settings > Troubleshooting > Logs > Open folder**, then `VibeCheck.log` (or `VibeCheck.old.log` if VibeCheck crashed and you've restarted it). Personal details are left out of it; see [Log files](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#log-files).

- **App instantly closes/crashes when starting (Windows).**
  - You either have no WebView2 runtime installed OR your WebView2 runtime install is broken. [Install WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section), or if it shows up as installed in your program list in Control Panel, try clicking Repair on it.

- **App fails to bind or seems to not receive any OSC data.**
  - Hover the **VRChat** icon in the status bar: its light is green when VRChat's data arrives, and red when VRChat is running but nothing arrives (a yellow banner says so too).
  - Open [Diagnostics](https://github.com/SutekhVRC/VibeCheck/wiki/Diagnostics) (just above Settings in the sidebar) while VibeCheck is on. If the OSC log stays empty while you move in VRChat, nothing is reaching VibeCheck.
  - Make sure you don't have two instances of VibeCheck open at the same time!
  - In **Settings > VRChat**, check that **VRChat** shows as found (automatic mode; hover its icon). If it doesn't, make sure VRChat is running with OSC on; turning OSC off and on again in VRChat's Action Menu can help.
  - In **Manual** mode, you may have multiple OSC apps binding to the same ports. Switch **Connect** to **Automatic**, which gives VibeCheck its own port, or use [VOR](https://github.com/SutekhVRC/VOR/releases/latest) to route VRChat data to both apps.

- **Pressing "Look for toys" only shows "Turn on VibeCheck first".**
  - VibeCheck needs to be on before it can search. Turn it on with **Power** (the ring) at the top of the sidebar, or switch on **Auto-on** in **Settings > Toys** to have the button do it for you.

- **I can't find Idle speed, Flip input or the mode levels for a motor.**
  - Click **More** at the bottom of the motor's **Output** section. To keep it open by default, switch on **Advanced** in **Settings > General**.

- **I can't find OSC data, Anatomy or Update rate for a toy.**
  - Press **Toy settings** (the toy icon) in the toy page's header. To show them by default, switch on **Toy settings open** in **Settings > General**.

- **I can't find a setting.**
  - Settings have short names now. Type what you're after in **Find a setting** at the top of the Settings page (for example `scan` or `port`), and hover a setting for what it does.

- **The Input heading says "VRChat not found", or the parameter list doesn't open.**
  - VibeCheck reads your avatar's parameters from VRChat's OSCQuery. Make sure VRChat is running with OSC on (Action Menu > Options > OSC), on the same computer, and that nothing blocks local network discovery (mDNS). Press the refresh button next to the message to try again. You can still type parameter names yourself.

- **A toy starts moving as soon as I turn VibeCheck on.**
  - VibeCheck now reads your avatar's current values when it turns on, so toys match your avatar straight away. If a motor has **Idle speed** set, it starts at that level; if a contact is already active, the toy follows it. Set Idle speed to 0 if you want the toy to stay still until something happens.

- **My toys stopped on their own, and the Diagnostics log says `vrchat disconnected`.**
  - VibeCheck stops every toy when VRChat closes or crashes, so nothing keeps running at its last level. It notices by checking VRChat's OSCQuery every few seconds; VRChat counts as gone after about 6 to 9 seconds without an answer. When VRChat is back, toys follow your avatar again. If this happens while VRChat is still running, something kept VibeCheck from reaching VRChat for a few seconds; please report it with your log file.

- **My toys pause for a moment when I load a world or change avatar.**
  - That's on purpose: VibeCheck stops toys on every avatar change, so nothing from the old avatar carries over. Loading a world reloads your avatar, so toys stop briefly, then pick up your avatar's values again.

- **The Test button is greyed out.**
  - Testing only works for a connected toy whose motor has **Idle speed** set to 0. Hover the button to see which applies.

- **I want to get rid of an old toy.**
  - Open it while it's offline, click **More** (the three dots) in the header, then **Delete toy**, and click again to confirm. See [Removing a toy](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#removing-a-toy).

- **I changed a lot of settings and want to start over.**
  - **Settings > Troubleshooting > Reset VibeCheck settings** puts every app setting back to its default. Your toys' settings are kept.

- **The sidebar is just a column of icons.**
  - It is collapsed. Click the icon at the top to expand it.

- **A toy's battery shows a waiting icon ("Reading the battery").**
  - Toys show up as soon as they connect, and VibeCheck reads the battery a few seconds later. If it stays that way, the toy didn't answer; VibeCheck tries again regularly while it's connected.

- **VibeCheck said my settings couldn't be read, and there's a `.bad` file.**
  - VibeCheck found a settings file it couldn't make sense of (it may have been cut short by a crash or a full disk). Rather than delete it, it renamed it, adding `.bad` on the end, and started over with default settings:
    - `Config.json.bad` is your old app settings. VibeCheck now uses the defaults, so set things up again in Settings.
    - `<toy name>.json.bad` (in the `ToyConfigs` folder) is a toy's old settings. That toy now starts with default settings.
  - The files are in `~/.config/com.vibecheck` on Linux and `%APPDATA%\com.vibecheck` on Windows. You can delete them once you don't need them, or send one with a bug report if this keeps happening.

- **VibeCheck stopped receiving anything from VRChat, even after restarting VibeCheck.**
  - If nothing is listening on VibeCheck's port for a moment while VRChat is running (for example when you close VibeCheck and start another OSC app, or the other way round), VRChat can give up and stop sending OSC for the rest of the session. Its log then says "OSC sending failed too often". Restart VRChat to fix it. Start VibeCheck (or your other OSC app) before VRChat, and avoid swapping them while VRChat is open. To check what VRChat sends, use [Diagnostics](https://github.com/SutekhVRC/VibeCheck/wiki/Diagnostics) instead of a separate OSC tool. This happens most on Linux (Proton).

# Connection issues

## No Bluetooth on my PC
  - Use [Intiface Central](https://github.com/SutekhVRC/VibeCheck/wiki/Intiface-Central) on your phone: pair your toys with it, then set **Toy connection** to **Intiface** in **Settings > Toys** and enter the address it shows. Your phone and PC need to be on the same Wi-Fi.

## My toys disconnected and VibeCheck says it lost the connection to Intiface
  - Intiface closed, the phone went to sleep, or the Wi-Fi dropped. VibeCheck keeps trying to reconnect every few seconds: open Intiface and start its server again, and your toys come back.

## Common Bluetooth Issues
  - Your Bluetooth adapter may just be really weak. (Feel free to ask for Bluetooth adapter recommendations.)
  - Make sure your Bluetooth adapter/dongle supports LE.
  - If your computer has an onboard Bluetooth interface, make sure it is disabled if you are using another Bluetooth interface (USB Bluetooth dongle).
  - Windows updates will sometimes re-enable previously disabled devices. So if you disabled your onboard Bluetooth before and are having issues where toys disconnect, you may need to re-disable your onboard Bluetooth.
  - Windows only supports the use of 1 generic Bluetooth interface at a time.

# How to connect

## Bluetooth
  - The Bluetooth interface you are using must support LE.
  - I recommend using an adapter that can handle more than one device and has a **strong/long-range** connection.
  - Make sure Bluetooth is enabled.
  - If using a Bluetooth adapter, make sure to disable your onboard Bluetooth device in Device Manager if you have one.
  - Plug in the Bluetooth adapter.
  - Start VibeCheck, turn it on, and press **Look for toys**. See [Connecting Toys](https://github.com/SutekhVRC/VibeCheck/wiki/Connecting-Toys).

# Avatar issues

- **My SPS 3 plug (penetrator) never makes the toy react, but sockets work.**
  - VibeCheck reads the plug's length from VRChat's OSCQuery, because VRChat never sends it over OSC. Make sure VibeCheck and VRChat are on the same computer and nothing blocks local network discovery (mDNS, used to find VRChat's OSCQuery). Turning VibeCheck off and on, or switching avatars, makes it look again.
  - The same applies to an older SPS plug in an SPS 3 socket: the socket's size also comes from OSCQuery.

- **My SPS Input Filter stopped matching after updating.**
  - Tags now match the socket's, plug's or touch zone's **name** (usually its menu label), not anywhere in the parameter. Change the tag to the zone's name. See [Avatar Setup](https://github.com/SutekhVRC/VibeCheck/wiki/Avatar-Setup#sps-input-filter).

# Avatar Configuration

## OSC

  - Each feature/motor of a toy can be assigned to different OSC parameters.
  - VibeCheck reads float and boolean parameters for toy input.
  - If you add a parameter to an avatar, remember to refresh VRChat's OSC config: **Settings > Troubleshooting > Reset VRChat OSC configs**, then reload your avatar.
