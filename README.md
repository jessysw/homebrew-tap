# Homebrew formulae for projects by Jessy Wang

This personal tap hosts Homebrew packages maintained by [Jessy Wang](https://github.com/jessysw).
It remains at `jessysw/homebrew-tap` as a home for current packages and future projects.
Projects may also maintain independent organization taps; this repository is not a fork or a shared product runtime.

## Available formulae

| Formula | Project | Install |
| --- | --- | --- |
| `contitext` | [Contitext](https://github.com/contitext/contitext), project continuity for AI agents | `brew install jessysw/tap/contitext` |

Contitext's source repository has moved to its organization. Its Homebrew tap stays here, so existing installations keep the same update path.

## Contitext

```sh
brew install jessysw/tap/contitext
contitext --version
```

This installs the CLI and native MCP runtime, **not a configured service or database**.
Supply PostgreSQL 16+ and follow the [installation guide](https://github.com/contitext/contitext/blob/main/docs/installation.md).
The source formula builds its pinned Python dependencies; the first installation can take ten minutes or more.

```sh
brew update
brew upgrade contitext
brew test contitext
brew uninstall contitext
```

Configuration, credentials and database files belong outside the Homebrew prefix.
Installing, upgrading or uninstalling this formula does not edit agent settings,
start services, run migrations or delete user data. Back up your database before
running any separately requested application migration.

For agent configuration use the stable absolute executable
`$(brew --prefix)/opt/contitext/bin/contitext`, not a versioned Cellar path.
Agent instructions and the optional installer are included under
`$(brew --prefix)/opt/contitext/share/contitext`.

Stable releases generate a checksummed formula update PR. Apple Silicon macOS and x86-64 Linux installation checks run before automated formula updates are merged.
Intel macOS Homebrew installation is not validated. Homebrew has stopped building
new Intel bottles, so dependency builds can be substantially slower. Use the
[Python installation](https://github.com/contitext/contitext/blob/main/docs/installation.md#option-1-python-package)
on Intel Macs. See [Homebrew support tiers](https://docs.brew.sh/Support-Tiers).

## Adding another project

Each formula must declare its own upstream source, version, checksum, dependencies and license.
Give each project an appropriate installation test. The current database and MCP acceptance scripts are specific to Contitext and are not a generic template for other products.

This is a personal, independently maintained tap, not part of Homebrew/core.

Licensed under Apache-2.0.
