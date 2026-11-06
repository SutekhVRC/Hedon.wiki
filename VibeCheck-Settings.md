# VibeCheck Settings

Open Settings from the **Settings** button at the bottom of the sidebar. Settings are grouped into sections, and most save as soon as you change them.

<!-- Screenshot needed: the Settings page showing the Connection, General and Theme sections. -->

## Connection

### OSC Bind
The host:port VibeCheck listens on for OSC data from VRChat. Default: `127.0.0.1:9001`.

### OSC Remote
The host:port VibeCheck sends its OSC data to (VRChat). Default: `127.0.0.1:9000`.

After editing either address, **Apply** and **Revert** buttons appear. Applying turns VibeCheck off; turn it back on afterwards.

## General

These save instantly.

### Scan On Disconnect
If a toy disconnects, VibeCheck automatically scans for 10 seconds to try to reconnect it.

### Minimize On Exit
When you close VibeCheck, it goes to the system tray and keeps running in the background.

### Desktop Notifications
Show a desktop notification when a toy connects or disconnects.

### Open toy settings by default
When viewing a toy, show its [toy settings](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#toy-options) (OSC Data, Anatomy, Update Rate) without having to press **Toy settings**.

### Expand advanced feature options
When viewing a toy, have the **Advanced** section of the [feature settings](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#toy-feature-options) (Idle Speed, Flip Input, mode levels) open already.

### Turn on when scanning
Turn VibeCheck on automatically when you press the button to look for toys. When this is off, you need to turn VibeCheck on before scanning. Off by default.

This setting is stored on your computer by the app's interface rather than in VibeCheck's config file.

## Theme

Pick how VibeCheck looks. The change applies and saves instantly. See [Themes](https://github.com/SutekhVRC/VibeCheck/wiki/Themes) for the list, and for making your own.

## Troubleshooting

### Reset VRChat OSC configs
Deletes VRChat's saved avatar OSC files so they get regenerated. Use this if avatar parameters stop working, or after adding new parameters to an avatar you have used with OSC before. Press **Reset**, then press again within a few seconds to confirm. Reload your avatar in VRChat afterwards.

## About

Shows the installed VibeCheck version. When an update is available, an **Update** button appears here; it downloads and installs the update, then restarts VibeCheck.
