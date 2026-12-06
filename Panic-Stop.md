# Panic Stop

Something too much, or just need everything to stop right now? The panic stop halts every toy at once, and they stay stopped until you say otherwise.

![Stop button](images/panic-stop.png)

## Three ways to stop everything

| How | Where |
|---|---|
| **Stop** button | The square in a red ring at the top of the sidebar, next to Power |
| **Ctrl + Alt + P** | Anywhere on your computer, even when VibeCheck isn't the focused window |
| **`vibecheck/api/panic`** avatar parameter | From VRChat, e.g. a button in your expression menu. See [Advanced Features](https://github.com/SutekhVRC/VibeCheck/wiki/Advanced-Features#panic-stop) |

All three do the same thing:

- every toy stops straight away;
- anything VibeCheck was about to send is thrown away, so a toy can't start up again a moment later;
- the Stop button glows red and shows a ▶, and Power can't be used until you resume.

## Resuming

Click the Stop button again (now showing ▶) when you're ready.

- **Only the app can resume.** The hotkey and the avatar parameter can only stop, so a stray parameter or an accidental keypress can never start your toys again.
- **Toys don't jump back to where they were.** After resuming, each toy stays still until its input changes, for example the next touch or the next movement.
- The [Test](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#the-motor-switch-and-test) button doesn't run any toy while stopped either.

## If the hotkey doesn't work

The hotkey is shared with your whole computer, so occasionally it can't be used:

- another app already uses **Ctrl + Alt + P**;
- on some Linux desktops (especially Wayland) apps aren't allowed global hotkeys.

VibeCheck still starts normally either way, and the button and the avatar parameter keep working. If you'd like a way to stop from inside VRChat, add the `vibecheck/api/panic` parameter to your avatar.

## Related

- **Intensity** in [Settings > Toys](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#intensity) turns every toy down without stopping them.
- To stop just one motor, switch it **Off** on its tab; see the [Toy Options List](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#the-motor-switch-and-test).
