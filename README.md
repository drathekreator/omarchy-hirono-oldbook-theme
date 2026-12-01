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

## Font

Hiruko Black Alternate is optional and not required by this theme. Install it
separately, then select it with:

```sh
omarchy font set Hiruko
```

Only redistribute the font with its license and original source information.

## License

Theme files use MIT. Wallpaper rights remain with their respective copyright
holders; verify permission before redistributing or adding new images.
