# Windowing keyboard shortcuts (GNOME)

Turns vanilla GNOME/Ubuntu into a keyboard-driven windowing environment
*without* switching to a tiling WM. Run by hand (like `macos/defaults.sh`),
not by `./install`.

Design goals:

1. **Build on what you know** — Super+Left/Right keep working.
2. **Noob-friendly** — no config-file rabbit holes; one script + one extension.
3. **Mac parity baked in** — every binding maps to your existing BetterTouchTool
   setup (`macos/Reilly.bttpreset`), so both OSes stay in sync.
4. **Gradual** — if you outgrow this, the scheme is a subset of i3/Sway/Hyprland,
   so muscle memory transfers.

---

## The keybinding scheme

| Action                       | Shortcut                  | Where it comes from        |
|------------------------------|---------------------------|----------------------------|
| Snap to left / right half    | `Super+←` / `Super+→`     | Tiling Assistant           |
| Snap to top / bottom half    | `Super+↑` / `Super+↓`     | Tiling Assistant (chaining)|
| Snap to a quarter (corner)   | chain two arrow presses   | Tiling Assistant           |
| Maximize / restore           | `Super+↑` from floating / `Super+↓` from maximized | Tiling Assistant |
| Untile (back to floating)    | same direction again, or opposite direction | Tiling Assistant |
| Switch workspace             | `Super+PgUp` / `Super+PgDn` | GNOME default / script |
| Move window to workspace     | `Super+Shift+PgUp` / `Super+Shift+PgDn` | GNOME default / script |
| Move window to monitor       | `Super+Shift+←/→/↑/↓`     | script (added)             |
| Move window to next monitor  | `Super+D`                 | script (extension)         |
| Cycle windows                | `Alt+Tab`                 | GNOME default              |
| Activities / app launcher    | `Super`                   | GNOME default              |
| Fullscreen                   | `Super+F` (i.e. `Caps+F`) | script (added) + keyd      |

Held Caps Lock sends Super/Meta (see the keyd setup below), so most of the
table works from either key. **Except Caps+arrows, Caps+Z and Caps+D:** those
now send Ctrl+Alt+Shift+Super ("Hyper") for niri's window-placement binds, so
under GNOME they don't reach Tiling Assistant. Use the real Super key for
those, or bind the Hyper chords in GNOME too.

### How arrow chaining works

Tiling Assistant runs in **dynamic mode** (`dynamic-keybinding-behavior=2`,
set by the script). The mental model:

> **Super+arrows tile toward that direction. If you're already on that side,
> it shrinks toward that corner. Press the same direction again — or the
> opposite direction — to untile back to floating.**

A tour that hits all four quarters (try it on any window):

1. `Super+←` → left half
2. `Super+↑` → top-left quarter
3. `Super+↓` → left half (expands back down)
4. `Super+↓` → bottom-left quarter
5. `Super+→` → bottom half (expands across)
6. `Super+→` → bottom-right quarter
7. `Super+↑` → right half (expands up)
8. `Super+→` → untile (floating)

Untile cheatsheet: from a **half**, press the same or opposite direction; from
**maximized**, press `Super+↓`; from a **quarter**, any arrow first expands to a
half (then untile from there).

> The script unbinds TA's `restore-window` and puts `Super+Down` on
> `tile-bottom-half`. It also removes `Super+Down` from GNOME's `unmaximize`,
> keeping `Alt+F5`. TA only disables GNOME's conflicting shortcut when its
> own `restore-window` uses `Super+Down`, so both changes are needed for
> downward chaining.

---

## Apply it

```sh
~/dotfiles/linux/gnome-windowing.sh
```

The script only **adds** bindings GNOME doesn't ship by default (monitor moves)
and makes the workspace-up/down bindings deterministic across Ubuntu versions.
It backs up your current `org.gnome.desktop.wm.keybindings` to
`~/.local/share/gnome-windowing-backup-*.txt` first, and skips any key that
doesn't exist on your GNOME version (so it won't error on older/newer releases).

Verify after running:

```sh
gsettings get org.gnome.desktop.wm.keybindings move-to-monitor-left
# expect: ['<Super><Shift>Left']
```

---

## Install the Tiling Assistant extension

