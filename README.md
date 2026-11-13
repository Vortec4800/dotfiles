# Dotfiles

macOS setup for my Macs, work and personal, desktop and headless: zsh with oh-my-zsh, Homebrew, git with signed commits, SSH between my machines, macOS settings, and a Claude Code baseline. Everything under `home/` is **symlinked** into `~`, so editing a dotfile edits the repo, and anything an installer appends shows up in `git status`.

Originally forked from [mathiasbynens/dotfiles](https://github.com/mathiasbynens/dotfiles); little of that remains.

## A new Mac

1. In Setup Assistant:
   - Don't transfer from another Mac. Migration Assistant brings over the old Mac's SSH key and `~/.config/dotfiles/machine.env`, and bootstrap would then take over that Mac's name and keys.
   - Use the same account name as on your other Macs. SSH between them logs in with it, and devsync needs the same home folder everywhere.
   - Sign in with your Apple ID, so App Store apps can install later, and add a fingerprint, since `macos.sh` turns on Touch ID for `sudo`.

   Install Xcode separately if you need it.
2. Before running bootstrap:
   - Give Terminal Full Disk Access (System Settings → Privacy & Security), then quit and reopen it. The ssh stage needs it to turn on Remote Login, without which this Mac has no host key to share, and `macos.sh` needs it to set Safari and Mail.
   - On a personal Mac, run `devsync handoff` on the Mac with your newest work, and leave it alone until this one has run `devsync pickup` (step 6).
3. Install the Command Line Tools, then clone:

   ```bash
   xcode-select --install
   ```

   ```bash
   git clone https://github.com/Vortec4800/dotfiles.git ~/dotfiles
   ```

4. Preview, then run:

   ```bash
   ~/dotfiles/bootstrap.sh --dry-run
   ```

   ```bash
   ~/dotfiles/bootstrap.sh
   ```

   A dry run can't ask questions, so it previews a personal desktop Mac named `this-mac`. To preview this one, put `DOTFILES_PROFILE=… DOTFILES_ALIAS=…` (and `DOTFILES_ROLE=headless` for a server) in front of the dry run only: on a real run they skip the questions, and the answers are never saved.

   It asks, once, whether this is a **work** or a **personal** Mac, for a short name (`mbp`, `studio`, `work-mbp`), and whether it's a **desktop** or **headless** (see [Headless Macs](#headless-macs)). Along the way it asks for:
   - an SSH key passphrase (stored in the Keychain)
   - a GitHub login in the browser, which uploads the key for authentication and signing
   - your commit name and email
   - App Store sign-in (desktop Macs)

   Stages can be run on their own: `./bootstrap.sh brew`, `./bootstrap.sh ssh git`, and so on (`--help` lists them).
5. Push this Mac's keys, so your other Macs trust it. Bootstrap writes them to `ssh/keys/` and `ssh/hosts/`, and at the end offers to commit and push them. If the clone uses HTTPS, it switches `origin` to SSH first, since GitHub has this Mac's key by then. To do it yourself instead:

   ```bash
   cd ~/dotfiles && git remote set-url origin git@github.com:Vortec4800/dotfiles.git && git add ssh && git commit -m "Add <name>'s SSH keys" && git pull --rebase && git push
   ```

   Then run `dotsync` on each of your other Macs.
6. On a personal Mac, the last stage offers to set up [devsync](https://github.com/Vortec4800/devsync) (private), which syncs `~/Projects` and `~/.claude` through Voyager. Then run `devsync pickup`, and don't open Claude until it finishes: until the synced settings arrive, Claude Code's default 30-day cleanup could delete old transcripts on every Mac.

### Headless Macs

A headless Mac is one you mostly reach over SSH, like a home server. Its brew stage installs `Brewfile` and `Brewfile.headless` only. It skips:
- `Brewfile.dev`, `Brewfile.apps`, and `Brewfile.work` or `Brewfile.personal`;
- App Store apps and the App Store sign-in;
- global npm packages;
- devsync, unless you run `./bootstrap.sh devsync`.

Everything else runs as on a desktop, `macos.sh` included.

To make a Mac that's already set up headless, add `ROLE=headless` to `~/.config/dotfiles/machine.env`. Apps it already has stay installed; remove them with `brew uninstall` if you want the space back.

`Brewfile.headless` has the Tailscale app and Docker Desktop. Both run only while a user is logged in, so after a reboot the Mac stays off the tailnet until someone logs in or automatic login does it. macOS doesn't offer automatic login while FileVault is on. The file's comments describe Tailscale's daemon variant, which connects before login.

### By hand

- **Tailscale:** rename this Mac in the admin console to its short name, so `ssh <name>` works from anywhere on the tailnet.
- **Voyager:** paste the output of `./bootstrap.sh ssh --print-keys` into Unraid's Users → root → SSH authorized keys.
- **Work Macs on GitLab:** add `~/.ssh/id_ed25519.pub` under Preferences → SSH Keys, usage "Authentication & Signing".
- iCloud Drive's "Desktop & Documents Folders", and the Dock's app layout.
- Apps no script can install:
  - iPad apps from the App Store: CARROT, Callsheet, Overcast, Frame TV Pics, Channels
  - apps with no Homebrew cask: Firefoo, HueForge, UniFi, TurboTax
  - Xcode
- Work Macs: Office, Teams, Defender and the like come from IT's device management, never from the Brewfiles.

## Day to day

| Task | How |
|---|---|
| Change a dotfile | Edit it (through `~` or in `~/dotfiles/home/`), commit, push, then `dotsync` elsewhere |
| Pick up changes on another Mac | `dotsync` (pulls, relinks, refreshes SSH keys and hosts) |
| An installer appended to `~/.zshrc` | It shows in `git status`; move PATH lines into `home/.path`, private bits into `~/.extra` |
| Add or remove an app | Edit the Brewfile it belongs in (see "What lives where"), then `./bootstrap.sh brew` |
| Update everything | `update` (Homebrew, npm globals, list macOS updates) |
| Trust a server that can't run bootstrap | `./bootstrap.sh ssh --add-host <name> [hostname [user]]`, then commit `ssh/hosts/` |
| Retire a Mac | Delete its files from `ssh/keys/` and `ssh/hosts/`, push, `dotsync` everywhere; remove its key from GitHub and Voyager |
| Refresh the Claude baseline | `./bootstrap.sh claude --capture`, review the diff, commit |

`nvm` still works out of habit: it forwards to [fnm](https://github.com/Schniz/fnm) and prints the fnm command it ran. fnm switches Node versions on `cd` into a folder with `.nvmrc` or `.node-version`.

## What lives where

| In the repo | What it is |
|---|---|
| `home/` | Dotfiles, symlinked into `~` by `./bootstrap.sh link`. Existing files are moved to `~/.dotfiles-backup/<timestamp>/` first |
| `Brewfile` | Command-line tools for every Mac, headless included |
| `Brewfile.dev`, `Brewfile.apps` | iOS and Android tools, and apps, for every desktop Mac |
| `Brewfile.work`, `Brewfile.personal` | Per-profile extras for desktop Macs |
| `Brewfile.headless` | The few apps a headless Mac gets |
| `macos.sh` | macOS settings. New choices are marked; options not chosen are commented out |
| `claude/` | Claude Code baseline (`settings.json`, `CLAUDE.md`, `rules/`), **copied** into `~/.claude` only where a file is missing |
| `ssh/` | Public keys only: each machine's user key (`keys/`), host key (`hosts/`), and GitHub's host keys |
| `bootstrap.sh`, `lib/` | Setup stages; `--dry-run` shows everything and changes nothing |

| Outside the repo, per Mac | What it is |
|---|---|
| `~/.extra` | Machine-local or private shell settings, sourced last |
| `~/.gitconfig.local` | Commit name, email and signing key (written by `./bootstrap.sh git`) |
| `~/.config/git/allowed_signers` | Lets `git log --show-signature` verify your own commits |
| `~/.config/dotfiles/machine.env` | This Mac's profile, short name and role (`desktop` or `headless`; none means desktop) |
| `~/.config/dotfiles/private-patterns` | Regexes for names that must never reach this public repo; `claude --capture` refuses to copy matching lines |
| `~/.npmrc` | Registry tokens. Never commit it; put tokens in `~/.extra` as `NPM_TOKEN`, or use `aws codeartifact login` |

**This repository is public.** Company, project, host and email names stay out of it: identity goes in `~/.gitconfig.local`, and the Claude baseline is sanitized.

## Shell helpers

oh-my-zsh provides navigation, `ls` aliases and `g` for git.

- Aliases: `dl`, `dt`, `h`, `path`, `week`, `timer`, `update`, `dotsync`, `ip`, `localip`, `flush`, `lscleanup`, `c`, `cleanup`, `plistbuddy`, `map`, `reload`
- Functions: `calc`, `mkd`, `targz`, `fs`, `dataurl`, `server`, `digga`, `getcertnames`, `o`, `nvm`
