# tmux

## Dependencies

```sh
brew install tmux sesh fzf
```

## Setup

```sh
stow --restow --no-folding tmux

# Install TPM
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

Then inside tmux:

1. `C-b I` (capital I) — install plugins
2. `C-b r` — reload config

## Keybindings

| Key | Action |
|---|---|
| `C-b t` | Sesh session picker |
| `C-b r` | Reload config |
| `C-b \|` | Split horizontal in the current path |
| `C-b -` | Split vertical in the current path |
| `C-b c` | New window |
