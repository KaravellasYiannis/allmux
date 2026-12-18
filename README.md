<div align="center">

# allmux

**A fast, unified tmux session switcher and smart pane manager.**
C++23 · Vendored `FTXUI` · Tmux, Docker & SSH in one keystroke.

</div>

https://github.com/user-attachments/assets/7a01bf72-0a10-4782-bd14-d618cc15e220

---

## Why allmux?

Jumping between local repositories, active tmux sessions, Docker containers, and remote SSH hosts usually means juggling separate aliases, window lists, and shell commands.

allmux puts every workspace behind a single, fast popup—and keeps your tmux workflow context-aware once you're inside:

- **One picker for everything** — Concurrently loads local project roots + active tmux sessions (`MUX`), Docker containers (`DOC`), and hosts from `~/.ssh/config` (`SSH`) on background threads, deduplicating active sessions automatically.
- **Multi-token fuzzy search + frecency** — Type space-separated fragments in any order; entries rank by match quality (with end-of-path boost for local directories) combined with a 30-day decaying usage history.
- **Context-aware smart windows & splits** — Opening a new window inspects if you're inside an `ssh` or interactive `docker exec -it` shell, the new pane **automatically repeats that SSH or Docker connection** instead of dropping you into a local shell.
- **Zero external runtime dependencies** — Single native C++23 binary with `FTXUI` vendored in [`vendor/`](vendor/).

---

## Entry Badges & Indicators

| Badge / Symbol | Source / Meaning | Behavior on `Enter` |
| :---: | --- | --- |
| `MUX` | Active tmux sessions & project directories from `~/.config/.allmux` | Switches to session, or creates one in that directory |
| `DOC` | Docker containers from `docker ps -a` (`running` / `stopped`) | Creates/switches session and runs `docker exec -it <name> bash` |
| `SSH` | Host aliases parsed from `~/.ssh/config` (with hostname/IP) | Creates/switches session and runs `ssh <user>@<hostname>` |
| `*` | Active tmux session (deduplicated into its `MUX`/`DOC`/`SSH` row) | Switches immediately to the running session |
| `<score>` | Combined fuzzy match + 30-day decaying history score | Higher-scoring and active entries sort to the top |

---

## Keybindings

| Key | Action |
| :---: | --- |
| *Type* | Multi-token fuzzy filter (space-separated substrings) |
| `Enter` | Switch to or launch selected session |
| `↑` / `↓` or `Ctrl+K` / `Ctrl+J` | Move selection up / down |
| `PgUp` / `PgDn` | Jump 5 entries up / down |
| `Ctrl+W` / `Ctrl+U` | Delete previous word / clear query |
| `Ctrl+Y` | Copy entry info (SSH host, container name, or path) to tmux clipboard |
| `Ctrl+T` | Toggle Dark / Light theme live |
| `Esc` / `Ctrl+C` / `q` *(empty query)* | Close picker |

---

## Quickstart

### 1. Install

**Prebuilt binary** — download `allmux` from the [latest release](../../releases/latest):

```bash
mkdir -p "$HOME/.local/bin"
install -m 755 "path/to/allmux" "$HOME/.local/bin/allmux"
```

**Build from source** — requires a C++23 compiler (`g++` or `clang++`), `cmake` ≥ 3.25, and `ninja`:

```bash
git clone https://github.com/KaravellasYiannis/allmux.git
cd allmux
cmake --preset release
cmake --build --preset release -j"$(nproc)"
install -m 755 build/release/allmux "$HOME/.local/bin/allmux"
```

*(Make sure `~/.local/bin` is on your `PATH`.)*

---

### 2. Configure Project Roots

List the root directories to scan in `~/.config/.allmux` (or `$XDG_CONFIG_HOME/.allmux`), one path per line. **Every depth-1 subdirectory** of each listed path (excluding hidden `.` directories) will appear as a `MUX` entry in the picker:

```text
/home/you
/home/you/devel
/home/you/repos
```

*(Paths can be full/absolute paths as above, or relative to `$HOME`. Earlier roots take precedence when directory names collide.)*

- `SSH` hosts are discovered automatically from `~/.ssh/config`.
- `DOC` containers are discovered automatically via `docker ps -a`.
- Usage history and theme preference are stored in `~/.cache/allmux/` (or `$XDG_CACHE_HOME/allmux/`).

---

### 3. Integrate with tmux

Add the following to `~/.config/tmux/tmux.conf` (or `~/.tmux.conf`) and reload with `tmux source-file ~/.config/tmux/tmux.conf`:

```tmux
# Preserve terminal colors inside popups
set -g popup-style bg=default,fg=default

# Open allmux in a bottom-anchored borderless popup (Prefix + f)
bind f display-popup -E -w 75% -h 30% -x C -y '#{e|-:#{client_height},2}' -b none "allmux"

# Context-aware smart windows & splits (auto-repeats SSH and interactive Docker shells)
bind -N "Create smart window" c run-shell 'allmux new-pane #{q:pane_current_command} "#{pane_pid}" #{q:session_path}'
bind -N "Split pane horizontally" % run-shell 'allmux split-horizontal #{q:pane_current_command} "#{pane_pid}" #{q:pane_current_path}'
bind -N "Split pane vertically" '"' run-shell 'allmux split-vertical #{q:pane_current_command} "#{pane_pid}" #{q:pane_current_path}'

# Optional: compact shortened path in the tmux status bar (e.g. ~/devel/allmux -> ~/d/allmux)
set -g status-right "#(allmux path #{q:pane_current_path}) "
```

---

## CLI Reference

Beyond the interactive picker (`allmux`), the binary exposes helper subcommands for tmux hooks and statuslines:

```text
allmux                                                     Launch the interactive TUI switcher
allmux path PATH                                           Print a compact path (~/devel/allmux -> ~/d/allmux)
allmux new-pane PANE_COMMAND PANE_PID PANE_PATH            Open a smart tmux window
allmux split-horizontal PANE_COMMAND PANE_PID PANE_PATH    Open a smart horizontal split
allmux split-vertical PANE_COMMAND PANE_PID PANE_PATH      Open a smart vertical split
```
