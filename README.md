# dotfiles

Personal dotfiles, managed with [chezmoi](https://www.chezmoi.io/).

## Install on a new machine

```sh
sh -c "$(curl -fsLS https://get.chezmoi.io/lb)" -- init --apply PerseweratywneImponderabilia
```

This installs `chezmoi` into `~/.local/bin`, clones this repo into
`~/.local/share/chezmoi` and writes the files into `$HOME`. It asks once for
your SSH login on the work servers (see `.ssh/config` below).

The applications some of these files point to are not installed by
chezmoi. The `bootstrap` script from the work-utilities repo installs them
before running the command above.

## Shell and terminal

- **Terminal: kitty**, the bootstrap `kitty` step installs and updates it.
- **`$SHELL` is bash.** The login shell is not changed with `chsh`, so
  `.profile` sets up the session (XDG variables, `PATH`) and anything that runs
  `$SHELL` gets bash.
- **kitty starts fish** (`shell fish` in `kitty.conf`). fish is the
  interactive shell you work in; type `bash` when you need bash.
- **The fish prompt is [starship](https://starship.rs)** (Nerd Font Symbols
  preset, in `.config/starship.toml`), and kitty's font is **GoogleSansCode
  Nerd Font**, which has the prompt's icons. The bootstrap `starship` and `font`
  steps install both; without starship fish keeps its own prompt, and without
  the font kitty uses its default one. bash keeps its own prompt.
- **A command that ran over 10 s shows a desktop notification** when it
  finishes while you look at another window (fish plugin
  [done](https://github.com/franciscolourenco/done)). On Wayland done can't
  see which window has focus, so in kitty it asks kitty (remote control, needs
  `jq`); `git` commands other than push, pull and fetch never notify.
- **zoxide** handles quick navigation, in both fish and bash: `z sources`
  jumps to the most-used directory matching "sources" (e.g. `~/.local/sources`),
  and `zi` lets you pick one with fzf.

## What's in here

| Path | Purpose |
|---|---|
| `.profile` | Login-shell setup for the whole session: XDG variables and `PATH` (every directory under `~/.local/bin`) |
| `.bashrc` | Interactive bash: history, prompt, fzf and zoxide |
| `.config/fish/config.fish` | Interactive fish (started by kitty): `EDITOR`, `JAVA_HOME`, abbreviations, aliases, vi key bindings, fzf, zoxide, the starship prompt and the settings of done |
| `.config/fish/conf.d/done.fish` | fish plugin done; not stored here: `.chezmoiexternal.toml` downloads a pinned release |
| `.config/starship.toml` | starship prompt: the Nerd Font Symbols preset, with `✗` after a failed command. A template that also pastes in every `~/.config/starship.d/*.toml` (see Conventions) |
| `.config/kitty/` | kitty terminal, font (GoogleSansCode Nerd Font) and theme; `kitty.conf` reads `local.conf` last, if there is one (see Conventions). `ssh.conf` makes `kitten ssh` (alias `s`) copy the files from `remote-configs` and `archive` to the remote host, plus what any `ssh.d/*.conf` lists (added per machine, e.g. by a bootstrap) |
| `.ssh/config` | `Host *` defaults for the work servers (`TERM`, the old `ssh-rsa` algorithms); `User` comes from your `sshUser` |
| `.config/remote-configs/` | Minimal `.bashrc`, `.inputrc` and `.vimrc` used on remote servers. The `.bashrc` has `docker-volumes`, aliases with full paths for `kitten` and for every command `s` copies into `~/.local/bin` (so `sudo kitten …` and `sudo archive …` work) and `rootsh`, a root shell that keeps this `.bashrc` |
| `.config/niri/` | Niri compositor. `dms/` holds DankMaterialShell includes; `empty_` source files are written as empty files |
| `.config/paru/paru.conf` | AUR helper settings (Arch-based machines only) |
| `.config/topgrade.toml` | topgrade: steps that are disabled |
| `.config/niri-mimeapps.list` | Default applications in niri sessions (read before `mimeapps.list`). `~/.config/mimeapps.list` itself is not managed: KDE and GNOME write it whenever you pick a default app |
| `.local/bin/scripts/archive` | Extract or create archives; guesses the mode from its arguments. An archive unpacks next to itself without a doubled folder (`NAME-2` when the name is taken). `s` also copies it to servers |

## Conventions

- **File modes:** `.chezmoi.toml.tmpl` pins `umask = 0o002`, so managed files
  are written as 664 (775 if executable) and directories as 775, whatever umask
  chezmoi is started with. After changing the template, run `chezmoi init` to
  regenerate `~/.config/chezmoi/chezmoi.toml`.
- **Executables** are stored with the `executable_` prefix
  (`chezmoi add` sets it automatically for executable files).
- **Other people's files** (plugins) are not copied into this repo:
  `.chezmoiexternal.toml` downloads them, pinned to a release and checked
  against its sha256. To update one, change the tag and the hash there.
- **No secrets.** This repo is public: keep passwords, tokens and keys in
  Passbolt and read them at runtime (for example with `pbpass` from work-utilities).
- **Per-person values** go in `[data]` of `.chezmoi.toml.tmpl` with
  `promptStringOnce`: chezmoi asks on the first `chezmoi init` and keeps the
  answer in `~/.config/chezmoi/chezmoi.toml`. `sshUser` is the login written to
  `~/.ssh/config` as `User` (empty: no `User` line). To change it, edit
  `sshUser` there and run `chezmoi apply`. Templates read it with
  `index . "sshUser"`, so a machine that hasn't re-run `chezmoi init` still
  renders.
- **Per-machine and work-only settings stay out of the shared files.** The files
  here are the same on every machine; what differs goes in a file of its own
  that the shared one reads, and that the dotfiles don't contain:
  - `~/.config/kitty/local.conf`: your own kitty settings, read last by
    `kitty.conf`, so they win (e.g. `hide_window_decorations yes` for no title
    bar; that one needs a new kitty, not `ctrl+shift+r`). Not there: nothing
    happens.
  - `~/.config/starship.d/*.toml`: starship has no include, so
    `starship.toml` is a template that pastes these in when chezmoi applies
    it. A drop-in may only add tables that `starship.toml` doesn't define.
    After adding or changing one: `chezmoi apply ~/.config/starship.toml`.
  - `~/.config/kitty/ssh.d/*.conf` (more files for `s` to copy) and
    `~/.config/topgrade.d/` work the same way.

  The work-utilities bootstrap writes the work parts there (the connected VPNs
  in the prompt, its scripts for `s`, its topgrade commands), so machines set up
  without it get none of them. The same goes for work applications: the
  bootstrap writes the Mirth and Linphone menu entries, and `exhibeon` its own
  Java exception list. These files used to be here: `.chezmoiremove` deletes
  them on machines where their application (`mirth-launcher`, `linphone`, Oracle
  JDK 8) isn't installed.
- **`~/.ssh/config` is replaced without asking**, also when you wrote it by
  hand. On a machine that already has one: `chezmoi init` (asks for the
  login), `chezmoi diff ~/.ssh/config`, copy anything you want to keep, then
  `chezmoi apply`. Hosts of your own can't stay in that file; they belong in
  the template or, if private, an `Include`d file outside the repo.
- `README.md` itself is listed in `.chezmoiignore`, so it is not copied into `$HOME`.
