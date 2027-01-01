# Maya for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/maya-skin
- Original author(s): Team Maya (Joost, Nico & Dennis)
- Licence: GNU General Public License (per the original extension listing).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Maya** skin (1.0.0.604 by Team Maya) to MediaPortal
1.39, x86 and x64. Maya is a 1366x768 skin with blue light-ray backgrounds,
custom MayaType fonts, weather media, logos and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `Maya-1.0.3.2-MP139.mpe1`, 81,252,596 bytes, 2,095 files |
| Extension GUID | `9f1e9fd5-bab9-4827-b8cc-4fc4cf0f25fe` |
| SHA-256 | `5f103e1fe5b262c19346976e4ec4bea7d8a5a30eaf1055c2b367c640a011c38a` |
| Static audit | 308 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts; 92 unresolved texture names are plugin/logo assets |
| Client test | x64 and x86: `Main: Skin is Maya using theme Skin default`; real skin loaded (`Skin Folder ...\data\skin\Maya`); Maya BasicHome plugin logs `Skin found`; Basic Home renders dynamic config menu around selected Live TV (Weather, Plugins, Live TV, Series, Movies), clock/date; original gamepad/remote action handling active |

## Plugin layout ownership (1.0.2.0)

- Ingested 495 missing plugin layout and media files from 50 plugin MPE1
  packages into `tree/skin/Maya` (579 payload entries for Maya: 13 already
  present, 71 divergent existing files kept; largest sets from Trakt,
  VeraControl, MyPipes, ClickfinderProgramGuide, MyFilms, MySports,
  MyVideoImporter, MP-TVSeries, MovingPictures and DownloadCentral).
- Adopted the plugins' invisible compatibility stub controls into the skin's
  own `movingpictures.xml` and `TVSeries.xml` (skin content unchanged).
- Rebuilt `Maya-1.0.2.0-MP139.mpe1` from the previous package manifest plus
  the 495 new entries; 0 duplicate destinations, 183 added XML files parse,
  0 unresolved imports.
- Portable client check (x64 and x86, all plugin packages installed):
  56/56 plugin windows open, 0 skin errors. Plugin packages that still log
  missing control ids against Maya's own older layouts: WebBrowser via the
  Avalon/Mustayaluca packages (`webbrowser.xml:2-6,8`), FritzBox
  (`FritzManager.xml:4711`), MovingPictures (`movingpictures.xml:4,5,7,12,
  13,16-20`), MP-TVSeries (`TVSeries.xml:10,526`), MPEIPlugin
  (`myextensions2.xml:9-11`), MyEmulators (`myEmulators.xml:9`), MyPrograms
  (`myprograms.xml:5,50`), PowerControl (`PowerControl.xml:5`), ShowTimes
  (`ShowTimesGUI.xml:4,51-53,55,56`), WorldClock (`WorldClock.xml:4-6`).
  Those plugin packages keep their own layouts until the Maya layouts define
  the controls.
- 1.0.2.1: `SubCentral.ModifySearch.xml` now defines the absolute numbering
  checkmark (control 226) that SubCentral 1.2.x expects; the control and its
  navigation (Episode button -> 226 -> Clear files) come from the SubCentral
  Maya layout shipped in the plugin package. SubCentral no longer logs a
  missing control id for Maya, so the plugin package can drop its own layouts.
- 1.0.2.2: the released package now installs the adopted compatibility stub
  layouts for `movingpictures.xml` and `TVSeries.xml` (1.0.2.0/1.0.2.1 still
  carried the pre-stub members); MovingPictures and MP-TVSeries no longer log
  missing control ids. P4 x64: 53/56 plugin windows open (same three
  pre-existing sweep failures MultiShortcut, MyMenu, Xtreme as in the Titan
  reference sweep), 0 skin errors. Open conflicts now 8: WebBrowser via
  Avalon/Mustayaluca (`webbrowser.xml:2-6,8`), FritzBox
  (`FritzManager.xml:4711`), MPEIPlugin (`myextensions2.xml:9-11`), MyEmulators
  (`myEmulators.xml:9`), MyPrograms (`myprograms.xml:5,50`), PowerControl
  (`PowerControl.xml:5`), ShowTimes (`ShowTimesGUI.xml:4,51-53,55,56`),
  WorldClock (`WorldClock.xml:4-6`).
- 1.0.2.3: `FritzManager.xml` carries the FritzBox Feed label control (id 4711,
  property `headerLabel`) from the FritzBox plugin's Maya layout; FritzBox no
  longer logs a missing control id. P4 sweep after standalone install into both
  portable clients: FritzBox window 464554871 opens on x64 and x86, 0 missing
  controls, 0 skin errors. Open conflicts now 7: WebBrowser via
  Avalon/Mustayaluca, MPEIPlugin, MyEmulators, MyPrograms, PowerControl,
  ShowTimes, WorldClock.
- 1.0.2.4: `myEmulators.xml` carries the invisible MyEmulators compatibility stub
  control 9 (`headerText`) from the plugin layout; MyEmulators no longer logs a
  missing control id. P4 sweep after standalone install into both portable
  clients: MyEmulators window 50910 opens on x64 and x86, 0 missing controls,
  0 skin errors. Open conflicts now 6: WebBrowser via Avalon/Mustayaluca,
  MPEIPlugin, MyPrograms, PowerControl, ShowTimes, WorldClock.
