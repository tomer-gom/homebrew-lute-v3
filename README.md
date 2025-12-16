# Lute v3 Homebrew Tap

This repository contains a Homebrew tap that packages the [Lute v3](https://github.com/LuteOrg/lute-v3) Python application (`lute3` on PyPI). It follows Homebrew’s recommended Python application pattern so that the app installs into an isolated virtual environment and exposes a friendly CLI entry point.

## Installation

### Installing Homebrew (if needed)

If you don’t already have Homebrew, install it first:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After it finishes, follow the post-install instructions that it prints (typically adding Homebrew’s `bin` directory to your shell profile), then proceed with the tap installation steps above.

### Installing lute

```sh
brew tap schles/lute-v3 /Users/schles/code/homebrew-lute-v3   # if not already tapped locally
brew install --build-from-source schles/lute-v3/lute3
```

## Usage

Once installed, run:

```sh
lute3
```

The upstream project launches a local web server and opens your browser. By default (per the upstream documentation) it stores data under the macOS application-support directory:

- Data path: `~/Library/Application Support/Lute3`
- SQLite database: `~/Library/Application Support/Lute3/lute.db`

You can change these paths via Lute’s configuration file if desired.

## Issues
Please open issues to this project if needed.

## Validation

The formula has been built, tested (`brew test lute3`), and audited (`brew audit --strict --new --online schles/lute-v3/lute3`) on macOS, as well as manually tested. Linux should work as well because the formula uses standard Python resources and Homebrew’s cross-platform helpers, but it remains untested there.
