# Architecture and technical notes

This is the "plumbing" side of **Selene**: how Caelestia (Hyprland) is
translated to niri, what each file does, how the palette is generated and what
is still missing. If you only want to install the shell, go back to the
[README](../README.md).

Selene is an **unofficial reimplementation inspired by Caelestia**, not a fork:
it copies the design, not the code, and it does not need Hyprland.

## Name, install location and migration

The project on disk is `selene-shell`; it installs to
`~/.config/quickshell/selene` and is started with `qs -c selene`. Every
identifier carries the same name, so an old install or an old bind cannot pick
it up by accident:

| What | Where |
|---|---|
| Shell id (`qs -c`, IPC, `quickshell` config) | `selene` |
| Install directory | `~/.config/quickshell/selene` |
| State (palette, wallpaper) | `~/.local/state/selene` |
| Cache (thumbnails, video frames) | `~/.cache/selene` |
| Settings | `~/.config/selene/settings.json` |
| Layer namespaces | `selene-<panel>` (`selene-bar`, `selene-dashboard`, `selene-osd`, `selene-launcher`, …) |
| Desktop entry | `selene.desktop` |

The niri config binds every IPC call with the same id, for example
`spawn "qs" "-c" "selene" "ipc" "call" "dashboard" "toggle"`; see
[Controls](#controls) for the full list.

> **Migrating from an older install**: delete the previous directory under
> `~/.config/quickshell/` and the old state and cache directories, replace the
> old desktop entry with `selene.desktop`, and update every bind, autostart
> line or script that still calls `qs -c <old-id>`. Settings are not migrated
> automatically: copy them to `~/.config/selene/settings.json` if you want to
> keep them.

## How Caelestia works (and its translation to niri)

Caelestia does not "put" the windows inside the frame: **it asks the compositor
to reserve the border** and then draws the shape in that gap.

| Caelestia (Hyprland) | Here (niri) |
|---|---|
| `modules/drawers/Exclusions.qml`: 4 surfaces of 1×1 with `exclusiveZone` = bar width (left) and `Config.border.thickness` (the rest) | `Exclusions.qml`: the same 4 surfaces of 1×1 — top, right and bottom with `exclusiveZone: frameBorder`, left with `barBand`. They only reserve space; they draw nothing |
| Usable area = `[60, W-10] × [10, H-10]` | identical: bar 60 + border 10 |
| Hyprland's `gaps_out` = visible air | niri's `layout { gaps 10 }` |
| `BlobInvertedRect` (`borderLeft = bar.implicitWidth`, rest `border.thickness`, `rounding 25`, `smoothing 20`); the shape is drawn with `margins -50`, so the **outer** corners fall off screen and the inner ones are rounded | `Bar.qml` paints the same ring by hand: a 60 px left band, 10 px for the rest, and four 25 × 25 inline SVGs rotated per corner. Rounded inside, square outside, flush with the monitor |
| `fsTransitionProg`: in fullscreen `thickness`/`rounding` → 0 and the bar goes to `implicitWidth 0` | `Niri.hasFullscreen` → `shellRoot.fsProg` (0→1, 260 ms) animates band/border/radius to 0 and the bar content to width 0 |
| All the UI lives on **one** surface `caelestia-drawers` with an XOR input mask | Same idea: `Bar.qml` is one full-screen surface (`selene-surface`, Top) holding the band and the frame, with `mask: Region` limited to the band so the rest is click-through. The dashboard, Nexus and the launcher are still their own surfaces |
| `Wallpaper.qml` draws it from the shell | The wallpaper is set by `swaybg` (images) or `mpvpaper` (videos) from the *Wallpapers* tab picker |

## Numbers (Caelestia's real ones)

`plugin/src/Caelestia/Config/`, `tokens.hpp`, `BarWrapper.qml`:

| Token | Value | Use |
|---|---|---|
| `sizes.bar.innerWidth` | **40** | bar content width |
| `BarWrapper.padding` | `max(8, border.thickness)` = **10** | gutter on each side |
| `contentWidth` | `40 + 10·2` = **60** | left band of the frame |
| `border.thickness` | **10** | top/right/bottom border |
| `border.rounding` | **25** | inner and outer radius |
| `border.smoothing` | **20** | SDF blend (pending: blobs) |
| `spacing.medium` | **12** | separation between modules |
| `padding.large` | **16** | top/bottom margins |
| bar.workspaces.shown | **5** | maximum visible slots (the window scrolls with the active one) |
| icons | 20 / 24 / 32 / 48 px | small / medium / large / XL |

All of that is in `Theme.qml` (`borderThickness`, `barInner`, `barPadding`,
`barBand`, `barSpacing`, `barVPadding`, `rounding*`, `padding*`, `icon*`).

## Pieces

1. **Chrome** (`Bar.qml`): one full-screen `PanelWindow` on the Top layer,
   namespace `selene-surface`, `ExclusionMode.Ignore`. It paints the frame ring
   (60 px left band, 10 px elsewhere, four 25 × 25 inline SVG corners rotated
   per corner: rounded inside, square outside, centre transparent) and hosts
   the bar content in a clipped `Item` over the band. `mask: Region { width:
   band; height: window }` makes everything else click-through. Because the band
   and the frame are the same buffer there is no seam to show when niri redraws
   after a workspace change. In fullscreen, `fsProg` shrinks band, border and
   radius to 0 and the content width to 0.
2. **Bar content**: 40 px of content inside the 60 px band (gutter 10).
   Module order like Caelestia:
   logo → workspaces → spacer → **window icon + title, vertically** →
   spacer → tray → clock (tower) → status icons (pill) → power. Space is
   reserved by `Exclusions.qml` (4 × 1×1 surfaces), not by the bar itself.
3. **Modules**: `BarIcon` (hover StateLayer at 8 %, full radius, no
   background), `Workspaces` (`surfaceContainer` pill with the workspaces that
   exist in niri: 7 px dot when empty, 11 px square when occupied, `error` if
   urgent, and a filled 32 px `primary` pill that slides with the 500 ms
   spatial curve; click focuses, wheel changes workspace), `ActiveWindow` (app
   icon by `app_id` via `AppIcons.qml` + title rotated -90°), `Clock` (tower
   with a calendar icon, hour and minute stacked and `AM`/`PM` inline next to
   the hour when the 12-hour format is on; `Settings.clock24h` hides the suffix
   and shows `00`–`23`), `StatusIcons` (pill with network/audio/battery in
   `secondary`), `Tray` (24 px icons).
4. **Dashboard** (`Dashboard.qml` + `DashboardTabs.qml` + `DashPage.qml`,
   plus `MediaPage.qml`, `PerformancePage.qml` + `PerfBlob.qml`,
   `WeatherPage.qml` and `WallpapersPage.qml`): a replica of Caelestia's
   `modules/dashboard`.

   *Structure*: a full-screen `PanelWindow` (Top) with an opaque **PanelBg**
   (`surface`, r28, `MultiEffect` shadow at 60 %) instead of a scrim. The panel
   comes down with `offset` 1→0 and goes up 0→1 when closing, with an
   asymmetric animation: a 420 ms entrance with `easingEnter` (spatial curve
   with a slight bounce) and a 240 ms exit with `easingExit` (it accelerates
   and leaves, no bounce). The `offset` is driven by an explicit
   `NumberAnimation` in `onOpenedChanged`, not by a `Behavior`: that way the
   duration and the curve are chosen by direction and not by whatever value
   the property had on the previous frame. Opacity only kicks in during the
   last 40 % of the exit, so the panel does not fade while it is still
   sliding. Its **width animates** to that of the active page (839 px on
   Dashboard, 961 px on the rest), while the page carousel slides with a
   500 ms `Behavior` (a `Row` with the 5 pages and `x = -pageOffsets[tab]`,
   all inside a viewport with `clip`).

   *Tabs* (`DashboardTabs.qml`, like `Tabs.qml`): a uniform 44 px row,
   `StateLayer` per tab (hover 8 %, ripple whose radius mutates
   `pressed ? 12 : height/2`), 24 px icon + 16 px label with a 200 ms
   `ColorAnimation`, a 1 px `outlineVariant` separator and a **3 px pill
   indicator** whose width is that of the current text
   (`TextMetrics.advanceWidth`, minimum 24) and which moves with a 500 ms
   `Behavior`. It uses `nonAnimWidth` so the indicator does not restart while
   the panel animates its width.

   **Dashboard** page: 2 × 6 `GridLayout` of **839 × 374**, spacing 12 (the
   exact measurements of `sizes.dashboard`):

   | Card | Position | Size | Content |
   |---|---|---|---|
   | weather | (0,0) | 275 × 112, r42 | 76 px `secondary` icon, 37 px `primary` DemiBold, 16 px description (2 lines) |
   | user | (287,0) | 340 × 112, r28 | 80 px circular `.face` (`MultiEffect` mask) with scrim + `primary` diamond that morphs on hover (click → zenity → `~/.face`), 46 px gem with the **Artix** logo, `niri…` pill and 42 px uptime |
   | time | (0,124) | 110 × 250, r16 | `hh ••• mm AM/PM` tower at 37/33/37/24 px with tight line spacing |
   | calendar | (122,124) | 389 × 250, r28 | month in English (`title.small` 19 px), week M-S 16 px Medium (weekend in `tertiary`), days 16 px with out-of-month at 40 %, `today` with an animated 32 px blob, month transition (`translate ±20 px` + fade in 2 phases), wheel and middle click → today |
   | resources | (523,124) | 104 × 250, r16 | 3 rings of 64 px, thickness 6, CPU / RAM / disk icons |
   | media | (639,0) | 200 × 374, r56 | **circular cover** of 156 px (inset 22) with a `MultiEffect` mask and shadow (margin 34 = 12 + 4 + 18 like `Media.qml`) and a **wavy 180° progress arc** (`Ring` of 172 px, `startAngle -180`, `sweep 180`, 180 segments, `wavy: true`, amplitude 0.5 and frequency 8, wave paused when not playing); title 19 px `primary`, album 16 `outline`, artist 16 `secondary`, controls (prev/next 40, play 80 × 48 `primary`) and **bongocat** (`assets/bongocat.gif`, only while there is media and it animates only while playing) |

   **Media** tab (`MediaPage.qml`, 961 × 374), redesigned after Caelestia's
   `Media.qml`: three columns — cover + spectrum (300 px), details/controls in
   the middle, lyrics (280 px) on the right.

   - *Circular cover with spectrum*: `CoverVisualiser.qml` draws the cover
     fully rounded (`coverRadius 100`, `coverSize 200`) and, around it, 32 bars
     3 px wide driven by `Cava.qml`. Cava runs as a `Process` with
     `assets/cava.conf` (60 fps, 32 bars, pulse/auto source, mono, ascii
     0-100) and each sample is gamma-flattened and smoothed
     (`0.4 · previous + 0.6 · new`); the bars are placed at the distance from
     the centre to the edge of the square for each angle plus a 12 px gap, so
     they hug the circle, and they are only active while the tab is visible
     (`active && visible`).
   - *Details*: title 28 px DemiBold, artist 20 px, album 18 px in
     `secondary`, with `Unknown artist` / `Unknown album` fallbacks, and a
     "Nothing playing / Play something for it to show up here!" empty state.
   - *Timeline*: position and length labels plus a track that grows from 6 to
     8 px on hover with a 10→14 px handle; click and drag seek with
     `playerctl position` (interpolated between samples). If the player does
     not publish `mpris:length` the timeline is not seekable and the length
     reads `--:--`.
   - *Controls*: shuffle (tonal when on), previous 48, play/pause 56 in
     `primary`, next 48 and loop, which cycles None → Track → Playlist and is
     tonal whenever it is not None. Each button is a circle that changes
     colour on hover.
   - *Lyrics panel* (`Lyrics.qml` + `LyricList.qml`): fetches synced LRC from
     **lrclib.net** with `curl` (first `/api/get` with artist, title, album and
     rounded duration; if that fails, `/api/search` by artist + title), parses
     the `[mm:ss.xx]` timestamps into lines, handles the instrumental case and
     keeps an **in-memory cache** keyed by artist/title/album so switching
     back to a track does not hit the network again. `LyricList.qml` highlights
     the line matching the current position, scrolls it to the centre with a
     420 ms spatial curve and seeks to a line's timestamp when it is clicked.

   **Performance** tab (`PerformancePage.qml` + `PerfBlob.qml`, 961 × 374),
   rewritten after Caelestia's `Performance.qml`/`HeroCard`:

   - *Row 1* (150 px): two hero cards — CPU with the `primary` accent and GPU
     with `secondary`. Each one has a 52 px ring with the usage percentage and
     the icon inside, a 16 px title in the accent plus an 11 px subtitle (the
     CPU model / the cleaned GPU name), a temperature row (16 px thermometer +
     `NN °C`, which turns the `error` colour above 90 °C) over an 8 px rounded
     bar filled with `temperature/100` and, at the bottom right, a 92 px
     organic blob (`PerfBlob.qml`, a `Canvas`) whose lobes (4/8/10) and depth
     (0.06/0.16/0.26) change at the 40 % and 80 % load thresholds, with the
     percentage centred in 22 px.
   - *Row 2* (212 px): **Memory** card (190 wide, r16, `tertiary` accent) with
     a 270° ring gauge (start −225°, sweep 270°, 9 px stroke) that shows the
     percentage and "Used", plus "x.x / y GiB" underneath. **Storage** card
     (300 wide, r48 — deliberately different — `secondary` accent) with the
     same 270° gauge, here containing a disk icon and the percentage, and a
     right column with "Storage", "used / total" and "Root filesystem".
     **Network** card (fills the rest, r28, `primary` accent) with a `Canvas`
     sparkline of the last 30 samples (upload line in `secondary` with a 15 %
     fill, download line in `tertiary` with 20 %, 2 px round joins, maximum
     scale smoothed to at least 1 KiB/s) and two rows (download/upload icons,
     12 px label, 14 px Medium speed) with the formatted speeds.

   Unlike Caelestia there is **no battery tank and no per-disk picker**: the
   battery stays in the bar and its popout.

   **Weather** tab (`WeatherPage.qml`, 961 × 374), rewritten after Caelestia's
   `WeatherTab.qml`:

   - *Header*: the city (26 px DemiBold, `onSurface`) over the date line
     (12 px, `onSurfaceVariant`); on the right, the sunrise/sunset stats
     (26 px icon in `tertiary`, 11 px label, 13 px DemiBold value).
   - *Big card*: full width, height 106, r40, `surfaceContainerHigh`. Its
     centred content is the 84 px weather glyph in `secondary` plus a column
     with the 46 px Medium temperature in `primary` and the 14 px description
     in `onSurfaceVariant`.
   - *Three detail cards* (52 px high, r14): Humidity (drop icon,
     `secondary`), Feels like (thermometer, `primary`) and Wind (wind icon,
     `tertiary`); 11 px label at 75 % and 13 px DemiBold value.
   - *Forecast*: a "7-day forecast" label (14 px DemiBold) and a row of 7 equal
     cards (r18) with the day (13 px DemiBold `primary`, "Today" for index 0),
     the date (11 px at 70 %), a 30 px glyph (`secondary`) and "min° / max°"
     (12 px DemiBold `tertiary`).

   The data comes from `Weather.qml` (Open-Meteo, 30 min); the sources and the
   exposed fields are in [Services](#pieces).

   The other tab, **Wallpapers**, is described below.

   *Animations* (`Theme.qml`): durations `durSpatialFast 350`, `durSpatial
   500`, `durSpatialSlow 650`, `durSlow 300`, and the entrance/exit pair
   `durEnter 420` / `durExit 240` with `easingEnter`
   `[0.38,1.21,0.22,1,1,1]` and `easingExit` `[0.3,0,0.8,0.15]` (cubic
   bezier). The other curves are 6-point ones: `easingSpatialFast
   [0.42,1.67,0.21,0.9,1,1]`, `easingSpatialSlow`, `easingEffectsFast`,
   `easingEffects`, `easingEffectsSlow`, `easingStandard*`. Rule: **enter with
   a spatial curve (slight bounce), leave with an accelerated and shorter
   curve**; if an exit animation uses the entrance curve you see the snap back
   at the end. `StateLayer.qml` and `Ring.qml` (animated value + wave) are the
   shared pieces.

5. **Wallpapers** (a replica of `services/Wallpapers` + `WallpaperList`):
   `Wallpapers.qml` scans `~/Pictures` with `scripts/list-wallpapers.sh`
   (images and videos; video thumbnails with `ffmpeg`, cached by md5 in
   `~/.cache/selene/wallpapers`), reads the current wallpaper from the
   state or from `~/.cache/current_wallpaper` and applies it with
   `scripts/set-wallpaper.sh` (swaybg for images, mpvpaper for videos; it
   keeps `$XDG_STATE_HOME/selene/wallpaper` and
   `~/.cache/current_wallpaper` in sync with any other picker that reads
   `~/.cache/current_wallpaper`).

   `WallpapersPage.qml`: a big r28 card with a header ("27 wallpapers ·
   aper.png"), a shuffle button and a horizontal `PathView` carousel (284 px
   item, 260 × 146 thumbnail) with `scale` 1 / 0.82 / 0, opacity, a shadow on
   the active one, a `primary` check and click → apply. It is the **5th tab**
   of the dashboard, so you can also reach it by moving the mouse over the
   logo.

   The repo ships a small set of wallpapers and `scripts/install-wallpapers.sh`
   copies them to the user's pictures folder (`xdg-user-dir PICTURES` or the
   first one that exists among `Pictures`, `Imagenes`, `Imágenes` and
   `Images`). It merges `assets/wallpapers/` with an optional `wallpapers/`
   folder, skipping repeated file names, and the installer **asks** before
   copying anything (`--wallpapers` copies without asking, `--no-wallpapers`
   skips the question).

6. **Services** (all without plugins, through `Process` + IPC):
   `MediaInfo.qml` (playerctl; picks the player with
   `scripts/pick-player.sh` —it prefers the one that is playing and publishes
   a title, ignoring `playerctld`—, interpolates the position between samples
   and mind you: `{{position}}` and `mpris:length` arrive in **microseconds**),
   `AppIcons.qml` (`app_id` → icon through the `Icon=` of the `.desktop` file)
   and `Cava.qml` (cava → 32 normalised values, only while the media tab is on
   screen). `Ring.qml` draws the rings in segments because Qt's paths are
   broken in some builds. The data services:

   | Service | Where the data comes from |
   |---|---|
   | `Weather.qml` | **Open-Meteo** (`api.open-meteo.com/v1/forecast`, `current` + `daily`, `forecast_days=7`), refreshed every **30 min**. The location comes from `SELENE_WEATHER_LOCATION` (either `lat,lon` or a city name, resolved through Open-Meteo geocoding) and, if it is not set, from `ip-api.com` geolocation. The WMO code → Nerd Font glyph table and the English condition table live in the file. Exposed fields: `temp`, `description`, `code`, `area`, `feelsLike`, `humidity`, `wind`, `sunrise`, `sunset`, `forecast[{date,day,label,code,min,max}]` and `ready`. |
   | `Sys.qml` | one `sh -c` every **1500 ms** that prints 16 newline-separated values, parsed by `update()`: CPU % from `/proc/stat`, RAM from `/proc/meminfo`, root disk from `df -kP /`, battery from `/sys/class/power_supply/BAT*`, temperatures from the `k10temp` and `amdgpu` hwmon sensors, GPU load from `/sys/class/drm/card*/device/gpu_busy_percent` and network counters from `/proc/net/dev` (speeds are computed in QML from the byte deltas, with a 30-sample `netHistory` and a smoothed `netMax`). The CPU and GPU names come from `/proc/cpuinfo` and `lspci`. It also carries the session data (distro, user, host, uptime, interface and IP). |

## Dynamic palette

Selene does **not** use matugen: there is no matugen dependency and no
template anywhere. Like Caelestia, **generation happens outside the shell**,
but with its own scripts: `scripts/palette.py` takes a seed colour from the
wallpaper and computes the M3 tonal palettes, `scripts/recolour.py` repaints
the other applications, and the result is written to
`~/.local/state/selene/scheme.json`. The shell only *observes* it
(`FileView` with `watchChanges` in `Theme.qml`, like `Colours.qml` with
`${Paths.state}/scheme.json`) and recolours everything live with the
animations it already had.

```
wallpaper  ──►  scripts/scheme.sh  ──►  scheme.json  ──►  Theme.qml (live)
                        │
                        └──►  recolour.py  ──►  kitty · gtk3 · gtk4 · niri · rofi · mako · waybar · wlogout
```

| Piece | What it does |
|---|---|
| `scripts/palette.py` | takes the seed from the wallpaper (`magick` → pixels, picks the dominant colour with chroma) and generates the palette. *Tone* is CIELAB `L*`, same as in HCT, and chroma is clipped to the sRGB gamut. Modes `dark`/`light`/`auto`: auto averages the gamma-encoded luminance of a 64×64 downscale and picks light above 0.58, so a bright wallpaper gets the light palette and a dark one keeps the dark palette, both with the wallpaper's colours. It also writes `term0..15` for the terminal. |
| `scripts/recolour.py` | repaints the **existing** configs by replacing only the colours of known keys (`@define-color`, `key #hex`, `clave: #hex;`, `active-color`…). It uses no templates and breaks nothing you have at hand. |
| `scripts/scheme.sh` | the glue: picks the wallpaper (or one passed in), extracts a frame if it is a video (`ffmpeg`), generates the JSON, repaints, and reloads kitty (`SIGUSR1`), mako, niri (`touch config.kdl`) and the GTK `color-scheme`. |
| `M3Palette.qml` | M3 roles with the usual values as defaults; `loadFromJson()` replaces them. It is called that (and not `Palette`) because `Palette` already exists in QtQuick. |
| `Theme.qml` | exposes the same names as before (`primary`, `surfaceContainer`…) bound to `palette.*`, so no other `.qml` had to change. |

The chosen mode lives in `${XDG_STATE_HOME}/selene/mode`, which is what makes
**auto** stick: once picked, every wallpaper change re-runs `scheme.sh` without
`--mode`, it reads the file, and the palette follows the new wallpaper. Nexus
reads that file (`modeFile`), so it highlights *Auto* even though the resolved
theme is dark or light, and the palette row reads `dynamic · auto · dark`.

It fires by itself: `scripts/set-wallpaper.sh` calls `scheme.sh` at the end (it
can be skipped with `--no-scheme`), so changing the wallpaper from the
*Wallpapers* tab, over IPC or from any script that calls `set-wallpaper.sh`
recolours everything.

`scheme.sh` does **not** send a desktop notification when the wallpaper
changes: that popup was removed on purpose, because it fired on every single
change and the recolouring is already visible. Only real errors are still
announced, and those come from `set-wallpaper.sh` (missing `mpvpaper`,
unsupported format, file not found).

```sh
scripts/scheme.sh                    # recalculate with the current wallpaper
scripts/scheme.sh --mode light       # force light (it is remembered)
scripts/scheme.sh --mode auto        # according to the wallpaper's luminance
```

Files it touches: `~/.config/{kitty/colors.conf, gtk-3.0/gtk.css,
gtk-4.0/{gtk,gtk-dark,libadwaita}.css, rofi/colors.rasi, mako/colors.conf,
waybar/colors.css, wlogout/colors.css, niri/theme.kdl}` and it rebuilds
`niri/config.kdl` = `config.base.kdl` + `theme.kdl`.

> - GTK clients that are already open need to be restarted; new apps pick the
>   colours up already. Kitty reloads instantly and so does niri (it reloads
>   its config when the file changes).
> - If you use an external theme that overwrites those files, run `scheme.sh`
>   again (or change wallpaper) to get the dynamic palette back.
> - `libadwaita.css` is GNOME's big stylesheet: only the known
>   `@define-color` entries are replaced; the rest of its palette stays as it
>   is.


> Implementation notes:
>
> - The rounded inner corners of the frame are drawn from a 25 × 25 inline SVG
>   (`data:image/svg+xml`) tinted with `shellSurface` and rotated per corner.
>   `Canvas` in a layer surface re-renders on every frame (19% of a core for
>   four corners) and a `Shape` with `PathAngleArc` is not much better; the
>   decoded SVG is a cached texture and keeps the shell at ~1%. One extra
>   25 × 25 layer surface per corner also cost about 1% each, which is why the
>   notches are plain `Image`s inside the single chrome surface.
> - The whole chrome is one full-screen `PanelWindow` instead of a bar plus a
>   separate frame: two surfaces at different layers exposed the boundary
>   whenever niri redrew them (workspace switch, fullscreen), which read as a
>   seam. One surface cannot show a seam. `mask: Region` keeps the transparent
>   part click-through, and a full-screen static surface is cheap (~0.9% idle,
>   measured after the shell settles).
> - `Ring.qml` draws the arc with rectangles whose long axis is **tangential**
>   (rotation `ang`, not `ang + 90`) and only computes the number of segments
>   (one every ~2 px of arc, with overlap): with fewer it looked like a ring of
>   dots instead of a continuous stroke.
> - `MultiEffect` does not combine `maskEnabled` + `shadowEnabled` (the mask is
>   lost): the shadow goes on an `Item` wrapping the already masked image (like
>   Caelestia's `CoverArt`, shadow outside and mask inside).
> - Modules inside a `ColumnLayout` define `implicitWidth`/`implicitHeight`,
>   **not** `width`/`height`: the layout overrides those two with the implicit
>   ones and, if they do not exist, the module ends up 0 high (invisible hover
>   background and pills).
> - Modules inside a `ColumnLayout`/`Grid` use `implicit*`.
> - niri 26.04 does not expose fullscreen over IPC. It is detected by comparing
>   `layout.tile_size` with the logical size of the output: in fullscreen they
>   are equal, maximised it stays inside the working area. That stops maximising
>   from collapsing the frame (same as `fullscreen > 1` in Caelestia).
> - The sidebar is a 404 px `PanelWindow` with the 380 card inside and
>   `margins.right: 0`; the card moves from `x=12` to `x=416` with `prog` and
>   the right edge of the window matches the edge of the screen, so "going out"
>   literally means driving out past the edge. `mask: Region { item: card }`
>   keeps the input region glued to the card: closed (or half out) it does not
>   eat clicks from the desktop. The alternative — animating
>   `anchors.rightMargin`— does not work with `Behavior`, and repositioning the
>   surface every frame is noticeable.
> - Any `Behavior` whose `duration` depends on the same boolean that animates
>   the property keeps the old duration: the object's bindings update in
>   declaration order and the `Behavior` starts first. That is why the panels
>   use an explicit `NumberAnimation` with `stop()`, `duration/easing = ...`,
>   `to = ...`, `start()`.
> - The session column has no panel at all: a transparent full-height
>   `PanelWindow` whose `implicitWidth` is `pad + buttonSize + rightPad` and
>   whose right margin adds `(-implicitWidth - 5) · offsetScale`, so the
>   buttons start off screen and slide in; only the 80 px buttons (and the
>   bongocat) take input, because the window has no background.
> - The shell UI speaks **English**: date and time formats, the calendar month
>   and weekday names, lock screen strings, error messages and the wallpaper
>   page use English literals, so screenshots and docs match the code.

## Controls

```sh
qs -c selene ipc call dashboard toggle   # pin / close
qs -c selene ipc call dashboard open
qs -c selene ipc call dashboard state    # pinned|hover|open (for debugging)
qs -c selene ipc call dashboard tab 4    # 0 dash · 1 media · 2 perf · 3 weather · 4 wallpapers

qs -c selene ipc call wallpaper toggle   # opens the carousel
qs -c selene ipc call wallpaper list     # paths, one per line
qs -c selene ipc call wallpaper current  # current wallpaper
qs -c selene ipc call wallpaper set /path/wallpaper.png

qs -c selene ipc call wallpaper scheme          # recalculate palette
qs -c selene ipc call wallpaper mode dark      # dark · light · auto
qs -c selene ipc call wallpaper colors         # "dynamic · dark"
```

Example of your own binds (without stepping on the ones the shell already
ships). The niri config uses the same form — every call goes through
`qs -c selene ...`, which is the only shell id a bind may use:

```kdl
Mod+Alt+D { spawn "qs" "-c" "selene" "ipc" "call" "dashboard" "toggle"; }
Mod+Alt+W { spawn "qs" "-c" "selene" "ipc" "call" "wallpaper" "toggle"; }
Mod+Alt+Shift+D { spawn "qs" "-c" "selene" "ipc" "call" "wallpaper" "mode" "dark"; }
Mod+Alt+Shift+L { spawn "qs" "-c" "selene" "ipc" "call" "wallpaper" "mode" "light"; }
```

To keep the wallpaper across restarts, at the start of niri:

```sh
~/.config/quickshell/selene/scripts/set-wallpaper.sh --restore
```

`run.sh` already does it for you when the shell starts.

## Popouts, OSD, notifications, launcher, session and lock

Ported from Caelestia's `modules/`, adapted to niri with no C++ plugin and no
`Shape`/`Path` (everything with `Rectangle` and system processes).

| Piece | Files | Caelestia equivalent |
|---|---|---|
| Bar popouts | `Popouts.qml`, `PopoutNetwork.qml`, `PopoutAudio.qml`, `PopoutBattery.qml`, `PopoutClipboard.qml`, `PopoutSlider.qml` | `modules/bar/popouts/*` (width 320 network/audio, 250 battery, 360 clipboard, padding 16) |
| OSD | `Osd.qml`, `FilledSlider.qml` | `modules/osd/*` — vertical sliders 30×150, right of the screen, hidden after 2 s |
| Launcher | `Launcher.qml`, `scripts/list-apps.py` | `modules/launcher/*` — list above the search field, row 600×57, 7 visible |
| Notifications | `Notifications.qml`, `NotifCard.qml`, `NotifPopups.qml` | `modules/notifications/*` — 430 card, 42 icon, drag to dismiss |
| Sidebar | `Sidebar.qml` | `modules/sidebar` — notifications grouped by app (counter and expand) and DND (380). It is **notifications only**: header with title and count, *Clear* button, Do not disturb toggle, list and empty state. The Wi-Fi chip, the mic chip and the volume slider footer are gone |
| Session | `Session.qml` | `modules/session` — no card any more: a vertical column of floating rounded **80 × 80** icon buttons on the right: Log out · Shut down · animated bongocat (`assets/bongocat.gif`) · Hibernate · Reboot. No panel background, no header, no labels |
| Lock | `Lock.qml`, `LockSurface.qml`, `LockWlSurface.qml` | `modules/lock` — a blurred copy of the wallpaper, the clock with the date and the weather in the top-left corner, the MPRIS card under it (artwork, title, circular transport buttons, progress and times) and the password pill at the bottom centre, answered by PAM (`Quickshell.Services.Pam`). No lyrics, calendar or notification cards: they made the screen look scattered |
| Nexus | `Nexus.qml`, `DisplayPage.qml`, `RegionPage.qml`, `KeybindsPage.qml`, `Settings.qml`, `scripts/niri-binds.py`, `scripts/niri-config.py`, `scripts/set-timezone.sh` | `modules/nexus` (reduced version, eight tabs: Appearance, Notifications, Session, Niri, Display, Region, Keybinds and About). **Display** reads `niri msg --json outputs` (name, make/model, modes, refresh rates, current scale and transform) and lists one card per monitor with resolution, refresh rate, scale and rotation; *Apply* runs `scripts/niri-config.py --output NAME --output-mode WxH@HZ --output-scale S --output-transform T --reload`, which creates or updates the `output "NAME" { }` block, keeps the split `config.base.kdl` + `theme.kdl` setup working and reloads niri. **Region** is time zone only: it lists the zones of `/usr/share/zoneinfo` and applies one with `pkexec` + `scripts/set-timezone.sh`. The keyboard (layout, variant, repeat delay and rate) lives in **Niri** next to spacing and corner radius, written into the `input` block by `scripts/niri-config.py` and reloaded. Everything it changes is saved to `~/.config/selene/settings.json` through `Settings.qml`; the desktop entry `selene.desktop` opens it with `qs -c selene ipc call nexus toggle`. The **Keybinds** tab lists every entry of the niri `binds` block, rebinds the key of an existing one, deletes it or creates a new one for an application (`.desktop` list) or for a shell action; see *Keybinds* below. **About** reuses that same list to show the six shell shortcuts with the keys you actually have, next to the niri and Quickshell versions and the current scheme |

### IPC

```sh
qs -c selene ipc call launcher toggle
qs -c selene ipc call sidebar toggle
qs -c selene ipc call session toggle
qs -c selene ipc call nexus toggle
qs -c selene ipc call lock toggle
qs -c selene ipc call popouts open network
qs -c selene ipc call notifications dnd on|off|toggle
```

### Keybinds (in `~/.config/niri/config.kdl`)

`Mod+D`/`Mod+Space` launcher · `Mod+N` sidebar ·
the dashboard opens by moving the mouse over the top edge (`TopHotspot.qml`)
or with `Mod+Shift+D` · `Mod+Shift+E` session · `Mod+Shift+L` lock ·
`Mod+Shift+N` Nexus.
If you use the split configuration, `config.kdl` is rebuilt with
`cat config.base.kdl theme.kdl > config.kdl`
(or with `scripts/niri-config.py --reload`).

**Editing them from Nexus** (`Mod+Shift+N` → *Keybinds*). niri rejects two
top-level `binds` blocks (`duplicate node`), so the editor cannot drop an
included file: it edits the single block in place.

- `scripts/niri-binds.py list` returns JSON with every entry: `keys`, `kind`
  (`app`, `shell` or `niri`), `command`, `action` and a readable `label`. The
  parser is brace aware and strips KDL strings before counting braces, so
  multi-line entries and `{ spawn-sh "…"; }` bodies are read correctly, and
  unknown nodes, comments and spacing are preserved.
- `add --keys Mod+Shift+K --app firefox` writes
  `Mod+Shift+K { spawn "gtk-launch" "firefox"; }` before the closing brace;
  `--shell "…"` writes `spawn-sh` and `--niri-action close-window` writes a
  compositor action.
- `set-key --index N --keys …` replaces only the key token of that entry and
  `remove --index N` deletes its lines. Both check for a key that is already
  bound and report the label it holds.
- Every change is validated with `niri validate -c <temporary file>` **before**
  writing (a bad keysym comes back as `invalid key: Bogus` in the Nexus
  status line), the previous file is kept as `config.base.kdl.bak`, and the
  split layout is rebuilt (`base + theme` → `config.kdl`) before
  `niri msg action load-config-file`.
- The page captures combinations with `Keys.onPressed` in the Nexus
  `FocusScope` (Super → `Mod`, Ctrl, Alt, Shift; letters, digits, F1–F12,
  arrows, `Print`, punctuation) and requires at least one modifier. The
  *New binding* button opens a picker with the shell actions as chips and the
  `.desktop` applications of `scripts/list-apps.py`, with a search field.
- Deleting is two-step (the × turns into a check for 2.5 s) so a stray click
  does not drop a binding.

### niri integration

- Rounded corners: `window-rule { geometry-corner-radius 12; clip-to-geometry true }`.
  An external theme may bring its own rule (sometimes with radius 0) and, being
  later than the base one, it overrides it; `scripts/niri-config.py` writes the
  radius both in `config.base.kdl` and in `theme.kdl` and rebuilds `config.kdl`.
- `scripts/niri-config.py --gaps N --radius N --reload` adjusts gaps/radius and
  reloads niri (`niri msg action load-config-file`). Nexus → **Niri** tab
  exposes the same (version, gaps 4/8/10/16/24, radius 0/8/12/16/24 and
  reload).
- `Niri.qml` feeds the shell with `niri msg --json` (workspaces, windows,
  outputs, keyboard layout and fullscreen detection).

### Notes

- The shell registers its own `NotificationServer`: `run.sh` stops `mako` so
  that `org.freedesktop.Notifications` is free. If mako starts again, the
  notifications disappear from the shell.
- The OSD polls `wpctl` (400 ms) and `brightnessctl` (500 ms) because there is
  no reactive brightness object here; volume could be migrated to
  `Quickshell.Services.Pipewire`.
- The **chrome** (bar + frame) used to be a bar window plus a separate frame
  window on another layer. Whenever niri redrew them, the boundary showed up as
  a seam — most visibly right after a workspace switch. It is now one
  full-screen surface (`Bar.qml`, namespace `selene-surface`) that paints the
  band, the border and the four rounded inner corners and hosts the bar content
  clipped to the band, with `mask: Region` so the transparent rest is
  click-through. Measured idle cost: ~0.9 %, 412 MB RSS, 6 layer surfaces in
  total. The early figures (16 % for a full-screen frame) came from measuring
  while the shell was still settling after a restart.
- Real lock with **ext-session-lock**: `WlSessionLock` + `LockWlSurface`
  (`WlSessionLockSurface`) create one surface per monitor. The content
  (`LockSurface.qml`, modelled on Caelestia's centred card) is a single rounded
  card over the blurred wallpaper (a frame is extracted with `ffmpeg` when the
  wallpaper is a video): weather and the media card on the left, a 112 px clock
  with the date and the password pill on the right. The lyrics, calendar and
  notification cards were removed: they competed with the clock and left the
  screen looking scattered. PAM (`login`, current user) unlocks; the exit
  animation finishes before releasing the lock.
  `qs -c selene ipc call lockpreview toggle` shows the UI without
  locking (useful for debugging, because the compositor does not allow
  screenshots while locked).
- The bar logo opens the **app launcher** (click); the dashboard no longer
  depends on it: it opens with the top edge or `Mod+Shift+D`.
- Launcher: Caelestia's typography (`body.medium`/`body.small` at 15/12 px),
  icons at 70 % of the row and a soft shadow. Navigation with ↑/↓, PgUp/PgDn,
  Home/End, Tab/Shift+Tab, Ctrl+J/K and Enter; the arrows are captured with
  `Keys.priority: Keys.BeforeItem` so the `TextInput` does not eat them.
- The network/audio/battery popouts open **on hover** over the icon and close
  when you leave it (200 ms of grace when crossing towards the panel). A click
  only makes sure they are open. All three popouts stay **warm**: their data
  timers always run (even while the panel is hidden), so opening one shows
  data on the first frame, and the Wi-Fi list is fetched with
  `nmcli device wifi list --rescan no`, which returns the cached scan instead
  of blocking on a fresh one, so the network popout opens instantly. The
  *Rescan* button still performs a real scan (`nmcli device wifi rescan`
  followed by a re-list). Height animates 160 ms when new Wi-Fi data arrives.
- The popouts open with the motion of the notification sidebar, not with a
  zoom: no `scale` anywhere. The card **rises 18 px** into place
  (`y: (1 - prog) * 18`) while it fades in (`opacity = prog * 1.8`, solid at
  55 %), all driven by `durSpatialFast` + `easingEnter`. The height is the one
  thing that must not animate on open: sizing would read as jelly, so the card
  snaps to its final height (`Behavior` enabled only by `root.sizing`, switched
  on once the open animation finishes) and only animates 200 ms with the
  standard curve when new content changes it later. `mask: Region { item:
  frame }` keeps input on the card, so the 18 px of surface above it during the
  slide stays click-through.
- Clipboard is the fourth popout (`Mod+Alt+V`), 360 px wide, and the only one
  that takes the keyboard **exclusively** while open, so you can type in the
  search box right after the hotkey without clicking first. `run.sh` starts
  `wl-paste --watch cliphist store` once per session (it checks with `pgrep`
  so restarting the shell doesn't stack watchers); the panel reads
  `cliphist list`, keeps the `<id>\t<preview>` pairs, and filters them in QML.
  Copying pipes `cliphist decode <id> | wl-copy`, deleting pipes the matching
  line back into `cliphist delete`, and the bin button asks twice before
  `cliphist wipe`. Newlines are already flattened by `cliphist list`, and
  screenshots show up as `[[ binary data … png … ]]` entries. Those get a
  thumbnail: before the rows render, the panel sends the image ids to
  `scripts/clip-thumbs.sh`, which decodes each one and writes a 96×96 cover
  crop to `${XDG_CACHE_HOME}/selene/clip/<id>.png` (skipped when the file
  already exists). The row then shows that file at 32×32 and a friendly
  `Image · 1366×768 · 797 KiB` label instead of the raw preview; copying still
  pipes the original bytes to `wl-copy`, so the image survives intact.
  `ClipboardIcon.qml` puts a clipboard glyph above the clock, and it only
  appears when the history is not empty (a 4 s `cliphist list | awk` poll).
- Session opens on hover over the power icon and gives 1.6 s to cross the
  screen to the right-hand column; leaving the panel closes it in 250 ms. The
  column slides in from the edge with a fade (`offsetScale` 1→0 with the enter
  curve, back with the exit curve) and is fully keyboard navigable: ↑/↓ move
  the focus with `KeyNavigation`, Enter/Space runs the focused action and Esc
  closes. Each button animates its radius (`roundingL` → `roundingXL` while
  focused → `roundingM` while pressed) and paints `secondaryContainer` when
  focused. There are no labels and no card: the icon and the `Accessible.name`
  carry the meaning (a tooltip-free design, like Caelestia's). Lock and suspend
  are no longer part of this menu — lock is still reachable from Nexus and
  `Mod+Shift+L`, and suspend can be bound to `session-action.sh suspend`.
- The sidebar (notification centre) opens with an invisible 10 px strip on the
  right edge (`EdgeHotspot.qml`), with a 110 ms delay so it does not trigger
  when you brush the edge, and it does not open while the session menu is
  open. It closes when you leave the panel.
- Notifications are grouped by application (name lowercased so `Firefox` and
  `firefox` join), with a counter and expand on clicking the header. Floating
  cards expire after 6 s hiding themselves, but **they stay in the history**;
  they are only dismissed by dragging them or with ×.
- Opening the sidebar or the session menu withdraws the floating cards (they
  used to peek out over the edge).
- Session actions: `scripts/session-action.sh` uses `systemctl` if it exists
  and `loginctl` if not (elogind on Artix/runit). On systems without systemd
  (Artix with OpenRC, for example) those actions go through
  `loginctl`/elogind.

## Pending

What is still missing (compared with Caelestia's `modules/` and `services/`):

- **Keybinds**: no way to edit the *action* of an existing binding from Nexus
  (only its key), no conflict UI beyond the error message and no recording of
  bare keys without a modifier.
- **Bar popouts still missing**: bluetooth, tray menu, active window, lock
  state and the Wi-Fi password dialogue. The clipboard panel
  (`PopoutClipboard.qml`, `Mod+Alt+V`) is already there.
- **Window info / switcher** (`modules/windowinfo`): window list with preview
  and buttons (close/maximise), Caelestia's Alt+Tab style.
- **Utilities panel** (`modules/utilities`): idle inhibitor, screen recording
  (`gpu-screen-recorder`), recording list and toasts.
- **Area picker** (`modules/areapicker`): region capture with editor.
- **Background** (`modules/background`): desktop clock, audio visualiser and
  wallpaper transitions.
- **Bar**: VPN and the active player (MPRIS), next to the network, audio and
  battery modules.
- **Palette**: the HCT maths in `scripts/palette.py` is still an approximation
  (CIELAB `L*` + clipped chroma); a closer match to Material You's tonal
  palettes is pending. Everything else already ships through
  `scripts/scheme.sh`, `scripts/palette.py` and `scripts/recolour.py`.
- **Native Quickshell services**: today volume comes from `wpctl` every
  400 ms-1 s and battery/network from `nmcli`/`upower`. Migrating to
  `Quickshell.Services.Pipewire`, `UPower` and `Networking` removes the
  `Process`es and makes the OSD and popouts instant. Meanwhile the dashboard
  pages still gate their work with `active`, and `MediaInfo` only interpolates
  when something is playing.
- **Shell**: panels (dashboard, Nexus, launcher) on the same surface as the
  bar, with an SDF-blob frame (smoothing and jelly physics) instead of the
  rotated SVG corners.
- **Lock**: fingerprint/face (PAM `fprint`/`howdy`/`visage`) on top of the
  password.
- Rebuilding `quickshell-git` against Qt 6.12.1 (version warning on startup).
