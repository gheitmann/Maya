# Maya for MediaPortal 1.39

Unofficial port of the **Maya** skin (1.0.0.604 by Team Maya) to MediaPortal
1.39, x86 and x64. Maya is a 1366x768 skin with blue light-ray backgrounds,
custom MayaType fonts, weather media, logos and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `Maya-1.0.1.1-MP139.mpe1`, 67,933,697 bytes, 1,598 files |
| Extension GUID | `9f1e9fd5-bab9-4827-b8cc-4fc4cf0f25fe` |
| SHA-256 | `2c1876bfb355313f98ebe9f240d4ffee49c6d29c30b0a2565497d7b2935bf016` |
| Static audit | 308 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts; 92 unresolved texture names are plugin/logo assets |
| Client test | x64 and x86: `Main: Skin is Maya using theme Skin default`; real skin loaded (`Skin Folder ...\data\skin\Maya`); Maya BasicHome plugin logs `Skin found`; Basic Home renders dynamic config menu around selected Live TV (Weather, Plugins, Live TV, Series, Movies), clock/date; original gamepad/remote action handling active |

## Port changes

- Skin `references.xml` version raised from 1.1.0.0 to 1.4.0.0 for
  MediaPortal 1.39.
- Repaired damaged XML in `mytvpriorities.xml` (duplicate closing control tag).
- Added include stubs for `BasicHome.recentlyaddedMovies.xml` and
  `BasicHome.recentlyaddedSeries.xml`.
- Updated 1.39 window IDs: global search music 510 -> 30886, myemulators
  2497 -> 50910, settings general 705 -> 1016, topbar home 3004 -> 3005.
- Mapped 12 undefined plugin-skin fonts to existing Maya fonts (Segoe Light,
  font11-16/13, dingbats, mediastream).
- **Original Maya BasicHome plugin restored:** the plugin from the 2010 package is
  included with its `CompatibleVersion` metadata updated to MediaPortal 1.39;
  `MayaSkin.xml` is installed to `%Config%`. Basic Home uses the original
  plugin-driven menu (Live TV, Series, Movies, Music, Settings, Pictures,
  Weather, Plugins) with background images and submenu properties.
- Outdated bundled 2010 plugins/config (MovingPictures, Cornerstone, language
  files, MayaSkin.xml, base DLLs) are omitted; original skin files, custom
  files and fonts are kept.

- Legacy `<type>togglebutton</type>` controls mapped to `<type>button</type>`
  (unknown control in 1.39).

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`Maya-1.0.1.1-MP139.mpe1`, then select **Maya** in the skin settings.

Origin and licence: see `NOTICE.md`.
