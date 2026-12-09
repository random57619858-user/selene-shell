# Selene

A shell for [niri](https://github.com/YaLTeR/niri) with the [Caelestia](https://github.com/caelestia-dots/shell) look: a sidebar, a dashboard, a launcher, notifications, a session menu, a lock screen and wallpapers that generate the colours of everything else. All QML, all [Quickshell](https://quickshell.org/).

It's not a fork of Caelestia and it doesn't need Hyprland. It's a from-scratch build for niri, with no C++ plugins and no weird dependencies. If you've used Caelestia, the looks and the keybinds will feel familiar.

> **Unofficial.** Not Caelestia, not made by them, not affiliated. Breakdown of what is and isn't theirs at the bottom.

**Read this in:** English · [Español](README.es.md)

> Status: beta. Fine for daily use, a few panels are still missing (see [docs/architecture.md](docs/architecture.md)).

## Screenshots

<p align="center">
  <img src="Screenshots/desktop-selene.png" width="100%" alt="Desktop: bar, frame and palette generated from the wallpaper">
</p>
<p align="center">
  <img src="Screenshots/launcher-selene.png" width="49%" alt="Launcher with application search">
  <img src="Screenshots/selene-notificacion.png" width="49%" alt="Notification sidebar with Do not disturb">
</p>
<p align="center">
  <img src="Screenshots/selene-dashboard-dashboard.png" width="49%" alt="Dashboard: weather, session, calendar, resources and media">
  <img src="Screenshots/selene-dashboard-media.png" width="49%" alt="Media tab: cover with spectrum, seekable timeline and synchronised lyrics">
</p>
<p align="center">
  <img src="Screenshots/selene-dashboard-performance.png" width="49%" alt="Performance tab: CPU and GPU, memory, storage and network">
  <img src="Screenshots/selene-dashboard-weather.png" width="49%" alt="Weather tab: current conditions and 7-day forecast">
</p>
<p align="center">
  <img src="Screenshots/selene-dashboard-wallpapers.png" width="100%" alt="Wallpapers tab of the dashboard">
</p>

## What you get

- **Bar on the left** with workspaces, the focused window, the tray, a clock, network/volume/battery and power.
- **One frame, not two pieces.** The bar band and the rounded border around your windows are the same surface, so switching workspaces doesn't show a seam. In fullscreen the band and the border collapse to zero and your window gets the whole screen.
- **Dashboard** with five tabs: overview (weather, user, calendar, resources, media), **Media** (cover with a cava spectrum, seekable timeline, shuffle/loop, synced lyrics from LRCLIB), **Performance** (CPU and GPU with load-shaped blobs, memory and storage gauges, network graph), **Weather** (now, plus a 7-day forecast) and **Wallpapers**.
- **Launcher** with search and arrow keys. Papirus icons by default.
- **Clipboard** on `Mod+Alt+V`: everything you copy, with a search box. Images and screenshots get a real thumbnail, text gets its first lines. `Enter` copies the highlighted entry, `Del` deletes it, `Esc` closes. A small clipboard icon appears in the bar (above the clock) only while there is history.
- **Notifications** of its own, grouped by app, with Do not disturb. The bar icons animate like the notification popups when they change.
- **Session menu**: logout, shutdown, hibernate and reboot in one card in the middle of the screen over a dimmed backdrop. Arrows move, `Esc` or a click outside closes. There's a bongocat, obviously.
- **Lock screen**: blurred wallpaper and one centred card. Weather and the playing track on the left, a big clock and the date on the right, password pill under it. Locking and unlocking animate in and out.
- **Wallpapers** (images or videos) with a **dynamic palette** that recolours the shell, kitty, GTK and niri.
- **Nexus**, the settings panel: appearance (dark, light or **auto**, which follows the wallpaper, 12/24h), notifications, session, niri (gaps, corner radius, keyboard layout and repeat), **display** (a little preview of each monitor, then resolution, refresh rate, scale and rotation), **region** (time zone, asked through `pkexec`), **keybinds** and about.

The UI is in English: dates, calendar, lock screen, error messages, wallpaper page.

## Requirements

- Arch Linux, Artix or something based on them (tested on Artix + OpenRC).
- niri already working. It's the compositor; this shell doesn't replace it. If it's your first time, the [niri guide](https://yalter.github.io/niri/) covers install and first start.
- A Wayland session, and some disk space for whatever wallpapers you throw at it.

### Packages

Official repos first, AUR only when a package isn't there. Repo names change between distros (`galaxy`/`world` on Artix, `extra`/`core` on Arch), so the table only says official vs AUR.

| Package | What for | Source | Needed |
|---|---|---|---|
| `quickshell` | the runtime (`qs`) | official | yes |
| `niri` | the compositor | official | yes |
| `swaybg` | image wallpapers | official | yes |
| `ffmpeg` | frames and thumbnails for video wallpapers | official | yes |
| `imagemagick` | palette and thumbnails | official | yes |
| `networkmanager` | `nmcli`, for the network popout | official | yes |
| `wireplumber` | audio session | official | yes |
| `playerctl` | media keys and the media card | official | yes |
| `brightnessctl` | brightness keys | official | yes |
| `python` | palette, recolour and keybind scripts | official | yes |
| `kitty` | the terminal on `Mod+T` | official | yes |
| `fish` | optional shell setup | official | yes |
| `curl` | weather and lyrics | official | yes |
| `ttf-jetbrains-mono-nerd` | bar and tray glyphs | official | yes |
| `papirus-icon-theme` | launcher and tray icons | official | yes |
| `cliphist` | clipboard history | official | yes |
| `wl-clipboard` | `wl-copy`/`wl-paste` for the clipboard panel | official | yes |
| `mpvpaper` | video wallpapers | **AUR** | yes |
| `ttf-rubik` | the interface font | **AUR** | yes |
| `cava` | spectrum in the Media tab | official | recommended |

`wireplumber` pulls in `pipewire`, but on Artix/OpenRC nothing starts them for you: `run.sh` does it when the shell starts. If you run PulseAudio apps, add `pipewire-pulse`. Without `cava` the Media tab just has no spectrum.

The installer builds `trizen` if you have no AUR helper. `ttf-rubik` fails to build on some systems; when that happens it grabs the Rubik variable font from Google Fonts into `~/.local/share/fonts/rubik` so the shell doesn't lose its font.

## Install

```sh
git clone https://github.com/<your-user>/Selene-Shell
cd Selene-Shell
./install.sh
```

That's the whole thing. It asks for your password for packages (`sudo`, or `doas` if that's what you have) and asks before touching anything that matters. What it does:

