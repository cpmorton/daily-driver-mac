# daily-driver-mac

Set up a Mac for daily use, one step at a time. The Mac sibling of
[daily-driver-os](https://github.com/cpmorton/daily-driver-os): the same
split, with the machine here and each person's settings in their
[dotfiles](https://github.com/cpmorton/dotfiles).

Apple Silicon only.

## Two ways to use it

**Read it.** [The tutorial](docs/tutorial.md) walks through each step: what it
does, why, how to do it by hand in System Settings, the command that does the
same, and what you get to choose.

**Run it.** [`setup.sh`](setup.sh) does the tutorial's steps 1 to 10, in the
same order with the same numbers, and asks before each change. Run it as an
administrator; rerun it any time.

```sh
git clone https://github.com/cpmorton/daily-driver-mac && bash daily-driver-mac/setup.sh
```

`--dry-run` shows every command without running any; `--yes` stops asking.

Then each person, in their own account, applies their dotfiles (step 12). From then on they update themselves at
every login and daily, and `ujust dotfiles` applies them on demand, the same
as on daily-driver-os.

## What's here

| File | What it is |
| --- | --- |
| [`docs/tutorial.md`](docs/tutorial.md) | Every step, explained, with its choices |
| [`setup.sh`](setup.sh) | The same steps, as a script |
| [`Brewfile`](Brewfile) | The tools and apps every account shares (step 7) |
| [`files/`](files) | `ujust`, its recipes and the dotfiles sync, each at the path it's installed to (step 10) |
| [`docs/coming-from-windows.md`](docs/coming-from-windows.md) | Mac shortcuts beside their Windows equivalents, and the overrides worth considering |

## The split

- **This repository:** what's the same for every account on the Mac, set up
  by an administrator.
- **dotfiles:** what's yours, in your home, applied by you with no admin.
- **A project's `.devcontainer/`:** what one project needs.
