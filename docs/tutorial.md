# Setting up a Mac, one step at a time

Each step says what it does and why, how to do it by hand, the command that
does the same thing, and what you can choose. [`setup.sh`](../setup.sh) runs
steps 1 to 10 in this order with these numbers, asking before each change, so
you can read a step here and then let the script do it, or do it yourself.

Steps 1 to 10 are for the whole Mac, done once by an administrator. Steps 11
and 12 are for each person, in their own account.

Apple Silicon only. Paths are for macOS 15 Sequoia and macOS 26 Tahoe; 🍎 is
the Apple menu.

## 1. Name this Mac

**Why:** the name shows in Finder's sidebar on other Macs, in AirDrop, and in
your shell prompt; the local hostname is how other machines on your network
reach it (`ssh you@name.local`). A name that says whose and what
(`shortname-mbp`) beats "MacBook Pro (3)".

**By hand:** 🍎 > System Settings > General > About > Name. Then General >
Sharing > Local hostname > Edit.

**Command:**

```sh
sudo scutil --set ComputerName "shortname-mbp"
sudo scutil --set LocalHostName shortname-mbp   # letters, digits and hyphens
```

**Your choice:** the name. Restart afterwards so every app picks it up.

## 2. Xcode Command Line Tools

**Why:** git, make and the compilers. Homebrew needs them, and so does nearly
every developer tool. This is Apple's small package, not the Xcode app.

**By hand:** run `git` in Terminal; macOS offers to install them.

**Command:** `xcode-select --install`, then finish the dialog.

## 3. An account that owns Homebrew