1. installs the missing packages from the repos, then from the AUR (`mpvpaper`, `ttf-rubik`);
2. copies the shell to `~/.config/quickshell/selene` (or links it with `--link`);
3. creates `~/.config/selene/settings.json`, the state/cache dirs, and the Nexus entry in the launcher;
4. optionally sets up fish (aliases, no greeting, fastfetch), writes `~/.config/kitty/kitty.conf` so kitty starts fish and loads the palette, and sets Papirus-Dark + Adwaita-dark for GTK;
5. copies the bundled wallpapers to your pictures folder, if you say yes (`--wallpapers` / `--no-wallpapers` skip the question);
6. writes `~/.config/niri/config.kdl`. If you already have one it asks, keeps a backup, and if you say no it only touches the startup line. Then it runs `niri validate` and puts your old file back if that fails;
7. makes sure dbus, elogind (OpenRC) and NetworkManager are running, asking first;
8. optionally sets up autostart from tty1;
9. picks a wallpaper and generates the palette if you're already in a Wayland session.

Want to read it first? It's a plain `.sh` file, one step per section. Just want to know what's missing?

```sh
sh scripts/deps.sh --check
```

Then enter niri:

```sh
niri-session                       # systemd

dbus-run-session -- niri           # Artix with OpenRC or runit
dbus-run-session -- niri-session   # Artix with dinit
```

`niri-session` only talks to systemd and dinit; on OpenRC it prints `No systemd or dinit detected` and quits, which is why the installer and the tty1 autostart use `dbus-run-session -- niri`.