**Ubuntu 24.04+ already ships it** as a system extension (`tiling-assistant@ubuntu.com`,
a repackaging of upstream `tiling-assistant@leleat`). Check with:

```sh
gnome-extensions info tiling-assistant@ubuntu.com
```

If `State: ACTIVE`, you're done — the script enables it and configures gaps
automatically. Skip to [Tuning](#tuning-tiling-assistant) below.

If it's *not* installed (other distros, or you want upstream), use Extension
Manager:

1. Install it:
   ```sh
   flatpak install flathub com.mattjakeman.ExtensionManager
   ```
   (or `apt install gnome-shell-extension-manager` on Ubuntu.)
2. Open it → search **"Tiling Assistant"** → Install → toggle On.
3. Re-run the script to enable + configure it.

### Tuning Tiling Assistant

The script sets these defaults (all reversible via Extension Manager's GUI or
`gsettings`):

| Setting                       | Value  | Effect                                   |
|-------------------------------|--------|------------------------------------------|
| `window-gap`                  | 4      | gap between tiled windows                |
| `screen-left-gap`, `screen-right-gap` | 0 | no margin at left/right screen edges   |
| `screen-top-gap`, `screen-bottom-gap` | 0 | quarters align with the top/bottom edges used by left/right halves |
| `maximize-with-gap`           | true   | maximized windows keep the configured screen margins |
| `enable-tiling-popup`         | false  | Snap Assist popup disabled (it steals focus from arrow chaining) |
| `dynamic-keybinding-behavior` | 2      | "Tiling state" mode — arrows chain halves↔quarters↔untile |
| `tile-bottom-half`            | `Super+↓` | makes Down participate in chaining (default is numpad-only) |
| `restore-window`              | unbound | frees `Super+↓` for chaining; untile via same/opposite direction |

> **Gaps are multiplied by the monitor scale factor.** Tiling Assistant v54
> (Ubuntu 26 / GNOME 50) scales every gap by `display.get_monitor_scale()`;
> older versions used the value raw. On a 2x HiDPI display a setting of `4`
> renders as 8 actual px. If your gaps suddenly doubled after an Ubuntu
> upgrade, this is why — halve them.

Top/bottom screen margins are zero because GNOME 50's vertical maximization
ignores them for left/right halves, while quarters honor them
([upstream issue](https://github.com/ubuntu/Tiling-Assistant/issues/448)).
Setting both to zero removes the extra space above top quarters and below
bottom quarters. Left/right screen margins are also zero so snapped windows
reach the sides of the display. The gap between tiled windows stays at `4` × monitor scale;
panels still reserve their normal work-area space.

Other handy keys to explore (GUI: Extension Manager → Tiling Assistant → gear):

- `dynamic-keybinding-behavior` `3` (TILING_STATE_WINDOWS) — same as `2` but
  `Super+↓` *minimizes* when pressed at the bottom state (Windows-11 style).
  Try it if you want minimize-on-bottom.
- `tilegroups-in-app-switcher` — group tiled windows together in Alt+Tab.
- `favorite-layouts` / `activate-layout0..19` — save and trigger named layouts
  with a shortcut (advanced; closest thing to a tiling WM's named workspaces).

---

## Move to next monitor (`Super+D`)

GNOME's `move-to-monitor-left/right/up/down` are directional — they move
toward a compass direction, and do nothing if there's no monitor that way.
There's no built-in "cycle to next monitor" that wraps around.

This repo includes a tiny GNOME Shell extension
(`linux/move-to-next-monitor@rgwood/`) that does exactly that: `Super+D`
moves the focused window to the next monitor, wrapping from the last back
to the first. The script installs and enables it automatically.

> GNOME Shell on Wayland only discovers new extensions at login. If this is
> a fresh install, **log out and back in** before `Super+D` will work.

The script also clears `Super+D` from GNOME's `show-desktop` binding (which
defaults to `Super+D`) to avoid the conflict.

---

## Caps Lock as Super (keyd): tap = Esc, hold = Super

The whole point of this scheme is Super+arrows for tiling, but reaching for
the actual `Super` key while typing is awkward. The fix: remap Caps Lock so a
**tap** sends `Esc` (the classic vim remap) and a **hold** sends `Super`. Then
`Caps+arrows` drives Tiling Assistant and `Caps+F` toggles fullscreen, all
without moving your hand off home row.

This needs [`keyd`](https://github.com/rvaiya/keyd), a system-level key
remapper (works underneath GNOME/X11/Wayland, unlike GNOME's own xkb options
which can't do tap-vs-hold). The `gnome-windowing.sh` script above installs
and configures it; here's what it does, spelled out:

```sh
# Ubuntu 25.10+ has keyd in universe; older releases need the PPA backport.
sudo apt-get install -y keyd || {
  sudo add-apt-repository -y ppa:keyd-team/ppa
  sudo apt-get update && sudo apt-get install -y keyd
}
```

> Two traps here, both of which I hit:
>
> - **The PPA has no build for every Ubuntu release.** Adding it on one it
>   doesn't cover (e.g. 26.04 "resolute") leaves a source that 404s, and that
>   breaks *every* subsequent `apt update` on the machine, not just this
>   script. Prefer the distro archive; if you already added the dead PPA:
>   `sudo rm /etc/apt/sources.list.d/keyd-team-ubuntu-ppa-*.sources`
> - **The binary is installed as `keyd.rvaiya`**, not `keyd` (the plain name
>   clashes with an unrelated package). So `command -v keyd` says "not
>   installed" on a machine that has it perfectly working — which is exactly
>   how the script ended up re-running the install and hitting the trap above.
>   The systemd unit is still `keyd.service`; only the CLI is renamed. To list
>   valid key names: `keyd.rvaiya list-keys`.

Then it copies the three files in [`linux/keyd/`](keyd/) to `/etc/keyd/`:

- **`common`**: the actual bindings (Caps tap/hold, F1/F13 → F24 for
  push-to-talk, right Alt → Menu). No `.conf` extension, so keyd only uses it
  through `include common`. It ends with a `[hyper:M]` layer: held Caps is
  Super, except arrows/Z/D send Ctrl+Alt+Shift+Super so niri can give "Caps +
  key" its own window-placement binds (bottom of `linux/niri/config.kdl`).
  Because of that trailing section, `include common` must be the last line
  of `[main]`. After that comes an `[option:A]` layer: the key in the Mac
  Option position is plain Alt, except a handful of Option+key combos (e,
  grave, i, u, n, c, q, backslash, minus) send AltGr+key, which niri's `us(mac)` xkb layout turns into macOS-style accent
  dead keys (Option+e then e = é). It's bound with `overload(option, noop)`
  so a lone tap doesn't open app menu bars.
- **`default.conf`**: `[ids] *` (every keyboard, minus ydotool's virtual one
  and the foot pedal), then `include common`.
- **`framework.conf`**: matches only keyboards with a PC-style bottom row:
  the Framework's built-in keyboard (`0001:0001`, "AT Translated Set 2
  keyboard") and the Logitech ERGO K860 in PC mode (`046d:4088`). Includes
  `common` and swaps Super and left Alt. An explicit id beats the wildcard,
  so these keyboards get this file instead of `default.conf`.

### Why swap Super and Alt on the laptop (and the K860)?

The Framework's bottom row is PC-style: Ctrl, Fn, **Super, Alt**, Space. So is
the Logitech ERGO K860's in PC mode (hold Fn+P for 3 seconds). On a Mac the
key next to the space bar is Cmd, which Linux sees as Super. On niri, where
Super is `Mod` for nearly everything, having that key in a different place on
each keyboard is maddening. So both keyboards get this:

```
[main]
leftalt = layer(meta)
leftmeta = layer(alt)
include common
```

> **Don't use `[aliases]` for this.** keyd's manual suggests
> `leftalt = leftmeta` under `[aliases]` for transposed modifiers, and I tried
> that first. In keyd 2.5 it makes the key *tap* Super the instant it goes
> down (`leftmeta down/up` before the next key arrives), so a lone tap looks
> fine in `keyd monitor` but every Super+key combo silently fails.
> `layer(meta)` holds the modifier for as long as the key is held, the same
> way keyd's default bindings for the real modifier keys work.

> Doing this with xkb's `altwin:swap_alt_win` instead would swap *every*
> keyboard at once, including any keyboard that's already Mac-style.

> The K860 used to sit in Mac mode (Fn+O), which puts Cmd next to the space
> bar with no keyd help. But Mac mode also turns some keys into Mac shortcuts:
> Print Screen sends Super+Shift+3, which niri reads as "move column to
> workspace 3". PC mode plus the swap avoids that.

> The `-2333:6666` and `-29ea:0100` lines matter if you use voice dictation
> ([dictation.md](dictation.md)): `[ids] *` makes keyd grab *every* keyboard,
> including ydotool's virtual one, and it can swallow the injected keystrokes.
> The `f1 = f24` and `f13 = f24` lines let handy-ptt.py do push-to-talk on
> F1. Keep them even if you don't dictate — they cost nothing.
>
> `rightalt = compose` is unrelated to dictation: it turns the otherwise
> useless right Alt into a Menu key. It used to be `rightalt = f24`, a third
> push-to-talk trigger, but F1 and the foot pedal cover that fine.

And enables/starts the service:

```sh
sudo systemctl enable --now keyd
sudo systemctl restart keyd
```

> **Why `restart` and not just `enable --now`?** On a fresh install, keyd can
> come up before its config or the input devices have settled, and it'll
> silently ignore every keyboard — no error, it just doesn't work. Restarting
> once everything's actually up fixes it. If Caps Lock isn't doing anything
> after a fresh install, this is the first thing to try:
> `sudo systemctl restart keyd`.

Then bind fullscreen to Super+F, so Caps+F reaches it too:

```sh
gsettings set org.gnome.desktop.wm.keybindings toggle-fullscreen "['<Super>f']"
```

Finally, clear the old GNOME xkb `caps:escape` option if you'd set it before —
it's redundant (and can conflict) once keyd owns Caps Lock:

```sh
gsettings set org.gnome.desktop.input-sources xkb-options "[]"
```

### If Caps Lock ever gets stuck / stops working

keyd has a **panic sequence** built in: press `Backspace+Escape+Enter`
together and it kills the daemon immediately, releasing all keys back to
normal. Useful if a bad config locks up your keyboard. After that, fix
`/etc/keyd/default.conf` and `sudo systemctl restart keyd`.

### Test it

```sh
# tap Caps -> should act as Esc
# hold Caps + Left -> window should snap left (same as Super+Left)
# hold Caps + F -> fullscreen toggle
```

---

## Optional: numbered workspaces (Super+1..9)

GNOME doesn't bind `Super+1..9` to workspaces by default, and Ubuntu's dock
*does* use `Super+1..9` to launch pinned apps — so this is optional and trades
dock-launch shortcuts for i3-style workspace jumping. Only do this if you don't
use the dock's number shortcuts.

```sh
gsettings set org.gnome.shell.extensions.dash-to-dock hot-keys false

for i in 1 2 3 4 5 6 7 8 9; do
  gsettings set org.gnome.desktop.wm.keybindings "switch-to-workspace-$i" "['<Super>$i']"
  gsettings set org.gnome.desktop.wm.keybindings "move-to-workspace-$i"    "['<Super><Shift>$i']"
done
```

> On **dash-to-panel** (instead of the dock): the gsettings line above may not
> cover it. Open *Dash to Panel Settings → Behavior → Hotkeys for window
> activation* and turn that off too, or the panel will still grab `Super+1..9`.

---

## Mac parity (BetterTouchTool)

You already use BetterTouchTool — `macos/Reilly.bttpreset` has snap areas
enabled (`cornerSnap`, `snapTopLeft`, `snapBottomRight`, half-edge snapping).
That covers *drag-to-edge* snapping. For **keyboard parity** with the Linux
scheme above, add these as keyboard-shortcut triggers in BTT
(Configuration → add trigger → Keyboard Shortcut → assign the Window action):

| Linux                    | Mac shortcut (suggested) | BTT action                          |
|--------------------------|--------------------------|-------------------------------------|
| `Super+←/→` half         | `⌃⌥←` / `⌃⌥→`            | Window: Move to Left/Right Half     |
| `Super+↑` maximize       | `⌃⌥↑`                    | Window: Maximize                    |
| `Super+↓` restore        | `⌃⌥↓`                    | Window: Restore (Undo last move)    |
| `Super+↑/↓` top/bottom half | `⌃⌘↑` / `⌃⌘↓`         | Window: Move to Top/Bottom Half     |
| Quarter (via chaining)   | `⌃⌥` + drag, or set `⌃⌥⌘↑/↓←/→` to the four quarter actions | Window: Move to Top-Left/Top-Right/Bottom-Left/Bottom-Right Quarter |
| `Super+Shift+←/→` monitor | `⌃⌥⌘←` / `⌃⌥⌘→`        | Window: Move to Next/Previous Monitor |
| `Super+PgUp/PgDn` workspace | `⌃←` / `⌃→`           | (macOS Spaces default — no BTT needed) |
| `Super+Shift+PgUp/PgDn` move-to-workspace | `⌃⌘←` / `⌃⌘→` | Move window to Next/Previous Space (BTT action) |

Notes:

- `⌃⌥` (Ctrl+Option) matches Rectangle's defaults, so if you ever run Rectangle
  alongside BTT the keys stay familiar. Pick whatever modifier you prefer —
  just keep it consistent across the table.
- BTT can't fully replicate GNOME's *arrow chaining* (quarter via two presses);
  instead bind four distinct quarter shortcuts (`⌃⌥⌘↑/↓/←/→` or similar). The
  drag-to-edge snap areas you already have are the ergonomic alternative.
- Export updated presets back to `macos/Reilly.bttpreset` so this stays in git.

### Alternatives (if you ever move off BTT)

- **Rectangle** — free, just the snap shortcuts, 5-minute setup.
- **Hammerspoon** — free, Lua-scripted; closest to a config-file parity with
  this repo.
- **Aerospace** — free, full i3-style tiling on macOS; pick this if you
  graduate to real tiling on *both* OSes.

---

## Graduation path (if you outgrow GNOME)

If you find yourself wanting auto-tiling, keyboard-driven layout, and a text
config, the natural next step on Linux is **Sway** (Wayland, i3-compatible) or
**Hyprland** (Wayland, animated). The scheme above is a strict subset of their
defaults, so nothing is wasted. On macOS the matching move is **Aerospace** or
**yabai** (yabai needs SIP partially disabled for full features).

---

## Troubleshooting

- **A binding didn't apply** → check it exists and its current value:
  ```sh
  gsettings list-recursively org.gnome.desktop.wm.keybindings | grep -i monitor
  ```
- **Super+Left/Right stopped snapping** → ensure Tiling Assistant is on and the
  GNOME defaults are intact: `gsettings get org.gnome.desktop.wm.keybindings toggle-tiled-left`
  should be `['<Super>left']`.
- **Maximized windows have a big border** → re-run the script to reset all
  screen-edge gaps to zero, or set `maximize-with-gap false` for edge-to-edge
  maximize.
- Super+Down does not chain to a bottom quarter → check TA's `restore-window`
  is unbound and `tile-bottom-half` includes `Super+Down`. GNOME's `unmaximize`
  must also release `Super+Down`, even if the TA settings are correct:
  ```sh
  gsettings set org.gnome.desktop.wm.keybindings unmaximize "['<Alt>F5']"
  ```
- **Restore your old bindings** → each run writes a backup to
  `~/.local/share/gnome-windowing-backup-*.txt`; inspect it and `gsettings set`
  back any value.
- **Which GNOME version am I on?** → `gnome-shell --version` (Tiling Assistant
  needs GNOME 40+; Ubuntu 22.04+ is fine).
- **Caps Lock does nothing after install** → `sudo systemctl restart keyd`
  (see the keyd section above — this is a known first-boot race).
- **Keyboard is completely unresponsive** → panic sequence:
  `Backspace+Escape+Enter` kills keyd and restores normal input.
- **Caps+arrows don't work but Super+arrows do** → check keyd is running
  (`systemctl status keyd`) (`sudo keyd monitor` while pressing Caps should
  show key events).
- **Voice dictation stopped typing after re-running this script** → the script
  rewrites `/etc/keyd/default.conf`; make sure the `-2333:6666` exclusion under
  `[ids]` survived (see [dictation.md](dictation.md)).
