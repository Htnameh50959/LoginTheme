# LoginTheme

A custom login screen (GDM) for Ubuntu with GNOME 46 and the Yaru theme.

- Your own wallpaper as the background, **blurred and darkened**, with a soft vignette.
- **Frosted-glass** user cards and password field.
- **Red accent** for the selected user, focus rings and buttons.
- Transparent top bar.

It is built on top of the stock Yaru GDM theme. Only the styles in `login.css` are changed,
so everything else looks and works exactly like the normal login screen.

## What you need

- Ubuntu (or another distro) using GDM with the **Yaru** theme, GNOME 46.
- `glib-compile-resources` and `gresource` (package `libglib2.0-bin`).
- Python 3 with Pillow (package `python3-pil`).
- `sudo` rights to install the theme.

```bash
sudo apt install libglib2.0-bin python3-pil
```

## Install

```bash
cd LoginTheme
./build.sh ~/Pictures/my-wallpaper.jpg   # build the theme with your wallpaper
./install.sh                             # install it as GDM's theme (asks for sudo)
```

Log out (or reboot) to see the new login screen.

If you skip `build.sh`, `install.sh` builds the theme first using the wallpaper at
`~/.config/background`.

## Build options

```bash
./build.sh [wallpaper] [blur] [dim]
```

| Option      | Default                | Meaning                                                    |
|-------------|------------------------|------------------------------------------------------------|
| `wallpaper` | `~/.config/background` | Image to use as the background (any size, cropped to 16:9) |
| `blur`      | `10`                   | Blur strength. Higher is more blurred                      |
| `dim`       | `0.62`                 | Brightness, from `0` (black) to `1` (unchanged)            |

Example: a stronger blur and a darker background.

```bash
./build.sh ~/Pictures/beach.jpg 20 0.5 && ./install.sh
```

Change the wallpaper, blur or colours (`login.css`)? Run `./build.sh` and `./install.sh` again.

## Uninstall

```bash
./uninstall.sh
```

This switches GDM back to the stock Yaru theme. Log out to see it.

If the login screen ever looks broken, press **Ctrl+Alt+F3**, log in on the text console, then run:

```bash
cd ~/path/to/LoginTheme && ./uninstall.sh && sudo reboot
```

## Files

| File                            | Purpose                                                          |
|---------------------------------|------------------------------------------------------------------|
| `login.css`                     | The style overrides, appended to Yaru's `gdm.css`                |
| `make_bg.py`                    | Turns a wallpaper into the blurred, dimmed 1920x1080 `login-bg.jpg` |
| `build.sh`                      | Builds `gdm-custom.gresource`                                    |
| `install.sh`                    | Installs the built theme and makes GDM use it                    |
| `uninstall.sh`                  | Switches GDM back to stock Yaru                                  |
| `gdm-custom.gresource`          | The built theme                                                  |
| `backup-gdm-custom.gresource`   | Copy of any previously installed custom theme, made by `install.sh` |
| `work/`                         | Temporary build folder                                           |

## How it works

GNOME Shell's login screen theme is a single `gresource` bundle.

1. `build.sh` extracts every file from Yaru's
   `/usr/share/gnome-shell/theme/Yaru/gnome-shell-theme.gresource` into `work/theme/`.
2. It appends `login.css` to `gdm.css`, and runs `make_bg.py` to create `login-bg.jpg`
   (cover-cropped to 1920x1080, blurred, colour-boosted, dimmed and vignetted).
3. It compiles everything back into `gdm-custom.gresource` with `glib-compile-resources`.
4. `install.sh` copies it to `/usr/share/gnome-shell/theme/gdm-custom.gresource` and points the
   `gdm-theme.gresource` alternative at it with `update-alternatives`.

Because the bundle is rebuilt from the installed Yaru theme, rebuild after a big Ubuntu or GNOME
upgrade so the login screen picks up Yaru's latest changes.
