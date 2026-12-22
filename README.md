# niri-noctalia

My [Niri](https://niri-wm.github.io/niri/) and [Noctalia](https://docs.noctalia.dev/noctalia/) setup for a Razer Blade running CachyOS. I keep shortcuts and keyboard layouts separate from monitor settings so I can move them between machines without changing the displays.

Niri handles window placement and keyboard shortcuts. Noctalia provides the bar, app launcher, lock screen and media controls. I haven’t tested this configuration on my Ubuntu desktop yet.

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

## Use the full setup

- **Niri 25.11 or newer** supports the [include directives](https://niri-wm.github.io/niri/Configuration:-Include.html) in [config.kdl](niri/config.kdl). Keep the `cfg/` directory beside it.
- **Noctalia v5** provides the `noctalia` command used by the launcher and media keys. The older Quickshell-based v4 uses different commands.

### Check the files

From the repository root, validate both configurations without applying them.

```sh
niri validate --config "$PWD/niri/config.kdl"
noctalia config validate ./noctalia/config.toml
```

Review [autostart.kdl](niri/cfg/autostart.kdl) and [keybinds.kdl](niri/cfg/keybinds.kdl) for programs you need to install or replace. From a running Niri session, use `niri msg outputs` to check your monitor names before adapting [display.kdl](niri/cfg/display.kdl).

### Install

Back up any existing settings first. On a fresh profile, copy the files to the locations below. On an existing setup, merge only the changes you want.

| Repository | Default destination |
| --- | --- |
| [niri/](niri/) | `~/.config/niri/` |
| [noctalia/config.toml](noctalia/config.toml) | `~/.config/noctalia/config.toml` |

Start a new Niri session to run the startup commands. If Noctalia still shows your previous preferences, check the [GUI overrides](https://docs.noctalia.dev/noctalia/configuration/) in `~/.local/state/noctalia/settings.toml`.

After a `git pull`, review the changes in the checkout and copy the ones you want into your active configuration.

## Customize the desktop

Edit [layout.kdl](niri/cfg/layout.kdl) for window spacing, [rules.kdl](niri/cfg/rules.kdl) for app-specific behavior and [animation.kdl](niri/cfg/animation.kdl) for transitions. Keep monitor names, scale and rotation in [display.kdl](niri/cfg/display.kdl).

## Credits and license

Adapted from [CachyOS Niri Noctalia Settings](https://github.com/CachyOS/cachyos-niri-noctalia). Distributed under [GPL-3.0](LICENSE).
