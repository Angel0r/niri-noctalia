# niri-noctalia

My [Niri](https://niri-wm.github.io/niri/) and [Noctalia](https://docs.noctalia.dev/noctalia/) setup for a Razer Blade running CachyOS. I keep shortcuts and keyboard layouts separate from monitor settings so I can move them between machines without changing the displays.

Niri handles window placement and keyboard shortcuts. Noctalia provides the bar, app launcher, lock screen and media controls. I haven’t tested this configuration on my Ubuntu desktop yet.

[Installation](#installation) · [Shortcuts](#shortcuts) · [Updates and rollback](#updates-and-rollback)

## Shortcuts

**Super** is the Windows key.

| Action | Keys |
| --- | --- |
| Search installed apps | Super + D or Super + Ctrl + Enter |
| Cycle through US English → Swedish → Greek | Super + Space |
| Lock the screen | Super + Alt + L |
| Open the session menu | Super + Shift + Q |

The media and screen brightness keys send commands to Noctalia. On the Razer Blade, hold **Fn** if the top row defaults to function keys.

## Reuse just the keyboard settings

To use **all three layouts**, merge the `layout` and `options` lines from [input.kdl](niri/cfg/input.kdl) into your existing `xkb` block. This keeps your mouse and touchpad settings intact. Run `niri msg keyboard-layouts` in a Niri session to check the result.

To test **app search** while Noctalia v5 is running, try `noctalia msg panel-toggle launcher` in a terminal. If the launcher opens, copy the `Mod+D` binding from [keybinds.kdl](niri/cfg/keybinds.kdl) into your `binds` section, replacing any existing binding for that key.

## Installation

Start with Git, Bash, GNU coreutils, [Niri](https://niri-wm.github.io/niri/Getting-Started.html) and [Noctalia v5](https://docs.noctalia.dev/noctalia/getting-started/installation/). The [includes](https://niri-wm.github.io/niri/Configuration:-Include.html) in [config.kdl](niri/config.kdl) require **Niri 25.11 or newer**.

### 1. Get the files

Copy the HTTPS URL under **Code** on GitHub. From your home directory, type `git clone` followed by a space, paste the URL and press Enter. Run `cd niri-noctalia` or open your existing clone.

### 2. Check the settings for your machine

Review the commands that will run at login and when you press a shortcut.

- In [keybinds.kdl](niri/cfg/keybinds.kdl), check that the terminal shortcut launches an installed app.
- In [autostart.kdl](niri/cfg/autostart.kdl), use a single [Noctalia v5 startup line](https://docs.noctalia.dev/noctalia/getting-started/running-the-shell/). Replace any old `qs -c noctalia` command with `spawn-at-startup "noctalia"`.
- If you already use Niri, run `niri msg outputs` and compare the monitor names, rotations and scales with [display.kdl](niri/cfg/display.kdl). Adjust the copy in the repository before installing.

### 3. Back up and install

**This replaces `~/.config/niri` and `~/.config/noctalia`** and keeps the originals in a new backup folder. It respects `XDG_CONFIG_HOME`. For a smaller change, [copy just the shortcuts](#reuse-just-the-keyboard-settings).

Niri reloads files as they change. Save your work and log out of Niri first. From another desktop or a text console, open the repository directory and run this as your regular user. Both checks must pass before any files move.

```bash
bash -eu -c '
niri validate --config "$PWD/niri/config.kdl"
noctalia config validate "$PWD/noctalia/config.toml"

config=${XDG_CONFIG_HOME:-"$HOME/.config"}
mkdir -p "$config"
backup=$(mktemp -d "$config/niri-noctalia-backup.XXXXXXXX")
echo "Backup directory is $backup"

mkdir "$backup/staged"
cp -a niri noctalia "$backup/staged/"
for app in niri noctalia; do
    if [[ -e "$config/$app" || -L "$config/$app" ]]; then
        mv -T "$config/$app" "$backup/$app"
    fi
    mv -T "$backup/staged/$app" "$config/$app"
done
rmdir "$backup/staged"
'
```

Keep the printed backup path for [rollback](#updates-and-rollback).

### 4. Sign in and verify

Choose **Niri** at login. The Noctalia bar should appear automatically. Press **Super + D** to search for an app and **Super + Space** to switch layouts. Run `niri msg keyboard-layouts` to confirm all three layouts are available.

If the wallpaper points to a file that only exists on another computer, open the [wallpaper picker](https://docs.noctalia.dev/noctalia/ipc/surfaces/) and choose a local image.

```sh
noctalia msg panel-toggle wallpaper
```

If old preferences still appear, check the [Noctalia GUI overrides](https://docs.noctalia.dev/noctalia/configuration/) in `~/.local/state/noctalia/settings.toml`. Those settings take priority over [config.toml](noctalia/config.toml) and stay in place during installation.

## Updates and rollback

To **update**, run `git pull --ff-only` in the clone. Your active settings stay unchanged until you copy the changes you want or repeat step 3 for a full install.

To **roll back**, log out of Niri, then move the new `niri` and `noctalia` folders aside. Move the original folders from the printed backup path back into `~/.config/` (or `$XDG_CONFIG_HOME`). If a folder was missing before installation, skip it. Sign back in to Niri.

## Customize the desktop

Edit [layout.kdl](niri/cfg/layout.kdl) for window spacing, [rules.kdl](niri/cfg/rules.kdl) for app-specific behavior and [animation.kdl](niri/cfg/animation.kdl) for transitions. Keep monitor names, scale and rotation in [display.kdl](niri/cfg/display.kdl).

## Credits and license

Adapted from [CachyOS Niri Noctalia Settings](https://github.com/CachyOS/cachyos-niri-noctalia). Distributed under [GPL-3.0](LICENSE).
