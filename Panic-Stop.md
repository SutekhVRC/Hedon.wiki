# Panic Stop

Something too much, or just need everything to stop right now? The panic stop halts every toy at once, and they stay stopped until you say otherwise.

<!-- Screenshot needed: the sidebar with the "Stop all toys" button, and the "All toys stopped" banner with Resume. -->

## Three ways to stop everything

| How | Where |
|---|---|
| **Stop all toys** button | At the top of the sidebar, under the On/Off card. In the collapsed sidebar it's the red square |
| **Ctrl + Alt + P** | Anywhere on your computer, even when VibeCheck isn't the focused window |
| **`vibecheck/api/panic`** avatar parameter | From VRChat, e.g. a button in your expression menu. See [Advanced Features](https://github.com/SutekhVRC/VibeCheck/wiki/Advanced-Features#panic-stop) |

All three do the same thing:

- every toy stops straight away;
- anything VibeCheck was about to send is thrown away, so a toy can't start up again a moment later;
- the sidebar shows **All toys stopped** with a **Resume** button.

## Resuming

Press **Resume** in the sidebar when you're ready.

- **Only the app can resume.** The hotkey and the avatar parameter can only stop, so a stray parameter or an accidental keypress can never start your toys again.
- **Toys don't jump back to where they were.** After resuming, each toy stays still until its input changes, for example the next touch or the next movement.
- The [Test](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#the-header) button doesn't run any toy while stopped either.

## If the hotkey doesn't work

The hotkey is shared with your whole computer, so occasionally it can't be used:

- another app already uses **Ctrl + Alt + P**;
- on some Linux desktops (especially Wayland) apps aren't allowed global hotkeys.

VibeCheck still starts normally either way, and the button and the avatar parameter keep working. If you'd like a way to stop from inside VRChat, add the `vibecheck/api/panic` parameter to your avatar.

## Related

- **Master intensity** in [Settings](https://github.com/SutekhVRC/VibeCheck/wiki/VibeCheck-Settings#toys) turns every toy down without stopping them.
- To stop just one motor, switch off **Enabled** on its feature in the [Toy Options List](https://github.com/SutekhVRC/VibeCheck/wiki/Toy-Options-List#the-header).
