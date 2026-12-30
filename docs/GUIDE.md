# KOReader for the Kompakt

[KOReader](https://github.com/koreader/koreader) is the best reader there is for an E Ink phone, but it was drawn for Kindles and Kobos: small gray type, tight rows, and a file list where a library should be. This is a way to set it up for the [Mudita Kompakt](https://mudita.com/products/phones/mudita-kompakt/): the [SimpleUI](https://github.com/doctorhetfield-cmd/simpleui.koplugin) plugin, with settings chosen for a small black-and-white screen.

![The home screen and the library](../screenshots/home-library.png)

## What you get

- A **home screen** with the book you are in and how far along you are, and your newest books under it.
- A **library of covers**, by book, author, series or tag.
- **Three tabs** at the foot: Library, Home, History.
- The interface in **Lato**, the typeface of the Kompakt's own apps, a size larger than KOReader's own.
- No gray where the plugin would draw it: no cover shadows, no ribbons, a framed progress bar, plain quick-settings buttons.
- The plugin's daily check for its own updates switched off. Nothing else here uses the network.

The text of your books is not touched. That stays whatever you choose in the book.

![The quick settings, and the menu over a book](../screenshots/quick-reader.png)

SimpleUI is by doctorhetfield-cmd and is not part of this repository. What is here is a settings file for it, the two Lato fonts, and these steps.

## Installing

It needs KOReader v2026.03 or newer. It was tried with v2026.07.1 from [KOReader's own releases](https://github.com/koreader/koreader/releases) (the arm64 APK).

KOReader keeps its own `koreader` folder at the top of the phone's storage, beside `Download` and `Music`. Everything below goes into it, with [Cabinet](https://github.com/wanderwildwood/tana) or any file manager, or from a computer over USB.

1. **The plugin.** Download `simpleui.koplugin.zip` from [SimpleUI's latest release](https://github.com/doctorhetfield-cmd/simpleui.koplugin/releases/latest) (that file, not the "Source code" zip) and unzip it. Put the folder `simpleui.koplugin` into `koreader/plugins/`.
2. **The fonts and settings.** Download `koreader-kompakt.zip` from the [latest release](https://github.com/wanderwildwood/koreader-kompakt/releases/latest) here. Inside is a `koreader` folder holding:

   ```
   koreader/fonts/Lato-Regular.ttf
   koreader/fonts/Lato-Bold.ttf
   koreader/settings/simpleui/sui_settings.lua
   ```

   Close KOReader first (its menu, then Exit), so it does not write its own settings over these. Copy the `fonts` and `settings` folders into the phone's `koreader` folder, merging with what is there.
3. Open KOReader. In the top menu's first tab (the file cabinet), set **Display mode** to "Mosaic with cover images" and **Start with** to "Home Screen".

If you already use SimpleUI, the settings file replaces your own. Keep a copy of `koreader/settings/simpleui/sui_settings.lua` first, or leave the file out and make the changes by hand:

| In SimpleUI's settings | Set to |
|---|---|
| Style → Global Text Size | 120% |
| Style → Progress Bar Type | Framed |
| Bars → Navigation Bar → Tabs | Library, Home, History |
| Bars → Navigation Bar → Appearance → Proportions | Bar Size 125%, Icon Size 115% |
| Bars → Quick Settings Bar → Appearance → Button Type | Bare |
| Bars → Quick Settings Bar → Items | Bookmarks, Brightness, Night Mode, Settings |
| Library → Book Covers → Shadow | off, everywhere |
| Library → Book Covers → Badges → New Book | off |
| About → Automatic Update Check | off |

Lato is the one thing the menus cannot set: SimpleUI's font list does not show it, so it comes from the settings file.

Leave KOReader's own **Screen DPI** alone. Raising it cuts labels short and changes the page count of your books.

## What it does not change

KOReader's own menus, the ones behind the arrow at the top, keep their shorter rows and their gray lines and switches. SimpleUI does not reach them.

SimpleUI uses more memory than KOReader alone. On the Kompakt it opens and reads as usual; if Android closes KOReader while you are away from it, that is why.

## Removing it

Delete `koreader/plugins/simpleui.koplugin` and `koreader/settings/simpleui`, and set **Start with** back to the file browser. The two fonts can stay or go.

## The older patch

Before SimpleUI this repository was a patch that restyled KOReader's own menus: Lato, larger type and icons, taller rows, black lines. It is kept in [`old-patch/`](../old-patch/) and still works by itself: copy `2-kompakt-look.lua` into `koreader/patches/` (KOReader's own build only; the F-Droid build skips patches). It is no longer in the download. Used together with SimpleUI it makes the type larger a second time, so set Global Text Size back to 100% if you want both.

## License

The settings file and the older patch are GPL-3.0-only. Lato is by Łukasz Dziedzic, under the SIL Open Font License 1.1, included as `koreader/fonts/OFL.txt`. SimpleUI is its author's work, under GPL-3.0, and is downloaded from its own page.
