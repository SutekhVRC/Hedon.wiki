# Bluetooth

> **No Bluetooth on your computer?** You can connect your toys to [Intiface Central](https://github.com/SutekhVRC/VibeCheck/wiki/Intiface-Central) on your phone instead, and VibeCheck drives them through it.

**I RECOMMEND READING BPIO's HARDWARE DOC**
[ButtplugIO's Bluetooth hardware documentation](https://how.do.i.get.buttplug.in/hardware/bluetooth.html#what-type-of-bluetooth-dongle-should-i-use)

## Requirements

- Bluetooth LE (onboard / PCI / USB adapter)
- I recommend using an adapter that can handle more than one device and has a **strong/long-range** connection.
- If you are using an adapter, be sure any onboard generic Bluetooth interfaces are disabled.

## Getting Connected

- The Bluetooth interface you are using must support LE.
- Plug in the Bluetooth adapter.
- Make sure Bluetooth is enabled.
- If using a Bluetooth adapter, make sure to disable your onboard Bluetooth device in Device Manager if you have one.
- Start VibeCheck!

## Finding your toys in VibeCheck

1. Turn your toy on.
2. Turn VibeCheck on with **Power** (the ring) at the top of the sidebar.
3. Press **Look for toys** under the toys in the sidebar. (When no toys are online, the same button is in step 2 of the checklist on the home screen.)
4. VibeCheck searches for the **Scan time** set in [Settings > Toys](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#scan-time) (30 seconds by default); the button shows the seconds left, with a line under it that empties. Press the button again to stop early.
5. Each toy appears at the top of the list, with a green light, as soon as it connects, while the search carries on. Its battery shows a waiting icon (hover: *Reading the battery*) for a few seconds until VibeCheck has read it.

Notes:

- VibeCheck must be on before it can search. If it is off, pressing the button shows a reminder instead. To have the button turn VibeCheck on for you, switch on **Auto-on** in [Settings > Toys](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#auto-on).
- With **Rescan** on (in Settings > Toys), VibeCheck searches automatically when a toy disconnects, to try to reconnect it. That search stops after the scan time too.
- Lovense toys can also connect through Lovense's USB dongle. Only the newer dongle (the kind your computer sees as an input device) is supported; the older serial dongle no longer is.
- Toys you have connected before stay in the sidebar, greyed out, while they are offline, with their settings kept. To forget one, open it and use **More > Delete toy** ([Removing a toy](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#removing-a-toy)).
- The scan button's wording changes with the [theme](https://github.com/SutekhVRC/VibeCheck/wiki/Themes) (for example "Scan for toys" or "SCAN").

## Common Bluetooth Issues

- Your Bluetooth adapter may just be really weak. (Feel free to ask for Bluetooth adapter recommendations.)
- Make sure your Bluetooth adapter/dongle supports LE.
- If your computer has an onboard Bluetooth interface, make sure it is disabled if you are using another Bluetooth interface (USB Bluetooth dongle).
- [Motherboard integrated Bluetooth radios interfering](https://kb.plugable.com/bluetooth-adapter/your-computer-has-had-a-different-bluetooth-adapter-previously-or-has-a-built-in-adapter)
- Windows only supports the use of 1 generic Bluetooth interface at a time.
- [Windows OS only supports the use of 1 Bluetooth radio](https://docs.microsoft.com/en-us/windows-hardware/drivers/bluetooth/bluetooth-faq#how-many-bluetooth-radios-can-windows-support)
- Sometimes the NIC's SoC will die or bug, if you suspect this to be the case power down your PC completely and turn off the PSU and unplug it. Then press the power button for around 30 seconds. For example, this happens with MediaTek onboard wireless/bluetooth adapters for certain motherboards...