- 1.0.2.6: MPEIPlugin compatibility stub controls added to the Extensions layouts where the skin's older layout lacked the bound control ids (myextensions2.xml 9/10/11, myextensions2settings.xml 3, myextensions2info.xml 9); P4 sweep after standalone install into both portable clients: MPEIPlugin window 801 opens on all 21 complete skins x64 and x86 with 0 missing controls, 0 skin errors.
- 1.0.2.5: `myprograms.xml` adapted to the 1.39 MyPrograms layout contract: View-As is a menubutton (control 2), Switch View moves to the views menubutton (control 5), Refresh becomes control 4, the window imports the skin's own `common.facade.pictures.xml` facade (control 50, the window had no facade) and carries the invisible sort button stub (control 3). MyPrograms no longer logs missing control ids, button type conversion errors or the page load exception for Maya. P4 sweep after standalone install into both portable clients: MyPrograms window 3 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors.
- Standalone install removes 18 baseline files no skin package provides:
  8 MyTorrents universal media files (plugin-local), `SkinInfo.xml` /
  `MySkinInfo.xml` (Xtreme) and the 8 `MyTorrents-Maya-original-screens/`
  files replaced by 6 top-level `MP-MyTorrents_*.xml` layouts.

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
`Maya-1.0.2.6-MP139.mpe1`, then select **Maya** in the skin settings.

Origin and licence: see `NOTICE.md`.

## ShowTimes layout (1.0.2.7)

The skin now owns the ShowTimes layout: `tree/skin/Maya/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.0.2.7 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.0.2.8)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/Maya/MyFilms.xml` now has compat stub 2080 typed animation (GUIAnimation) instead of image, which MediaPortal logged as a type conversion error on window load. The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.0.2.8 rebuilt with the replaced layout member(s) (tree/skin/Maya/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.0.2.9)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/Maya/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Maya: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.0.2.9 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## WorldClock layout (1.0.2.10)

WorldClock 2.0.4 no longer installs skin files; the skin owns its WorldClock layout. `tree/skin/Maya/WorldClock.xml` now carry the invisible compatibility stub controls for the WorldClock plugin's [SkinControl] bindings (4 headerLabel, 5 footerLabel, 6 profileLabel).

Package 1.0.2.10 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep after tree sync and after standalone install in both portable clients: WorldClock window 7978 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-worldclock-fix-x64.log, -x86.log, logs/sweep-worldclock-final-x64.log, -x86.log).

## MediaPortal 1.39 UI plugin layouts (1.0.2.11)

PowerControl.xml now carries the PowerControl 1.0.3 layout; they are the plugin projects' existing 1.39 per-skin layouts, the legacy layouts belonged to the discontinued upstream VolumeControl/PowerControl/ScreenControl/BingImage plugins (old window ids 7971/7983/7975/7974); the 1.39 plugin projects generated per-skin layouts for all maintained skins, the same layouts the other skins already carry. 

Package 1.0.2.11 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep after standalone install in both portable clients: VolumeControl (3362), PowerControl (3361), ScreenControl (3359), BingImage (3356) and MailTip (7970) windows open on the 8 rebuilt skins x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-ui133-x64.log, logs/sweep-ui133-x86.log, logs/sweep-ui133-amped-mailtip-x64.log).

## WebBrowser layout compatibility (1.0.2.12)

WebBrowser.xml now carries the invisible compatibility stub buttons the WebBrowser plugin (window 16002, shipped by the Avalon and Mustayaluca packages) binds via [SkinControl]: 2 btnBack, 3 btnForward, 4 btnRefresh, 5 btnStop, 6 btnHome, 8 btnUrl (type button, 1x1 at -10,-10, visible no); the placeholder layout only had a background image. no design changes; the complete WebBrowser layout other maintained skins carry uses the same six button controls.

Package 1.0.2.12 rebuilt with the replaced layout member (`WebBrowser.xml`); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: WebBrowser window 16002 opens on all 3 skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-webbrowser-x64.log, logs/sweep-webbrowser-x86.log).

## MyFilms detail layout compatibility (1.0.2.13)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.0.2.13 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.0.2.14)

Round-2 plugin layout fixes for MediaPortal 1.39: `pcm_20.png`, `MyConnect4.xml`, `MyFrustration.xml`, `MyHexxagon.xml`, `MyYahtzee.xml`, `SleepControl.xml`, `mpNZB.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.0.2.14 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (1.0.3.0)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.0.3.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.0.3.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.0.3.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## MediaPortal 1.39 REVIEW baseline fixes (1.0.3.2)

MediaPortal 1.39 skin fixes.

* Add complete WorldWeather.xml layout (window 7977) with the view panels bound to #WorldWeather.View / #WorldWeather.ConditionView.
* TVSeries.facade*.xml: facade Right navigation now targets the hidden menu control 2 (was self-referencing control 50), so Right opens the view/filter menu.
* Package 1.0.3.2 rebuilt with the replaced/added payload members; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86).
