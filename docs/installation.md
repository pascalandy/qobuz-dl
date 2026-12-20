# Installation

Start with `--help` to check that the CLI runs. You don't need a Qobuz account. Choose a [local checkout](#run-from-a-local-checkout), a [one-time run from GitHub](#run-the-fork-without-installing-the-app), or a [persistent install](#install-the-fork-persistently).

## Requirements

Use `uv` with Python 3.10 or newer. To fetch this fork from GitHub, put Git on your `PATH`. On the first run, `uv` may need network access to prepare Python and the project dependencies. The help command itself never contacts Qobuz.

## Run from a local checkout

From the repository root, run the CLI in the project's environment.

```sh
uv run qobuz-dl --help
```

Look for `usage: qobuz-dl` and the list of commands. To see which URLs `dl` accepts, follow the [quick start](../README.md#quick-start).

Keep the `uv run` prefix for this checkout. A global install can point to a different version. To prepare the environment separately, run `uv sync`. See [Development](development.md#development-versus-production-cli) to check which copy you're running.

## Run the fork without installing the app

Use the full Git URL so `uvx` selects this fork instead of a package with the same name on a public index.

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --help
```

Find `dl` under `commands`. Replace `--help` with `dl --help` to see which URLs and files it accepts. The Git URL follows the default branch. To keep using a specific commit, [choose an exact revision](#choose-a-moving-source-or-an-exact-revision).

## Install the fork persistently

To keep `qobuz-dl` on your `PATH`, install the tool and check its help. On Windows, use `qobuz-dl.exe` after installation.

```sh
uv tool install git+https://github.com/pascalandy/qobuz-dl.git
qobuz-dl --help
```

## Set up your account

For searches, download previews, and downloads, you need an eligible Qobuz account and an active subscription. Read [Qobuz access and project status](qobuz-access.md) before setup.

**Skip this step if you already have a working config.** `--reset` creates or replaces the selected config file. Setup contacts Qobuz for its public web bundle and saves credentials locally. Keep the file private.

Run one setup command in a terminal.

| How you ran help | Setup command |
| --- | --- |
| Local checkout | `uv run qobuz-dl --reset` |
| Directly from GitHub | `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --reset` |
| Persistent install | `qobuz-dl --reset` |

Enter your email and password at the prompts. The terminal hides the password. Press Enter at the next two prompts to accept the default folder and quality. For setup without prompts, see [Setup, config, and history](cli.md#setup-config-and-history).

A successful reset saves the config and exits without testing your login. The config and the `qobuz_dl.db` history database beside it persist across `uvx` runs and installations. See [config locations and permissions](use-cases.md#where-authconfig-and-the-database-live) for the lookup order, stored fields, and how to move them.

In a terminal, a download command or `--show-config` can start setup if the default config is missing. Running `qobuz-dl` alone prints a usage error and a setup hint. Use `--help` to explore without prompts.

## Preview an album before downloading

Try the [album preview](examples.md#scripting) with your saved config. `dl --dry-run` logs in to Qobuz and prints candidate paths, one per line. It writes nothing and skips download history, so [a real run can differ](cli.md#dry-run).

When you're ready to save audio files, follow the [download examples](examples.md#download-mode). The same command without `--dry-run` downloads the album and prints each finalized audio path.

## Reinstall or remove the tool

Reinstalling or removing the tool leaves your config and download history in place.

To replace a persistent installation with the current default branch, run the install command again with `--reinstall`.

```sh
uv tool install --reinstall git+https://github.com/pascalandy/qobuz-dl.git
```

To remove the tool, run the uninstall command.

```sh
uv tool uninstall qobuz-dl
```

## Choose a moving source or an exact revision

Without a revision, the Git URL can resolve to a newer commit on a later run. To refresh the data `uv` caches, add `--refresh`.

```sh
uvx --refresh --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --help
```

For a repeatable source, replace `FULL_40_CHARACTER_COMMIT_SHA` with the full Git commit ID. Choose the command for your installation method.

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git@FULL_40_CHARACTER_COMMIT_SHA qobuz-dl --help
uv tool install git+https://github.com/pascalandy/qobuz-dl.git@FULL_40_CHARACTER_COMMIT_SHA
```

A branch such as `master` can move. Different commits can also share the package version shown by `qobuz-dl --version`. Check the Git provenance for the repository URL and resolved commit.

## Verify the install source

From a checkout with `just` installed, verify the default branch over the network.

```sh
just verify-install
```

To verify a specific commit, pass its full 40-character SHA.

```sh
just verify-install-revision FULL_40_CHARACTER_COMMIT_SHA
```

The verifier prints a JSON report with the Git source and commit, package version, console entry points, and runtime dependencies. It runs only `--help` and `--version` against the CLI. Neither command initializes a config.

The verifier uses temporary directories for the `uv` cache, tools, executables, managed Python, work files, and temporary files. It disables `uv` config discovery and redirects `APPDATA`, `LOCALAPPDATA`, and XDG paths. It preserves `HOME`, so a command that reads config could still find an existing file under `~/.config` when the temporary XDG location is empty. See [Verify the public Git install](testing.md#verify-the-public-git-install) for the limits of this isolation.
