# linux-dotfiles

A cozy, soft Arch Linux + Hyprland rice. Every color comes from the wallpaper.
Managed with [GNU Stow](https://www.gnu.org/software/stow/).

| | |
|---|---|
| Compositor | Hyprland 0.56 (Lua config), uwsm session |
| Shell UI | Quickshell: auto-hiding bar, notifications |
| Launcher | rofi 2.0 |
| Terminal | from the shared [dotfiles](https://github.com/m-queszel/dotfiles) repo: kitty, zsh, tmux, nvim, starship (colors from matugen), animated pixel prompt + starlit strip, armillary-sphere title screen with programming quotes (`quotes-update`); recolors live on wallpaper change (`pixel-art-refresh`); `ls` and completion colors from the theme (`ls-colors` template) |
| Theming | matugen from the wallpaper (awww): Hyprland, apps, GTK, Qt, lock screen |
| Lock / idle | hyprlock, hypridle (lock 15 min, screen off 16 min) |
| Media drawer | Spotify (spotify-player) and Discord (discordo) in a glass drawer on the right edge (optional, see below) |

## Install

On a fresh Arch install (with a user that has sudo):

```bash
sudo pacman -S --needed git
git clone https://github.com/m-queszel/dotfiles.git ~/dotfiles
git clone https://github.com/m-queszel/linux-dotfiles.git ~/linux-dotfiles
~/linux-dotfiles/install.sh   # packages, NVIDIA driver, discordo, ly, zsh, links, colors, services
reboot
```

This repo holds the Linux desktop. The terminal side (kitty, zsh, tmux, nvim, Claude) lives in the
cross-platform `dotfiles` repo, which `install.sh` sets up from `~/dotfiles`.

`install.sh` is safe to re-run. Packages live in `packages.txt`; add new ones there.
After rebooting, log in through ly, put images in `~/Pictures/Wallpapers` and press SUPER+W.

## Media drawer

Spotify and Discord run as terminal apps in a drawer on the right screen edge. `install.sh` installs
spotify-player and builds discordo from a pinned, reviewed commit (`discordo/PKGBUILD`).

**Spotify** needs Premium. The first SUPER+S opens your browser once to approve the login.
Playlists can hang on "Loading" because the built-in app ID is shared by every user and runs out of
quota. Give it your own (free, 3 minutes):

1. At <https://developer.spotify.com/dashboard>, create an app with the redirect URI
   `http://127.0.0.1:8989/login` and the Web API ticked.
2. Copy its Client ID (not the secret) into a file only you can read:
   `printf '%s\n' YOUR_CLIENT_ID > ~/.config/spotify-player/client_id && chmod 600 ~/.config/spotify-player/client_id`
3. Quit Spotify with `q`, press SUPER+S and approve once more.

**Discord**: SUPER+D, pick the QR tab and scan it with the Discord phone app. To stay logged in
across restarts it uses gnome-keyring, which ly unlocks with your login password. Third-party clients break Discord's
terms of service, so there is a small risk of an account ban.

**Logins stay on your machine.** Nothing here stores a credential in the repo: Spotify keeps its tokens
in `~/.cache/spotify-player/`, Discord keeps its token in your keyring, and the Spotify Client ID file
is git-ignored.

**Mouse:** hover the right edge and click a tab. Right-click inside an app for its menu (play, next,
lyrics, search / join voice, mute, deafen, copy, paste). Shift+drag selects text. In Discord,
double-click a voice channel to join or leave it; `v`, Alt+V and Alt+D do the same from the keyboard.

## Keys

| Key | Action |
|---|---|
| SUPER (hold) | Show the bar · SUPER+SHIFT+B pins it |
| SUPER+T / B / E | Terminal / browser / files |
| SUPER+Space | Launcher |
| SUPER+W | Wallpaper picker (re-themes everything) |
| SUPER+Q | Close window · SUPER+V float |
| SUPER+1…0 | Workspace · +SHIFT moves the window |
| SUPER+S / D | Spotify / Discord drawer · same key again, Esc or a click outside closes it |
| SUPER+` | Scratchpad · +SHIFT moves the window |
| SUPER+L | Lock · SUPER+SHIFT+M log out |

## Layout

Each top-level directory holds one app's files and is linked into place with GNU Stow by `./link`:
`rofi/config.rasi` → `~/.config/rofi/config.rasi`. The exceptions are `home/` → `~` (`dot-` becomes `.`),
`bin/` → `~/.local/bin`, `systemd/` → `~/.config/systemd/user` and `thunar/` → `~/.config/Thunar`.
Files are linked one by one, so generated files never land in the repo.

```bash
./link hypr            # relink after adding a file (it isn't live until then)
./link --check         # what isn't linked yet
./link --unlink hypr   # remove the links
```

Colors: `wallpaper <image>` (or `--pick`, `--random`, `--light`, `--dark`) sets the image and
runs matugen, which renders `matugen/templates/*` into each app's config.
Generated files are not tracked; add a template instead of hardcoding a color.

## Development

`.githooks/pre-commit` runs on commit (`.githooks/pre-commit --all` for the whole repo):
link check, Hyprland `--verify-config`, stylua, shellcheck, `zsh -n`, Python compile,
rofi theme parse, qmllint + qmlformat, and lua-language-server (`--all` only).

```bash
sudo pacman -S --needed stylua shellcheck lua-language-server qt6-declarative
```
