# Intiface Central

VibeCheck normally connects to toys with your computer's own Bluetooth. If your computer has no Bluetooth (or a weak one), it can use **[Intiface Central](https://intiface.com/central/)** instead: an app for your phone (or computer) that connects to your toys. Your toys pair with Intiface, and VibeCheck drives them through it over your Wi-Fi.

## What you need

- **Intiface Central** on your phone (iOS or Android) or another computer. It's free, from [intiface.com/central](https://intiface.com/central/) or your phone's app store.
- The phone and the VibeCheck computer on the **same network** (your home Wi-Fi). A guest network that keeps devices apart won't work.
- A recent Intiface Central. If VibeCheck says it can't connect because of the version, update Intiface.

## Setting it up

1. Open **Intiface Central** and press **Start Server**.
2. Note the server address it shows, for example `192.168.1.20:12345`. On the same computer as VibeCheck, it's `127.0.0.1:12345`.
3. In VibeCheck, open **Settings > Toys** and set **Toy connection** to **Intiface**.
4. Type the address into **Intiface address** and press **Enter**. You don't need the `ws://` in front.
5. The light next to **Toy connection** turns green (hover it: *Connected to Intiface*).
6. Connect your toys in Intiface (its device list), or press **Look for toys** in VibeCheck, which asks Intiface to search. They show up in VibeCheck's sidebar as usual, with their settings.

Your toys' settings are the same as with Bluetooth: a toy you set up before picks them up again.

VibeCheck remembers addresses that connected. Next time, open the list next to **Intiface address** to pick one, name it (for example *Phone*), or forget it.

## While you play

- **Keep Intiface open and the phone awake.** If the phone sleeps or Intiface closes, VibeCheck loses the connection: your toys disconnect and stop, VibeCheck tells you once, and it keeps trying to reconnect every few seconds. Start Intiface's server again and your toys come back.
- **Wi-Fi adds a little delay** compared with Bluetooth on your computer. If toys feel laggy, a lower **Update rate** in the toy's settings can help.
- Use it on a **network you trust**: the connection between VibeCheck and Intiface isn't encrypted.

## Going back to Bluetooth

Set **Toy connection** to **Bluetooth** in **Settings > Toys**. Toys connected through Intiface disconnect, and VibeCheck uses your computer's Bluetooth again. **Reset VibeCheck settings** also switches back.

## If it won't connect

Hover the light next to **Toy connection** to see why. Common causes:

- **Intiface's server isn't started.** Press **Start Server** in Intiface.
- **The address is wrong.** Check it against what Intiface shows; the number after the colon (the port) matters too.
- **The phone and computer aren't on the same network**, or the network keeps devices apart (guest networks often do).
- **A firewall** on the computer running Intiface blocks it.
- **The version:** update Intiface Central.
