# CLAUDE.md — AI Assistant Guide for AkibMashrur/configs

This repository is a **personal dotfiles/configs** collection. It stores
shell, editor, multiplexer, and SSH configuration files that are meant to be
symlinked (or copied) into a user's home directory.

---

## Repository Structure

```
configs/
├── .bash_profile       # Login-shell entry point — sources .bashrc
├── .bashrc             # Interactive-shell configuration
├── .tmux.conf          # Tmux configuration
├── .vimrc              # Vim configuration
└── .ssh/
    └── authorized_keys # SSH public keys allowed to authenticate
```

There are no build systems, package managers, test suites, or CI pipelines.
Every file is plain text and is used verbatim by its target program.

---

## File-by-File Overview

### `.bash_profile`
- Sourced by login shells (e.g. SSH sessions, terminal emulators on macOS).
- Only responsibility: source `~/.bashrc` when it exists, so all interactive
  settings are kept in one place.

### `.bashrc`
- Sets a coloured prompt that appends the current Git branch:
  `user@host dir (branch) $`
- Prepends `$HOME/.local/bin` to `PATH` so user-installed binaries take
  priority over system ones.

### `.tmux.conf`
- Rebinds the prefix from the default `C-b` to `C-a` (screen-style).
- Replaces the default pane-split bindings:
  - `|` → horizontal split (`split-window -h`)
  - `-` → vertical split (`split-window -v`)
- Enables mouse support (click to focus, drag to resize panes/windows).
- Reference: https://hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/

### `.vimrc`
- Enables line numbers (`set number`).
- Enables syntax highlighting (`syntax on`).

### `.ssh/authorized_keys`
- Contains RSA public keys permitted to SSH into the host.
- Each line is one public key in OpenSSH format.
- **Never commit private keys or secrets to this file or anywhere else in the
  repo.**

---

## Development Conventions

### Editing config files
- Keep each file focused on its purpose; do not mix concerns across files.
- Prefer explicit, readable configuration over terse one-liners where both are
  equivalent.
- Add a brief comment above any non-obvious setting.

### Adding new dotfiles
- Drop the file at the repository root using its standard dotfile name
  (e.g. `.gitconfig`, `.inputrc`).
- If the file belongs to a tool that uses an XDG config directory, mirror the
  XDG path as a subdirectory (e.g. `config/nvim/init.lua`).
- Document the new file in this CLAUDE.md under "File-by-File Overview".

### Sensitive data
- **Do not** store private keys, passwords, API tokens, or any secrets in this
  repository.
- `.ssh/authorized_keys` holds only *public* keys — verify this before every
  commit touching that file.

---

## Git Workflow

The repository uses a simple branching model:

| Branch | Purpose |
|---|---|
| `master` / `main` | Stable, deployed configuration |
| `claude/<description>-<id>` | AI-assistant feature branches |

### Commit style
- Use short, imperative subject lines (≤ 72 characters).
- Examples from the existing history:
  - `Create .vimrc`
  - `Update .bashrc to append local binaries`
  - `Update authorized_keys`

### Pushing changes
```bash
git push -u origin <branch-name>
```

AI assistant branches must follow the pattern `claude/<description>-<sessionId>`
to be accepted by the remote.

---

## Deployment Notes

These files are intended to live in a user's `$HOME` directory. A typical
setup copies or symlinks them:

```bash
# Symlink example
ln -sf ~/configs/.vimrc ~/.vimrc
ln -sf ~/configs/.bashrc ~/.bashrc
ln -sf ~/configs/.tmux.conf ~/.tmux.conf
ln -sf ~/configs/.bash_profile ~/.bash_profile
```

There is no automated install script in this repository at present.

---

## What AI Assistants Should and Should Not Do

**Do:**
- Add new config files following the conventions above.
- Update existing settings with a comment explaining the change.
- Keep commits atomic (one logical change per commit).
- Update this CLAUDE.md whenever the structure or conventions change.

**Do not:**
- Add build tooling, package manager files, or test frameworks unless
  explicitly requested.
- Store or log any secrets, keys, or credentials.
- Reformat files unrelated to the current task.
- Push directly to `master`/`main`.
