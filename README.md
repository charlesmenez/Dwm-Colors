## Dwm-Colors

A small shell script that lets you pick a wallpaper with dmenu and instantly theme your X session (and dwm) using pywal. It:

- Lists images from a configurable directory via dmenu
- Applies the selected wallpaper and generates a color scheme with pywal
- Ensures your Xresources references pywal’s colors and merges it with xrdb
- Optionally updates wal-telegram themes
- Restarts dwm to reload colors if it’s running

Note: The script file is named `dwm-colors` and resides at the project root.

## Features

- dmenu-driven wallpaper chooser
- Image formats: png, jpg, jpeg, bmp, webp
- Configurable via environment variables (no edits required)
- Xresources include for pywal’s colors and `xrdb -merge`
- Optional wal-telegram theme update
- Auto-restart for dwm (if running) to pick up new colors

## Requirements

- POSIX sh
- dmenu (or a compatible dmenu implementation; configurable)
- pywal (`wal`)
- xrdb (to merge Xresources)
- Core tools: find, sort, grep, pgrep/pkill, printf (typically present by default)
- Optional: wal-telegram (if installed, the script updates its theme)
- Intended WM: dwm (the script will restart it if running)

Example packages:

- Arch: `pacman -S dmenu pywal xorg-xrdb` (wal-telegram available from AUR)
- Debian/Ubuntu: `apt install dmenu python3-pywal x11-xserver-utils` (xrdb)

## Installation

Local (recommended for single user):

```sh
# from the repository root
install -Dm755 ./dwm-colors "$HOME/.local/bin/dwm-colors"
```

System-wide (requires root):

```sh
sudo install -m755 ./dwm-colors /usr/local/bin/dwm-colors
```

Ensure `~/.local/bin` is in your PATH if installing locally.

## Configuration

The script is configurable via environment variables. All have sane defaults.

- `WALLPAPER_DIR` (default: `$HOME/Wallpapers`)
  - Directory to scan for images. Only files in this directory (not subdirs) are listed.
- `DMENU_CMD` (default: `dmenu`)
  - Command to use for the menu (e.g., `bemenu`, `fuzzel` wrapper, etc.). Must read stdin, print selection on stdout.
- `DMENU_OPTS` (default: `-i -l 30 -p 'Choose your Wallpaper:'`)
  - Options passed to the menu command.

The script ensures your `~/.Xresources` references pywal’s colors include:

```
#include "$HOME/.cache/wal/colors.Xresources"
```

It then merges `~/.Xresources` into the X server using `xrdb -merge`.

## Usage

1. Put your wallpapers in `~/Wallpapers` (or update `WALLPAPER_DIR`).
2. Run the script:

```sh
dwm-colors
```

3. Choose a wallpaper from the dmenu list. Press Escape to cancel (no changes applied).
4. On selection, the script will:
   - Run `wal -i <selected_image>` to set the wallpaper and generate colors
   - Ensure `~/.Xresources` includes pywal’s colors and merge it with `xrdb`
   - If `wal-telegram` is available, update the Telegram theme
   - If `dwm` is running, restart it so colors reload

### Examples

- Pick from a custom directory:

```sh
WALLPAPER_DIR="$HOME/Pictures/Wallpapers" dwm-colors
```

- Use different dmenu options (case-insensitive, 20 lines):

```sh
DMENU_OPTS="-i -l 20" dwm-colors
```

- Use an alternative menu command:

```sh
DMENU_CMD=bemenu DMENU_OPTS="-i -l 20" dwm-colors
```

## Keybinding in dwm

Add a keybinding that spawns `dwm-colors` like any other program you bind in dwm. For example, in your `config.h` spawn array, add a command to run `dwm-colors` and recompile dwm.

## Troubleshooting

- Error: `dmenu is not installed or not in PATH`
  - Install `dmenu` (or set `DMENU_CMD` to an alternative that behaves like dmenu) and ensure it’s in PATH.
- Error: `pywal (wal) is not installed`
  - Install `pywal` (`wal` must be in PATH).
- Error: `Wallpaper directory not found: <path>`
  - Point `WALLPAPER_DIR` to an existing directory with images.
- Nothing happens after running
  - Pressing Escape in dmenu cancels the selection. Run again and pick an entry.
- Dwm quits and doesn’t come back
  - The script restarts dwm by sending it a SIGTERM (`pkill -x dwm`). Ensure your session (e.g., `.xinitrc` loop) respawns dwm, or remove/modify that part of the script if you launch dwm through a display manager that does not restart it.

## Caveats and notes

- Important: Xresources handling
  - The current implementation creates or updates `~/.Xresources` to include pywal’s colors. The intended behavior is non-destructive, but if you maintain custom content in `~/.Xresources`, back it up first and review the script before running. Consider managing pywal includes in your own Xresources if you want full control.
- Session management
  - Restarting dwm is done by killing it. Ensure your setup will respawn dwm (typical when launching via a loop in `.xinitrc`). Otherwise you may be returned to your login manager.
- Image list scope
  - Only files directly under `WALLPAPER_DIR` are listed (no recursion). Supported extensions: `png`, `jpg`, `jpeg`, `bmp`, `webp` (case-insensitive).

## License

GPL-3.0-only. See [LICENSE](./LICENSE).

## Acknowledgments

- [pywal](https://github.com/dylanaraps/pywal)
- [dwm](https://dwm.suckless.org/)
- [wal-telegram](https://github.com/dylanaraps/wal-telegram)