**Why:** Homebrew's prefix has exactly one owner, and every account on the Mac
runs what's in it. If that owner is you, anything running as you, an AI agent
included, can change what everyone else runs. A separate account with no
password and no login owns it instead; administrators reach it through `sudo`.
This is Homebrew's own
[dedicated managing account](https://docs.brew.sh/Homebrew-for-Mac-Admins)
pattern.

**By hand:** not practical: System Settings can't make an account with no
password. Use the command.

**Command:** `setup.sh` creates `brewadmin` with `dscl`: a standard account,
UID below 500 (hidden from the login window), password `*` (disabled), and a
home only it can read.

**Your choice:** skip it on a Mac only you will ever use, and own Homebrew
yourself. Everything else here still works; the shell's `brew` wrapper only
steps in when someone else owns the prefix.

## 4. Homebrew

**Why:** the package manager for the command-line tools and apps every account
shares. It lives at `/opt/homebrew`, the only prefix its prebuilt packages
work from on Apple Silicon.

**By hand:** <https://brew.sh> has the one-line installer; run it as the
owner from step 3 (`sudo -i -u brewadmin`), not as yourself.

**Command:** `setup.sh` makes `/opt/homebrew`, gives it to the owner, and runs
Homebrew's installer as that account.

## 5. Homebrew's settings for every account

**Why:** two settings apply to everyone, so they go in
`/etc/homebrew/brew.env` rather than anyone's shell: no analytics, and apps
install to `/Applications/Homebrew`, because the owner account can't write to
`/Applications`. Apps in that folder still show in Launchpad and Spotlight.

**Command:**

```sh
sudo mkdir -p /etc/homebrew
printf 'HOMEBREW_NO_ANALYTICS=1\nHOMEBREW_CASK_OPTS=--appdir=/Applications/Homebrew\n' |
  sudo tee /etc/homebrew/brew.env
```

## 6. Touch ID for sudo

**Why:** `sudo` asks for your fingerprint instead of your password. That's
faster, and it means something running as you can't `sudo` with a password
it has captured.

**By hand:** there's no setting for it.

**Command:** copy `/etc/pam.d/sudo_local.template` to `/etc/pam.d/sudo_local`
and uncomment its `pam_tid.so` line. `sudo_local` survives macOS updates;
edits to `/etc/pam.d/sudo` don't.

## 7. Shared tools and apps

**Why:** one copy of each tool for every account: git, gh, chezmoi, mise, just,
Neovim, Starship, Colima and Docker's CLI, Ollama, Ghostty, VS Code,
Secretive. Each person's own versions of Python, Node and the like come later,
per account, through mise.

**Command:** as an administrator, `brew bundle --file=Brewfile`. The shell's
`brew` wrapper runs it as the owner for you; without the wrapper, that's
`brew as-brew-user bundle --file=<absolute path>`.

**Your choice:** [`Brewfile`](../Brewfile) is the list. Add or remove lines,
then run it again.

## 8. Firewall

**Why:** blocks incoming connections to apps you haven't allowed. It doesn't
affect anything you connect out to.

**By hand:** 🍎 > System Settings > Network > Firewall.

**Command:** `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on`

**Your choice:** stealth mode (`--setstealthmode on`, or Network > Firewall >
Options) also stops the Mac answering pings.

## 9. FileVault

**Why:** encrypts the disk, so a lost Mac's data stays unreadable. Apple
Silicon Macs encrypt their storage regardless; FileVault is what ties it to
your password.

**By hand:** 🍎 > System Settings > Privacy & Security > FileVault.

**Command:** `sudo fdesetup enable`. It prints a recovery key.

**Your choice:** where the recovery key goes, which is why `setup.sh` only
reports FileVault's state. Your iCloud account can hold it, or you keep it
somewhere safe yourself, or a company's MDM escrows it. Lose your password and
the key, and the data is gone.

## 10. ujust and the dotfiles sync

**Why:** the same two conveniences daily-driver-os has, so a person moving
between the two doesn't have to think about which machine they're on.

- `ujust` runs this Mac's recipes: `ujust` alone lists them, `ujust dotfiles`
  applies or updates your dotfiles now, and `ujust update` (administrators)
  upgrades the shared tools and apps. On daily-driver-os, `ujust` is Universal
  Blue's; here it's a few lines that run [just](https://just.systems/) against
  a recipe file this repository installs.
- A launchd agent runs in every account at login and daily at 10:00, and
  pulls and applies that account's dotfiles. It does nothing until the person
  has applied them once (step 12), never overwrites a file they changed by
  hand, and posts a notification when it needs them. Its log is
  `~/Library/Logs/daily-driver/dotfiles-sync.log`.

**By hand:** copy each file under [`files/`](../files) to the same path on
the Mac, owned by root. launchd refuses an agent that anyone else can change.

**Command:** `setup.sh` does the copying. Each account picks up the agent at
its next login.

**Your choice:** skip it, and people run `chezmoi update` themselves when they
want the latest. To change when the daily run happens, edit
`StartCalendarInterval` in the agent's plist.

## 11. An account for each person

**Why:** each person's settings, keys and language versions stay in their own
home; the tools from step 7 are shared.

**By hand:** 🍎 > System Settings > Users & Groups > Add User. A standard
account is enough for everything here; only people who run `setup.sh` or
change the Brewfile need administrator.

**Command:** `sudo sysadminctl -addUser <name> -fullName "<Full Name>" -password -`
(it asks for the password).

## 12. Your own settings

In your own account, run the dotfiles one-liner:

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/cpmorton/dotfiles/main/install.sh)"
```

It sets up your shell, editor, prompt, fonts, Python and Node, VS Code and
Claude Code in your home, and nothing outside it. Then, by hand:

- **Internet Accounts:** 🍎 > System Settings > Internet Accounts, for mail,
  contacts and calendars. Only what you use; each one syncs.
- **Dock:** 🍎 > System Settings > Desktop & Dock: size and magnification,
  "Minimize windows into application icon", and your default web browser.
- **Trackpad and keyboard:** try Apple's defaults for a day or two first;
  [Coming from Windows](coming-from-windows.md) lists them and the overrides
  worth considering.

## When a company manages the Mac

Under MDM, the name, the firewall and FileVault (steps 1, 8 and 9) come from
configuration profiles, and FileVault's recovery key goes to the MDM. Steps 2
to 7, and 10, become a script or package the MDM runs. Either way, the steps here are
the checklist of what it has to cover.
