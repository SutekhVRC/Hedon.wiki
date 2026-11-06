# Themes

VibeCheck comes with several themes. Pick one in **Settings > Theme**; it applies and saves instantly.

<!-- Screenshot needed: the Theme picker in Settings, showing the theme preview cards. -->

| Theme | Look |
|---|---|
| **VibeCheck** (default) | Built from the VibeCheck logo's colours: coral and purple on deep wine, with soft neon glows and faint kiss marks |
| **Comfy** | Warm charcoal with apricot and oat accents, and a soft knitted texture |
| **Cute** | Pastel pink and lilac on dark plum, with cat ears and paw prints |
| **Fox Den** | Warm browns with orange and cream, fox ears, leaves and paw prints |
| **Midnight** | Deep blue with teal accents and a faint starfield |
| **Hardline** | Brutalist cyberpunk: black and grey with hazard yellow and red, square corners, hard shadows, monospace text and circuit traces |
| **Neon Kitten** | Hot pink and cyan neon on deep violet, with kitten ears, hearts and sparkles |

Each theme also recolours the VibeCheck logo, and some change the wording of a few messages (for example, Fox Den "sniffs" for toys).

## Making your own theme

Themes are small files in the app's source code, so making one means building VibeCheck from source. Each theme is one file in [`src/theme/themes/`](https://github.com/SutekhVRC/VibeCheck/tree/main/src/theme/themes): pick colours for a set of roles (background, panels, main accent, and so on), and optionally choose ears, a background pattern, an icon, corner style, shadows and font. New files show up in the theme picker automatically.

The full guide, including what each colour role is used for, is in [`src/theme/README.md`](https://github.com/SutekhVRC/VibeCheck/blob/main/src/theme/README.md).

Made a theme you like? Share it in the [Discord](https://discord.gg/C8ACSGSyfq) or open a pull request.
