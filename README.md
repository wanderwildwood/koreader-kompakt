# KOReader for the Kompakt

A way to set up [KOReader](https://github.com/koreader/koreader) so it reads like the phone's own apps: the [SimpleUI](https://github.com/doctorhetfield-cmd/simpleui.koplugin) plugin, with settings chosen for a small black-and-white screen. For the [Mudita Kompakt](https://mudita.com/products/kompakt/).

| | |
|---|---|
| ![The home screen and the library](screenshots/home-library.png) | ![The quick settings, and the menu over a book](screenshots/quick-reader.png) |

## Features

- **A home screen** with the book you are in, how far along you are, and your newest books.
- **A library of covers,** by book, author, series or tag.
- **Three tabs:** Library, Home and History.
- **Lato,** the typeface of the Kompakt's own apps, a size larger than KOReader's own.
- **Plain black and white:** no cover shadows, no ribbons, a framed progress bar.

Every setting, how to remove it, and the older patch: [the guide](docs/GUIDE.md).

## Good to know

The text of your books is not touched. KOReader's own menus, behind the arrow at the top, keep their look. If you already use SimpleUI, the settings file replaces your own, so keep a copy first.

## Install

Needs KOReader v2026.03 or newer. Everything goes into the `koreader` folder in the phone's storage.

1. Unzip `simpleui.koplugin.zip` from [SimpleUI's latest release](https://github.com/doctorhetfield-cmd/simpleui.koplugin/releases/latest), and put the folder `simpleui.koplugin` into `koreader/plugins/`.
2. Close KOReader (its menu, then Exit). Unzip `koreader-kompakt.zip` from the [latest release](https://github.com/wanderwildwood/koreader-kompakt/releases/latest) here, and copy its `fonts` and `settings` folders into `koreader/`, merging with what is there.
3. Open KOReader. In the top menu's first tab, set **Display mode** to "Mosaic with cover images" and **Start with** to "Home Screen".

## Privacy

Nothing here uses the network, and the plugin's daily check for its own updates is switched off.

## Credits and license

SimpleUI is by [doctorhetfield-cmd](https://github.com/doctorhetfield-cmd), under GPL-3.0, and is downloaded from its own page. Lato is by Łukasz Dziedzic, under the SIL Open Font License 1.1.

The settings file and the older patch are [GPL-3.0](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
