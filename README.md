# Hirono Oldbook

Warm old-book brown theme for Omarchy, inspired by Hirono collectible figures,
sepia scrapbook paper, aged photographs, and antique jewelry.

## Install

```sh
omarchy theme install https://github.com/drathekreator/omarchy-hirono-oldbook-theme.git
omarchy theme set hirono-oldbook
```

After install, Omarchy discovers every supported image in `backgrounds/` and
makes it available through background cycling:

```sh
omarchy theme bg next
```

## Add or replace wallpapers

Theme wallpapers live here:

```text
~/.config/omarchy/themes/hirono-oldbook/backgrounds/
```

Add any `.jpg`, `.jpeg`, `.png`, `.webp`, or `.gif` file to that folder. Remove
or replace files whenever you want. Then refresh the theme:

```sh
omarchy theme set hirono-oldbook
omarchy theme bg next
```

For personal wallpapers that should survive theme updates, use Omarchy's user
background folder instead:

```text
~/.config/omarchy/backgrounds/hirono-oldbook/
```

Put extra images there, then run `omarchy theme bg next`. User wallpapers stay
separate from this repository, so users can freely build their own rotation.

## Included

- Old-book brown accent and warm sepia palette
- Three Hirono-inspired wallpapers
- 16:9 theme preview
- No scripts or application-specific config required

## Wallpaper modes

Default mode is static: Omarchy keeps the selected background.

Dynamic rotation every 15 minutes is optional:

```sh
mkdir -p ~/.config/systemd/user ~/.config/omarchy/themes/hirono-oldbook
cp systemd/omarchy-hirono-wallpaper.service ~/.config/systemd/user/
cp scripts/hirono-wallpaper ~/.config/omarchy/themes/hirono-oldbook/
chmod +x ~/.config/omarchy/themes/hirono-oldbook/hirono-wallpaper
systemctl --user daemon-reload
systemctl --user enable --now omarchy-hirono-wallpaper.service
```

Shortcuts and commands:

```sh
# Dynamic rotation: random image every 15 minutes
~/.config/omarchy/themes/hirono-oldbook/hirono-wallpaper dynamic

# Change interval persistently; add this under [Service] with desired seconds
systemctl --user edit omarchy-hirono-wallpaper.service
# Environment=HIRONO_WALLPAPER_INTERVAL=300
systemctl --user daemon-reload
systemctl --user restart omarchy-hirono-wallpaper.service

# Static wallpaper
~/.config/omarchy/themes/hirono-oldbook/hirono-wallpaper static /path/to/image.jpg

# Next wallpaper
~/.config/omarchy/themes/hirono-oldbook/hirono-wallpaper next

# Choose wallpaper through Omarchy menu
~/.config/omarchy/themes/hirono-oldbook/hirono-wallpaper menu
# Or use Omarchy menu: Super + Alt + Space → Background

# Stop dynamic rotation; selected wallpaper remains visible
~/.config/omarchy/themes/hirono-oldbook/hirono-wallpaper stop
```

Dynamic mode scans both `backgrounds/` in this repo and:

```text
~/.config/omarchy/backgrounds/hirono-oldbook/
```

Add, remove, or replace supported image files there. Do not run this service
alongside another wallpaper rotator such as `auto-wall`; one rotator must own
wallpaper changes.

## Font

Hiruko Black Alternate is optional and not required by this theme. Install it
separately, then select it with:

```sh
omarchy font set Hiruko
```

Only redistribute the font with its license and original source information.

## Wallpaper source and license

Included wallpaper backgrounds were sourced from Pinterest for personal
customization and theme development. Pinterest is a discovery platform, not the
copyright owner. Rights remain with each original creator or copyright holder.

Before redistributing this repository publicly, verify each image's original
source and permission. Replace or remove any image without redistribution
permission. User-added wallpapers are the user's responsibility.

Theme code, scripts, and configuration use MIT. This license does not cover
wallpaper images or third-party artwork.