Already inside niri? Log out and back in. Then hit **`Mod + Shift + D`** (or shove the mouse against the top edge), open **Wallpapers** and pick one. Colours generate themselves.

> `Mod` is Super, the one with the Windows logo.

## Using it

- **Top edge** → dashboard.
- **Right edge** → notification centre.
- **Logo in the bar** → launcher.
- **Power icon** → session menu.
- **Network / volume / battery** → popout on hover.

### Weather

Open-Meteo. With no configuration it guesses your location through `ip-api.com`. To be explicit, set `SELENE_WEATHER_LOCATION`, as a city or as coordinates:

```sh
export SELENE_WEATHER_LOCATION="Lima"
export SELENE_WEATHER_LOCATION="-12.05,-77.05"
```

### Nexus

`Mod + Shift + N`. Appearance, notifications, session, niri settings (gaps, radius, keyboard layout and key repeat), display (resolution, refresh rate, scale and rotation of each monitor), region (time zone), keybinds, about.

The Display page reads what niri reports through `niri msg --json outputs` and writes an `output "NAME" { }` block into your niri config, so a mode change survives a reboot.

Everything you change goes to `~/.config/selene/settings.json` and survives restarts. Delete that file to go back to default.

### Keybinds

The Keybinds page reads your niri `binds` block. Pencil to change a combination, × twice to delete, *New binding* to add one: pick an app (Firefox, kitty, …) or a shell action (launcher, dashboard, notifications, Nexus, session, lock) and press the keys. `Esc` cancels.

Nothing is written until `niri validate` says yes, so an invalid or taken combination just shows the reason in the status line. Your old config stays as `~/.config/niri/config.base.kdl.bak`, and if you use the split setup `config.kdl` is rebuilt from `config.base.kdl` + `theme.kdl` before the reload.

## Wallpapers and colours

The dashboard looks for wallpapers in your pictures folder: whatever `xdg-user-dir PICTURES` says, or the first that exists of `~/Pictures`, `~/Imagenes`, `~/Imágenes`, `~/Images`.

The repo ships a small set. The installer asks before copying them; you can redo that any time:

```sh
sh scripts/install-wallpapers.sh
```

Changing the wallpaper recolours the shell, kitty, GTK and niri:

- `scripts/recolour.py` writes `kitty/colors.conf` (and makes `kitty.conf` include it), `gtk-3.0/selene.css` and `gtk-4.0/selene.css` (with `@import url("selene.css")`), and `niri/theme.kdl` (included from `config.kdl`).
- GTK apps need a restart to pick it up. kitty reloads on `SIGUSR1`, niri on `niri msg action load-config-file`.
- Your choice is remembered and applied again on login.
- No notification pops up when it changes. On purpose.

### Papirus icons

Every icon comes from Papirus-Dark: launcher rows, tray, notifications, the focused window. Three things make that happen:

- `scripts/deps.sh` treats `papirus-icon-theme` as required;
- the installer writes `gtk-icon-theme-name=Papirus-Dark` into `~/.config/gtk-3.0/settings.ini` and `gtk-4.0/settings.ini` and applies it with `gsettings`;
- `run.sh` exports `QT_QPA_PLATFORMTHEME=gtk3` when Qt's GTK theme is installed, so `Quickshell.iconPath()` resolves through GTK instead of dropping to `hicolor`.

No usable icon in a `.desktop` file? You get `application-x-executable` instead of a hole.

## Installer options

