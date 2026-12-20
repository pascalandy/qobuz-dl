# qobuz-dl

Search [Qobuz](https://www.qobuz.com/) from the terminal and save tagged FLAC or MP3 files in your music library. Start with an album URL, a playlist, or a search.

[![CI](https://github.com/pascalandy/qobuz-dl/actions/workflows/ci.yml/badge.svg)](https://github.com/pascalandy/qobuz-dl/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://github.com/pascalandy/qobuz-dl/blob/master/pyproject.toml)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-green.svg)](LICENSE)
[![Changelog](https://img.shields.io/badge/changelog-keep%20a%20changelog-orange.svg)](CHANGELOG.md)

## Quick start

You don't need a Qobuz account to check which links the downloader accepts. Help leaves your config and download history untouched.

If you haven't cloned the repository, [run help directly from GitHub](docs/installation.md#run-the-fork-without-installing-the-app). Otherwise, use `uv` from the repository root.

```sh
uv run qobuz-dl --help
```

Find `dl` under `commands`, then open its help.

```sh
uv run qobuz-dl dl --help
```

Look for `Accepted SOURCE values`. You can give `dl` a Qobuz URL, a Last.fm playlist URL, or a text file with one URL per line.

## Examples

The [search and download examples](docs/examples.md) require an eligible Qobuz account and an active subscription. Before your first preview or download, [set up your account](docs/installation.md#set-up-your-account).

- [Preview the album's file paths](docs/examples.md#scripting). A `dl --dry-run` preview logs in and reads metadata without saving files
- [Download an album](docs/examples.md#download-mode). Without `--dry-run`, `dl` can write audio files and update your download history
- [Choose results interactively](docs/examples.md#interactive-mode) with `fun` or [download the first match](docs/examples.md#lucky-mode) with `lucky`

## Features

- Download individual tracks, multi-disc albums, artist discographies, and label catalogues. [Filter an artist's releases](docs/use-cases.md#download-main-artist-albums-only) to skip singles and EPs
- Choose [audio quality](docs/use-cases.md#audio-quality) from 320 kbps MP3 to CD-quality or high-resolution FLAC
- [Name folders and tracks](docs/use-cases.md#folder-and-track-naming) using album, artist, year, bit depth, sample rate, and track metadata
- [Save, embed, or skip cover art](docs/use-cases.md#cover-art-behavior) and [write M3U files](docs/use-cases.md#playlist-file-behavior) for Qobuz and Last.fm playlists
- [Reuse verified files](docs/use-cases.md#duplicate-tracking) when the destination and effective quality match the records in your local history database

## Usage

Each command's help lists its options, defaults, examples, and exit codes. For example, `uv run qobuz-dl help dl` shows the same help as `uv run qobuz-dl dl --help`. See the [CLI reference](docs/cli.md) for output streams, JSON results, and how previews differ from downloads.

## Qobuz access and project status

This unofficial Beta client derives app parameters from Qobuz's public web bundle. Changes to the bundle can break setup or downloads without notice.

The project's [Qobuz access decision](docs/qobuz-access.md) explains why the available public documents do not establish current Qobuz approval, a current contract, or legal compliance.

## Documentation

See [Installation](docs/installation.md) for persistent installs and exact Git revisions. The [documentation index](docs/INDEX.md) links to [library workflows](docs/use-cases.md), [development](docs/development.md), [packaging](docs/packaging.md), and [testing](docs/testing.md). To propose a change, read [Contributing](CONTRIBUTING.md).

The fork's only runtime dependency is `mutagen`, which handles audio tags. The [dependency inventory](docs/dependencies.md#dependency-hardening-versus-the-original-fork) lists the libraries the fork replaced.

## Module usage

To call `qobuz_dl` from Python, see [Module usage](docs/module-usage.md).

## Credits

This is a maintained fork of [vitiko98/Qobuz-DL](https://github.com/vitiko98/Qobuz-DL). You can support the original author via [PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=VZWSWVGZGJRMU&source=url).

The discontinued Qo-DL-Reborn inspired `qobuz-dl`. Sorrow446 and DashLt wrote the original `qopy` and `spoofer` modules for Qo-DL.

## Disclaimer

- This application uses the Qobuz API but is not certified by Qobuz
- `qobuz-dl` is unofficial and is not affiliated with Qobuz
- You are responsible for checking the terms and laws that apply to your account, subscription, location, and use
