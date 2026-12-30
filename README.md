<div align="center">

# Lotus Standby — 荷燈待歸

A dark pond-teal theme for [Omarchy Linux](https://omarchy.org/) 4.6, built from a scene of an old garden machine and a paper lantern at dusk. It includes a 4K intro and loop, a standalone [Ghostty](https://ghostty.org/) theme, and a pixel-art [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/lotus-standby)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-CE834B?style=flat-square&labelColor=0D1C24)](https://omarchy.org/)
[![Dark Mode](https://img.shields.io/badge/Mode-Dark%20Pond-F9D295?style=flat-square&labelColor=0D1C24)](#color-palette)
[![WCAG 2.1 AAA](https://img.shields.io/badge/WCAG%202.1-AAA%20text-95D3D2?style=flat-square&labelColor=0D1C24)](#color-palette)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Extra-799ED0?style=flat-square&labelColor=0D1C24)](#ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Pixel%20Art-82A570?style=flat-square&labelColor=0D1C24)](#fastfetch-layout)
[![4K Intro and Loop](https://img.shields.io/badge/Wallpaper-4K%20Intro%20%26%20Loop-E7C679?style=flat-square&labelColor=0D1C24)](#4k-lantern-intro-and-loop)
[![MIT License](https://img.shields.io/badge/License-MIT-8C9B9E?style=flat-square&labelColor=0D1C24)](LICENSE)

</div>

![Lotus Standby on a live Omarchy desktop with Neovim, Fastfetch, and btop](screenshots/desktop-hero.png)

## The light stays on

The Chinese name 荷燈待歸 means that a lotus lantern waits for someone to come home.

An old garden machine kneels in a lotus pond at dusk. Its orange paint is worn, and moss grows on its back. It has no face.

The gardeners left many years ago. Nobody told the machine to stop, so it went into standby. It wakes once each evening. It sets a paper lantern on a small wooden raft and lights it. In Taiwan, people float water lanterns to show lost souls the way. The machine learned this from the gardeners.

It does not know if they are lost. It only knows that the pond gets dark, and that somebody could be looking for the way home. The lantern floats, and the light stays on. The machine holds one hand open above the water. The note in its log is the same every night: light on, nobody yet, try again tomorrow.

## Gallery

| Ghostty, Neovim, ANSI swatches, and btop | Tiled workflow with Omarchy menu and notification |
|---|---|
| ![Ghostty coding workspace](screenshots/ghostty-coding.png) | ![Tiled workflow with Omarchy menu](screenshots/workflow-tiled.png) |

### 4K lantern intro and loop

On login or a theme switch, the 3840x2160 intro (`24 fps`, `8.0 seconds`, no audio, `6.1 MB`) opens on the dark pond with the machine asleep in standby. Its blank head bows low, and both hands rest on its knees. It stays still for more than one second. Then the machine lifts its head and reaches across the water. One fingertip touches the flat dark top rim of the lantern. Warm amber light blooms smoothly through the closed red paper, then the open hand settles above the lantern onto the lit wallpaper.

The intro hands off to a 3840x2160 animated loop (`24 fps`, `8.0 seconds`, no audio, `4.6 MB`). The lantern stays lit while thin ripples expand on the water, the amber reflection shimmers, the lotus leaves sway, and the blank head nods gently. The left side stays calm behind open windows. Wallpaper 2 (`backgrounds/02-lotus-standby-lantern-off.jpeg`) shows the same scene with the lantern off. You can [turn the animated wallpaper off or on](#disable-or-enable-the-animated-wallpaper) with one command.

| 4K lantern intro (plays once) | 4K pond loop (plays continuously) |
|---|---|
| <img src="screenshots/intro-preview.webp" width="400" alt="4K lantern intro preview"> | <img src="screenshots/loop-preview.webp" width="400" alt="4K animated pond loop preview"> |

### Palette card

![Lotus Standby palette card](screenshots/palette.png)

## Disable or enable the animated wallpaper

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a GeForce RTX 2080 Ti desktop, the card drew about 90 W with the loop and about 50 W with the still. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

## Color palette

The windows have the color of the pond, the accent is the paint of the machine, and the cursor is the light of the lantern.

| Part of the scene | UI role | Hex |
|---|---|---|
| Lantern flame | Terminal cursor and active border glow | `#F9D295` |
| Machine paint | Primary accent | `#CE834B` |
| Pond water | Main window canvas | `#13252E` |
| Lotus petal | Magenta | `#DF8DBC` |

Two colors are exact pigments sampled from the picture: the primary accent (`#CE834B`, machine paint) and the terminal cursor (`#F9D295`, lantern flame).

The window canvas (`#13252E`, `OKLCH L=0.253`), red (lantern paper), yellow (lantern light), orange, and brown stay close to the picture. We lighten green (lotus leaves), magenta (lotus petals), and blue (violet bud and dusk sky) from the picture so text stays readable. We tune cyan (`#95D3D2`) and bright cyan (`#ABE8E4`) rather than sample them directly. Both are much lighter versions of the deep pond teal.

Primary text reaches `11.54:1` on the canvas (WCAG 2.1 AAA). Selected text reaches `8.53:1` on its pond-teal selection wash (`1.56:1` against the canvas). All six normal ANSI colors pass WCAG AA (`5.68:1` minimum) with `48.3` degrees of minimum OKLCH hue separation. Top-bar accent (`5.77:1`) and muted labels (`6.04:1`) also pass AA. Under a full Machado 2009 deuteranopia check in linear RGB, ANSI 1 to 6 keep at least `7.80` OKLab distance (`8.05` for red against green).

### Surfaces, text, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Pigment note |
|---|---|---|---|---|---|---|
| `background` | Main terminal and popup canvas | `#13252E` | `oklch(0.253 0.0293 231.2)` | 1.00:1 | 1.10:1 | Close to dusk pond teal |
| `lighter_background` | Cards, modals, and tooltips | `#1B323C` | `oklch(0.303 0.0341 227.7)` | 1.18:1 | 1.30:1 | Mid pond water |
| `dark_background` | Top bar and Chromium frame | `#0D1C24` | `oklch(0.217 0.0259 233.0)` | 1.10:1 | 1.00:1 | Upper dusk sky |
| `darker_background` | Tracks and depressed wells | `#09151B` | `oklch(0.188 0.0211 231.1)` | 1.17:1 | 1.07:1 | Deep pond shadow |
| `selection` | Selected text and menu rows | `#284650` | `oklch(0.375 0.0396 221.3)` | 1.56:1 | 1.72:1 | Horizon pond mist |
| `selection_foreground` | Text on a selection | `#F4EBDB` | `oklch(0.943 0.0234 82.1)` | 13.33:1 | 14.69:1 | Warm lantern ivory |
| `foreground` | Primary body text | `#E2DCCF` | `oklch(0.896 0.0187 86.2)` | 11.54:1 | 12.72:1 | Soft lantern parchment |
| `bright_foreground` | Strong emphasis text | `#EFE8DA` | `oklch(0.933 0.0201 84.6)` | 12.93:1 | 14.25:1 | Bright warm paper |
| `light_foreground` | Secondary text | `#A9B6B8` | `oklch(0.767 0.0148 207.9)` | 7.56:1 | 8.33:1 | Pale dusk mist |
| `muted` | Comments and dim labels | `#8C9B9E` | `oklch(0.679 0.0177 211.1)` | 5.48:1 | 6.04:1 | Distant pond haze |
| `accent` | Focus, links, and active icons | `#CE834B` | `oklch(0.677 0.1172 55.9)` | 5.24:1 | 5.77:1 | Exact machine paint |
| active border, start | Focused window gradient and cursor | `#F9D295` | `oklch(0.883 0.0891 78.4)` | 11.02:1 | 12.15:1 | Exact lantern flame |
| active border, end | Focused window gradient | `#CE834B` | `oklch(0.677 0.1172 55.9)` | 5.24:1 | 5.77:1 | Exact machine paint |
| inactive border | Unfocused windows | `#3C565A` | `oklch(0.434 0.0319 207.9)` | 2.01:1 | 2.21:1 | Far lotus bank teal |

### Terminal colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Pigment note |
|---|---|---|---|---|---|---|
| `0` | Black | `#1B323C` | `oklch(0.303 0.0341 227.7)` | 1.18:1 | 1.30:1 | Mid pond water (`lighter_background`) |
| `1` | Red | `#FE7E5E` | `oklch(0.734 0.1633 35.2)` | 6.28:1 | 6.92:1 | Close to glowing lantern paper |
| `2` | Green | `#82A570` | `oklch(0.682 0.0845 135.3)` | 5.68:1 | 6.26:1 | Lightened lotus leaves |
| `3` | Yellow | `#E7C679` | `oklch(0.838 0.1032 87.0)` | 9.57:1 | 10.55:1 | Close to warm lantern light |
| `4` | Blue | `#799ED0` | `oklch(0.691 0.0847 256.1)` | 5.72:1 | 6.30:1 | Lightened violet bud and dusk sky |
| `5` | Magenta | `#DF8DBC` | `oklch(0.741 0.1152 344.9)` | 6.51:1 | 7.18:1 | Lightened lotus petals |
| `6` | Cyan | `#95D3D2` | `oklch(0.825 0.0631 194.7)` | 9.41:1 | 10.36:1 | Tuned light pond teal (not sampled) |
| `7` | White | `#C9CFCB` | `oklch(0.849 0.0085 157.1)` | 9.96:1 | 10.98:1 | Soft pale mist |
| `8` | Bright black | `#8C9B9E` | `oklch(0.679 0.0177 211.1)` | 5.48:1 | 6.04:1 | Distant pond haze (`muted`) |
| `9` | Bright red | `#FEA286` | `oklch(0.798 0.1169 37.7)` | 8.05:1 | 8.87:1 | Bright lantern coral |
| `10` | Bright green | `#93B685` | `oklch(0.738 0.0785 136.9)` | 6.96:1 | 7.67:1 | Bright lotus leaf |
| `11` | Bright yellow | `#F9DB96` | `oklch(0.901 0.0931 87.0)` | 11.71:1 | 12.91:1 | Bright lantern glow |
| `12` | Bright blue | `#8DAEDD` | `oklch(0.744 0.0774 257.2)` | 6.93:1 | 7.64:1 | Bright dusk sky blue |
| `13` | Bright magenta | `#F4A4CF` | `oklch(0.809 0.1083 346.3)` | 8.30:1 | 9.15:1 | Bright lotus petal |
| `14` | Bright cyan | `#ABE8E4` | `oklch(0.889 0.0619 191.0)` | 11.56:1 | 12.74:1 | Tuned pale pond teal (not sampled) |
| `15` | Bright white | `#EFE8DA` | `oklch(0.933 0.0201 84.6)` | 12.93:1 | 14.25:1 | Bright warm paper (`bright_foreground`) |
| `orange` | Orange | `#DE8F55` | `oklch(0.719 0.1212 55.7)` | 6.13:1 | 6.76:1 | Close to lit machine paint |
| `brown` | Brown | `#B58A68` | `oklch(0.666 0.0708 59.5)` | 5.11:1 | 5.63:1 | Close to wooden lantern raft |

## What this theme includes

This repository contains zero denied executable root files (`*.lua`, `alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`, `vscode.json`) and zero shell or Python scripts. Omarchy 4.6 generates every app config directly from `colors.toml`.

A Marketplace install copies only the core files (`colors.toml`, `backgrounds/`, `backgrounds/intros/`, `backgrounds/loops/`, `preview.png`, `README.md`, and `LICENSE`). Those files render the complete dark theme on their own. Optional Ghostty and Fastfetch data files live in `extras/`, and all helper scripts live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras).

| Path | Content |
|---|---|
| `colors.toml` | Core palette for Omarchy 4.6 |
| `shell.toml` | Omarchy Shell bar, launcher, menu, notification, tooltip, polkit, and lock tokens |
| `btop.theme` | Matching pond teal, lantern amber, and lotus leaf gradients for btop |
| `chromium.theme` | Browser frame RGB (`13,28,36`) matching `dark_background` |
| `backgrounds/01-lotus-standby.jpeg` | 4K wallpaper with the lantern lit, 3840x2160 (4:4:4 JPEG) |
| `backgrounds/02-lotus-standby-lantern-off.jpeg` | 4K wallpaper showing the same scene with the lantern off, 3840x2160 |
| `backgrounds/intros/01-lotus-standby.mp4` | 4K standby wake-up and touch intro, 3840x2160, 24 fps, 8.0 seconds, no audio |
| `backgrounds/loops/01-lotus-standby.mp4` | 4K animated pond loop, 3840x2160, 24 fps, 8.0 seconds, no audio |
| `preview.png` | Desktop hero preview for Omarchy Marketplace |
| `extras/ghostty/lotus-standby` | Standalone Ghostty 16-color theme matching `colors.toml` 1:1 |
| `extras/fastfetch/` | Full and compact lantern-and-hand pixel-art Fastfetch layouts (data only) |
| `screenshots/` | Desktop hero, coding, tiled workflow, intro and loop WebP previews, and palette card |

## Installation

### Omarchy Linux 4.6

Install from the [Omarchy Theme Marketplace](https://themes.omarchy.org/) or paste the full repository URL into **Install > Style > Theme** in the Omarchy menu. You can also run this command in a terminal:

```bash
omarchy theme install https://github.com/hexawulf/omarchy-lotus-standby-theme
```

Or install with the theme installer:

```bash
omarchy-theme-install https://github.com/hexawulf/omarchy-lotus-standby-theme
```

Both commands apply the theme right away. To select it again later, run `omarchy theme set lotus-standby`.

### Extras

Clone the helper scripts repository first. Its scripts download any missing `extras/` files automatically if you installed from the Marketplace.

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
```

### Ghostty theme

This command copies `lotus-standby` to `~/.config/ghostty/themes/` and adds an Omarchy hook that selects it when Lotus Standby is active.

```bash
./ghostty-theme.sh install lotus-standby --dry-run
./ghostty-theme.sh install lotus-standby
```

To use the Ghostty palette without Omarchy, clone this repository and copy the theme file manually:

```bash
git clone https://github.com/hexawulf/omarchy-lotus-standby-theme
mkdir -p ~/.config/ghostty/themes
cp omarchy-lotus-standby-theme/extras/ghostty/lotus-standby ~/.config/ghostty/themes/lotus-standby
```

Then add this line to `~/.config/ghostty/config`:

```ini
theme = lotus-standby
```

### Fastfetch layout

The Fastfetch layout draws the paper lantern on its wooden raft under the open hand of the machine in 36x32 half-block pixel art. It needs a Nerd Font and a terminal with true color.

```bash
./fastfetch-theme.sh install lotus-standby --dry-run
./fastfetch-theme.sh install lotus-standby
```

For smaller terminals or half-screen laptop windows (61 columns by 18 rows), add `--compact`:

```bash
./fastfetch-theme.sh install lotus-standby --compact
```

The script saves your prior layout as `default.jsonc` and restores it when you switch to a theme without a custom layout.

### Animated intro and loop

Omarchy plays `backgrounds/intros/01-lotus-standby.mp4` automatically on login and theme switches, then hands off to `backgrounds/loops/01-lotus-standby.mp4`. You do not need an extra install step.

To replace the lantern intro with a 60 fps camera zoom intro instead, run `render-intro.sh` (requires `ffmpeg`):

```bash
./render-intro.sh lotus-standby --res 3840x2160
```

To disable all Omarchy boot and theme intros, run `omarchy theme bg intro disable`.

### Remove the extras

```bash
./ghostty-theme.sh uninstall lotus-standby
./fastfetch-theme.sh uninstall lotus-standby
```

## Credits and license

Google Veo 3.1 generated the 1080p lantern-waking intro and pond-loop clips from the wallpapers. Local scripts composited them onto the 4K Lanczos wallpapers with optical-flow landing and still-area restoration.

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`) for [Omarchy Linux](https://omarchy.org/), [Ghostty](https://ghostty.org/), and [Fastfetch](https://github.com/fastfetch-cli/fastfetch).

Licensed under the [MIT License](LICENSE).