| Option | What it does |
|---|---|
| `--link` | link the repo instead of copying (handy if you're tweaking the shell) |
| `--no-deps` | don't install packages |
| `--no-bootstrap` | don't build `trizen` |
| `--no-icons` | don't configure Papirus (the package still gets installed) |
| `--wallpapers` / `--no-wallpapers` | copy the wallpapers / never copy them |
| `--fish` / `--no-fish` | write `~/.config/fish/config.fish` / leave fish alone |
| `--autostart` / `--no-autostart` | start niri from tty1 / don't touch your login files |
| `--no-niri` | don't touch your niri config |
| `--force-niri` | overwrite `config.kdl` without asking (still keeps a backup) |
| `--start` / `--no-start` | start niri when done / don't |
| `--yes` | yes to everything except autostart and starting niri |

Something conservative for a machine that already runs niri:

```sh
./install.sh --no-niri --no-autostart
```

Bits can also run alone:

```sh
sh scripts/deps.sh            # pacman + AUR
sh scripts/deps.sh --check    # only report what's missing
sh scripts/autostart.sh install|status|remove
```

## Does the install actually work?

`tests/clean-install.sh` runs the installer against a throwaway `HOME`/`XDG_*` tree and checks what came out. No root, no risk to your real config:

```sh
sh tests/clean-install.sh
```

It installs into an empty config, then checks that the shell, the settings file, the Nexus entry, `kitty.conf` (palette include + fish), `gtk-3.0`/`gtk-4.0` (`selene.css` + `@import`), `niri/config.kdl` (theme include + startup line, validated) and the fish block are all there and match the palette. Then it runs the installer again to be sure a second pass keeps `shell.qml` and clears stale files, recolours with a different wallpaper and checks that kitty, GTK and niri follow, and runs the launcher's app scan.

## Rebuilding quickshell after a Qt update

Quickshell links against a specific Qt. When `qt6-base` updates, the installed `quickshell` keeps pointing at the old one, prints

```
WARN: Quickshell was built against Qt 6.12.0 but the system has updated to Qt 6.12.1 ...
```

and can die whenever it likes. The AUR git package can't help while `git.outfoxxed.me` is down, so build the release tarball instead: no git, just the archive from the GitHub mirror.

```sh
sh ~/.config/quickshell/selene/scripts/install-quickshell.sh
```

It downloads `v0.3.2` from `github.com/quickshell-mirror/quickshell/archive/refs/tags/`, writes a `PKGBUILD` that uses that tarball, runs `makepkg -f` and installs with `sudo pacman -U`, replacing the repo package. Pass a tag to build another version:

```sh
sh scripts/install-quickshell.sh v0.3.2
```

By hand it's one directory, one file and two commands:

```sh
mkdir -p ~/quickshell-build && cd ~/quickshell-build
curl -fLO https://github.com/quickshell-mirror/quickshell/archive/refs/tags/v0.3.2.tar.gz
```

`PKGBUILD`:

```bash
_pkgname=quickshell
pkgname="$_pkgname-git"
pkgver=0.3.2
pkgrel=1
pkgdesc='Flexible toolkit for making desktop shells with QtQuick'
arch=('x86_64' 'aarch64')
url='https://github.com/quickshell-mirror/quickshell'
options=('!strip')
license=('LGPL-3.0-only')
depends=('qt6-declarative' 'qt6-base' 'jemalloc' 'qt6-svg' 'libpipewire' 'libxcb' 'wayland' 'libdrm' 'mesa' 'cpptrace' 'polkit')
makedepends=('vulkan-headers' 'spirv-tools' 'qt6-shadertools' 'wayland' 'wayland-protocols' 'cli11' 'ninja' 'cmake')
provides=("$_pkgname")
conflicts=("$_pkgname")
source=("quickshell-0.3.2.tar.gz::file://$HOME/quickshell-build/v0.3.2.tar.gz")
sha256sums=('SKIP')

build() {
  cd "quickshell-0.3.2"
  cmake -GNinja -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    -DCMAKE_INSTALL_PREFIX=/usr -DINSTALL_QML_PREFIX=lib/qt6/qml
  cmake --build build
}

package() {
  cd "quickshell-0.3.2"
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 LICENSE -t "$pkgdir/usr/share/licenses/$_pkgname"
}
```

```sh
makepkg -f
sudo pacman -U quickshell-git-*.pkg.tar.zst
```

The package conflicts with and replaces the repo one, so afterwards `pacman -Q quickshell-git` is the thing to check. Restart the shell and the warning is gone. `scripts/deps.sh` warns about a mismatch on every run, and `--check` exits non-zero while it lasts.

## Manual installation

Prefer doing it yourself:

```sh
sudo pacman -S quickshell niri swaybg ffmpeg imagemagick networkmanager \
  wireplumber playerctl brightnessctl python kitty fish curl \
  ttf-jetbrains-mono-nerd papirus-icon-theme

sudo pacman -S --needed cava pipewire-pulse   # optional

yay -S mpvpaper ttf-rubik                     # AUR
```

`quickshell`, `ttf-jetbrains-mono-nerd`, `cava` and `kitty` live in Artix's `galaxy`, in Arch's `extra`. Only `mpvpaper` and `ttf-rubik` are AUR-only. If `ttf-rubik` won't build, drop `Rubik[wght].ttf` from [Google Fonts](https://github.com/google/fonts/tree/main/ofl/rubik) into `~/.local/share/fonts/rubik/` and run `fc-cache -f`.

Then copy and add the startup line:

```sh
mkdir -p ~/.config/quickshell
cp -r . ~/.config/quickshell/selene
```

```kdl
spawn-sh-at-startup "sh ~/.config/quickshell/selene/run.sh"
```

Enter niri with `dbus-run-session -- niri` on OpenRC (`niri-session` on systemd/dinit). The complete reference config is in `extras/niri/config.kdl`.

## Performance

Idle is around 1% of one core and ~450 MB of RSS with the bar, the frame and the wallpaper running.

The trick is that the bar and the frame are **one full-screen surface**. It's transparent except for the band and the border, and a `Region` mask makes everything outside the band click-through. So there's nothing to line up, nothing to drift apart when you switch workspaces, and nothing extra for the compositor to blend.

The rounded inner corners are four tiny rotated images decoded from an inline SVG: cached, so they cost nothing per frame. The alternatives cost a lot — a `Canvas` or a `Shape` in that spot repaints on every frame (about 19% of a core), and one extra layer surface per corner is another 1% each. That's why the corners are drawn this way.

Hidden windows (launcher, dashboard, Nexus, lock preview) keep their timers off, and animations stop when the panel closes — the music wave in the overview is the obvious one. `Weather` polls every 30 minutes, `Sys` every 1.5 seconds.

## Common problems

| Symptom | Fix |
|---|---|
| Nothing appears in niri | Open a terminal, run `sh ~/.config/quickshell/selene/run.sh`, read the error. |
| `niri-session` says `No systemd or dinit detected` | OpenRC/runit: `dbus-run-session -- niri`. |
| `target not found` while installing | Stale pacman db (normal on fresh Artix): `sudo pacman -Sy`, then rerun `./install.sh`. |
| `qs: command not found` | Install `quickshell`, or build the tarball with `scripts/install-quickshell.sh`. |
| `Quickshell was built against Qt X but the system has Y` | Rebuild it: `scripts/install-quickshell.sh` + `pacman -U`, then restart. Not harmless, it can crash at random. |
| A new kitty still opens bash | `~/.config/kitty/kitty.conf` needs `shell /usr/bin/fish`. Restart kitty (or `pkill -USR1 -x kitty`). |
| Kitty ignores the palette | `kitty.conf` needs `include colors.conf`; reload with `pkill -USR1 -x kitty`. |
| Window borders ignore the palette | `~/.config/niri/config.kdl` needs the `theme.kdl` include; `niri msg action load-config-file`. |
| GTK windows keep old colours | Use Adwaita-dark in `gtk-3.0`/`gtk-4.0` settings and restart the app. |
| Tray icons do nothing when clicked | Tray menus open through `QsMenuAnchor` (Quickshell 0.3.2); `QsMenuHandle.open()` doesn't exist in this version. Check that the installed `Tray.qml` uses the former. |
| An app installed while the shell was running isn't in the launcher | The launcher rescans on every open, Flatpak exports included. Check the `.desktop` isn't `NoDisplay=true`. |
| `An instance of this configuration is already running` | The installer stops the real process (`qs -n -c selene`) before copying. If it sticks: `pkill -f -- "qs.*-c selene"`, start again. |
| `X is not a type` after updating files | Half-written QML cache: `rm -rf ~/.cache/quickshell/qmlcache`, then `sh ~/.config/quickshell/selene/run.sh`. |
| Launcher icons are generic or missing | Papirus-Dark missing, or the GTK platform theme is off. Check `ls /usr/share/icons/Papirus-Dark`; `run.sh` exports `QT_QPA_PLATFORMTHEME=gtk3`. |
| Icons are squares | Install `ttf-jetbrains-mono-nerd`, `fc-cache -f`. |
| Text looks wrong or too wide | Rubik is missing: `ttf-rubik`, or let `deps.sh` fetch it from Google Fonts. |
| Volume keys and `wpctl` do nothing | PipeWire/WirePlumber aren't running. On OpenRC `run.sh` starts them; check `pgrep -a pipewire; pgrep -a wireplumber`. |
| No notifications | Some other daemon has them: `pkill mako; pkill dunst`. |
| No wallpaper | You need `swaybg` (images) or `mpvpaper` + `ffmpeg` (video), and a wallpaper picked in the dashboard. |
| Video wallpaper stays black | `mpvpaper` and `ffmpeg`, and `mpvpaper` is AUR-only. |
| Suspend, reboot, shutdown do nothing | `loginctl`/`elogind` aren't running. |
| `pkexec` says `Not authorized` | No polkit agent answered. The shell has its own (`PolkitPrompt.qml`); check nothing else grabbed the request and look for `selene-polkit` in the log. |
| Changing the time zone does nothing | It runs `scripts/set-timezone.sh` through `pkexec`, needs `/usr/share/zoneinfo` and write access to `/etc/localtime`. Try it by hand: `pkexec sh ~/.config/quickshell/selene/scripts/set-timezone.sh Europe/Madrid`. |
| The dashboard timeline doesn't move | That player doesn't report duration. The timeline goes indeterminate, duration shows `--:--`. |

Still stuck? Run it in the foreground and look at the log:

```sh
qs -c selene
```

## Uninstall

```sh
./uninstall.sh
```

Removes the shell, settings, state, cache, the Nexus entry, the autostart block from `~/.bash_profile` and `~/.zprofile`, and the Selene block from `~/.config/fish/config.fish`. It offers to restore your latest niri config backup.

`--keep-settings` keeps `settings.json`, `--restore-niri` restores without asking, `--yes` asks nothing.

## What's Caelestia's and what isn't

Selene copies the look, not the code. To be clear:

| What | Where it comes from |
|---|---|
| **Code** | Written from scratch in QML. No Caelestia file is included: they have a C++ plugin, `M3Shapes` and their own services; Selene has no C++ at all. |
| **Design, layout, behaviour** | Studied in the [Caelestia repo](https://github.com/caelestia-dots/shell) (bar, dashboard, session column, notification dock, media tab, popouts) and imitated. |
| **Numbers** | Taken from their defaults so the proportions match: 80 px session buttons, 430 px notification sidebar, ~1000×320 media tab, 200 px covers, 56 px card radius, the 16/28/48 radius scale, same spacing. |
| **Assets** | `assets/bongocat.gif` is copied from their repo and is the only byte-for-byte identical file (GPL-3.0). |
| **Lyrics** | The idea (LRCLIB + LRC timestamps) comes from their C++ `Lyrics` service; here it's QML with `curl`. |
| **Palette** | Own `scripts/palette.py` and `scripts/recolour.py`; Caelestia uses matugen. Similar output, not identical. |

If you want the real thing, with the C++ plugin, Material shapes and Hyprland, use [Caelestia](https://github.com/caelestia-dots/shell).

## Credits

- [Caelestia](https://github.com/caelestia-dots/shell), for the design and the bongocat. Not affiliated.
- [niri](https://github.com/YaLTeR/niri) and [Quickshell](https://quickshell.org/), without which none of this exists.

## Licence

GPL-3.0. Caelestia is GPL-3.0 as well and Selene reuses one of its assets (`assets/bongocat.gif`), so the licence stays the same, with attribution in [Credits](#credits).

## How it's built

The internals — how Caelestia's layout maps onto niri, measurements, palette, IPC, implementation notes and what's still missing — are in **[docs/architecture.md](docs/architecture.md)**.
