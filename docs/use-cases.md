# Use cases

This guide organizes `qobuz-dl` by local-library goal. Examples use `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl`, the recommended no-install workflow. If you installed the optional persistent tool with `uv tool install git+https://github.com/pascalandy/qobuz-dl.git`, you may replace `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl` with `qobuz-dl`. From a local checkout, use `uv run qobuz-dl ...`.

## Library-building workflows for collectors

`qobuz-dl` is most useful when you already think in albums, playlists, folders, tags, and repeatable intake runs. These workflows map common enthusiast jobs to the commands and options documented below.

| Goal | Workflow | Start with |
|---|---|---|
| Add a hi-res album to a local library | Download the album URL with `--quality 27` to request the highest hi-res tier supported by the CLI. Leave fallback enabled to accept a lower available tier, or add `--no-fallback` when you only want the requested quality. | `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --quality 27` |
| Keep clean folder names | Use `--folder-format` and `--track-format` with metadata such as album artist, album, year, bit depth, sample rate, track number, and title. | `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl ALBUM_URL --folder-format "{albumartist} - {album} ({year})" --track-format "{tracknumber}. {tracktitle}"` |
| Intake an artist catalog | Download an artist URL. Add `--albums-only` to skip singles, EPs, and Various Artists releases where applicable; add `--smart-discography` to reduce likely spam/extras and prefer practical remaster/quality choices. | `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/artist/ARTIST_ID --albums-only --smart-discography` |
| Capture a label or playlist | Download label URLs, Qobuz playlist URLs, Last.fm playlist URLs, or a text file of saved URLs. Playlist downloads can create `.m3u` files unless you pass `--no-m3u`. | `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl urls.txt` |
| Avoid duplicate downloads | Let verified destination history reuse matching direct-track and album artifacts. Use `--no-db` to disable persistent history for one run, or use `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --purge` to reset the database. | `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl ALBUM_URL` |
| Choose an artwork policy | Keep the default `cover.jpg`, embed artwork with `--embed-art`, request original-quality covers with `--og-cover`, or skip cover downloads with `--no-cover`. | `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl ALBUM_URL --embed-art --og-cover` |
| Discover from the terminal | Use `fun` for interactive search with queueing, or `lucky` when a best-match album, track, artist, or playlist search is good enough. | `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl fun --limit 10` |

## 1. Account and authentication

You can [explore the commands](../README.md#quick-start) without an account. Searches and downloads use a saved configuration. A [download preview](cli.md#dry-run) also needs that configuration and exits with code `2` if it is missing.

This unofficial Beta project derives app parameters from Qobuz's public web bundle. The bundle or access behavior may change without notice. An eligible account and subscription remain required. See [Qobuz access and project status](qobuz-access.md) before relying on the tool.

During command startup, `Logged: OK` means the login response supplied a usable token and eligible membership data, and the token was installed for the session. Free accounts and malformed login responses fail before this message; `qobuz-dl` does not print the membership label returned by Qobuz.

### Log in / create the first config

Keep your existing configuration if it works. To create or replace it, follow [account setup](installation.md#set-up-your-account). The short form of `--reset` is `-r`.

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl -r
```

The prompt asks for:

- Qobuz email
- Qobuz password, with terminal input hidden
- default download folder
- default quality

If you want max available resolution as your normal default, enter `27` for the default quality. If you leave the first-run quality prompt empty, the current config creator uses `6` / CD quality.

The config creator encodes the plaintext password as UTF-8 and computes one lowercase MD5 hexadecimal digest. It stores the digest under the historical `password` key. Later commands pass that stored digest to `QobuzDL.initialize_client` unchanged. Do not hash the stored digest again.

The current client sends `GET user/login` with `email`, `password`, and `app_id` in the query. Here, `password` is the stored digest. A successful response supplies a user token that stays in memory and becomes the `X-User-Auth-Token` session header. The Favorites client currently sends that token in both the GET query and the session header.

These statements document current local behavior. They do not claim that Qobuz requires these placements or that this investigation verified them against the live server. See [Authentication credential and transport evidence](research/authentication-transport.md) for the dated public-client observations and the evidence gap tracked in [issue #63](https://github.com/pascalandy/qobuz-dl/issues/63).

### Where auth/config and the database live

qobuz-dl picks one config file and keeps the downloaded-IDs database `qobuz_dl.db` beside it:

1. `--config PATH`, if given
2. `QOBUZ_DL_CONFIG`, if set
3. The first existing default: `$XDG_CONFIG_HOME/qobuz-dl/config.ini` when `XDG_CONFIG_HOME` is an absolute path, then `~/.config/qobuz-dl/config.ini`; on Windows, `%APPDATA%\qobuz-dl\config.ini`

| Platform/runtime | Default config file | Downloaded-IDs database |
|---|---|---|
| Linux and macOS | `$XDG_CONFIG_HOME/qobuz-dl/config.ini`, else `~/.config/qobuz-dl/config.ini` | `qobuz_dl.db` beside the config |
| Windows | `%APPDATA%\qobuz-dl\config.ini` | `%APPDATA%\qobuz-dl\qobuz_dl.db` |

When no default config exists yet, setup creates it at the first default location. An explicit config is authoritative: if it is missing, the command exits `2` and suggests `qobuz-dl --reset --config PATH` instead of falling back to another file or starting setup. This includes `--purge`, so a mistyped `--config` never deletes the database in that folder. `--reset --config PATH` never touches the default config. `--config -` exits `2`. The CLI does not use macOS `~/Library/Application Support`.

On Windows, `--help`, `--version`, and command-specific help remain available when `APPDATA` is missing or empty. A command that needs the config or database exits with status `1` and writes `qobuz-dl: APPDATA is not set. Set APPDATA to your Windows application-data directory and retry.` to standard error. The CLI exits before prompts, config or database changes, and network requests.

The config file stores:

- `email`
- `password`, as one lowercase MD5 hexadecimal digest of the UTF-8 Qobuz password
- `app_id`
- `secrets`
- `default_folder`
- `default_quality`
- `default_limit`
- `no_m3u`
- `albums_only`
- `no_fallback`
- `og_cover`
- `embed_art`
- `no_cover`
- `no_database`
- `smart_discography`
- `folder_format`
- `track_format`

qobuz-dl reads and writes `config.ini` as UTF-8 on every platform.

Before a command starts authentication or initializes the Qobuz client, the CLI parses and validates the existing config. The configured `default_quality` must be `5`, `6`, `7`, or `27`. `default_limit` must be an integer. Boolean preferences use ConfigParser's standard forms. `1`, `yes`, `true`, and `on` mean true. `0`, `no`, `false`, and `off` mean false. Explicit CLI options still override valid config defaults.

Treat the config file as a secret. The saved password digest is not plaintext, but it is credential-equivalent because the tool uses it directly for login. `--show-config` redacts `email`, `password`, `app_id`, `secrets`, `private_key`, and `user_auth_token` if those keys are present, but the actual config file contains the saved values. The current config creator does not write `user_auth_token`; Qobuz login returns that token when a command initializes, and the process keeps it in memory for that run.

On POSIX systems, config creation and reset set `config.ini` to `0600` and any folder they create to `0700`. Commands that load config repair the file mode before reading it, without changing its contents. An existing folder is tightened to `0700` only at the default location; qobuz-dl never changes the mode of a folder you chose with `--config` or `QOBUZ_DL_CONFIG`. A dry run changes no mode.

On Windows, config privacy depends on the directory's access control list. POSIX permission guarantees do not apply. If permission repair or config persistence fails, the CLI exits with a storage error that omits credentials and config contents.

The database is a local SQLite file used only for download history. It stores legacy item IDs and verified artifact evidence. Direct requests recheck the exact destination artifact before reuse. The database is not required for authentication.

### Move auth/config to another computer

You can copy the config file to another computer to avoid re-entering the Qobuz email, password, default preferences, app ID, and app secrets. This does not bypass Qobuz: commands such as `dl`, `fun`, and `lucky` still log in online when they initialize, reject invalid credentials, and require an eligible active subscription.

1. On the source computer, locate the files:

   ```sh
   uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --show-config
   ```

2. Transfer the displayed `Configuration` file to the destination computer as `config.ini`. Transfer the displayed `Database` file as `qobuz_dl.db` too only if you want to preserve duplicate-tracking history.

3. On Linux or macOS, copy the transferred files into place and restrict them to your user:

   ```sh
   mkdir -p ~/.config/qobuz-dl
   cp /secure-transfer/config.ini ~/.config/qobuz-dl/config.ini
   [ -f /secure-transfer/qobuz_dl.db ] && cp /secure-transfer/qobuz_dl.db ~/.config/qobuz-dl/qobuz_dl.db
   chmod 700 ~/.config/qobuz-dl
   chmod 600 ~/.config/qobuz-dl/config.ini
   [ -f ~/.config/qobuz-dl/qobuz_dl.db ] && chmod 600 ~/.config/qobuz-dl/qobuz_dl.db
   ```

   Replace `/secure-transfer` with the directory where you put the transferred files.

   On Windows PowerShell, place the files under `%APPDATA%\qobuz-dl`:

   ```powershell
   New-Item -ItemType Directory -Force "$env:APPDATA\qobuz-dl"
   Copy-Item .\config.ini "$env:APPDATA\qobuz-dl\config.ini"
   if (Test-Path .\qobuz_dl.db) { Copy-Item .\qobuz_dl.db "$env:APPDATA\qobuz-dl\qobuz_dl.db" }
   ```

   Keep the directory readable only by your Windows user account.

4. If `default_folder` contains an old absolute path or a path from another operating system, edit it before the first download on the new computer.

Use an encrypted transfer or trusted local copy method. Do not paste `config.ini` into issues, chat logs, shell history, public sync folders, or commits. If the copied app ID or app secrets stop working after Qobuz changes its web app, run `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --reset` on the destination computer to refresh the config.

### Check whether config already exists

Show the config path, database path, and redacted config values:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --show-config
```

Note: this confirms local configuration exists. If no config exists yet, normal first-run config creation runs in a terminal before the paths and redacted values are printed; without a terminal, the command exits `2` and suggests `--reset`. `--show-config` exits before initializing the Qobuz client, so it is not a dedicated login-validation command. Account access is validated when a Qobuz command initializes and talks to Qobuz.

### Reset authentication/config

Use this when credentials changed, the config is broken, app credentials need to be refreshed, or you want a fresh setup:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --reset
```

Short form:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl -r
```

`--reset` prompts for Qobuz email, Qobuz password, default download folder, and default quality, fetches the current Qobuz app ID and app secrets, rewrites `config.ini`, and exits before initializing the Qobuz client. To set up without prompts, for example in a script, pass `--email EMAIL --password-file PATH`, or `--password-file -` to read the password from the first line of stdin; the default folder and quality are used. Without a terminal, a missing `--email` or `--password-file` exits `2` and names the flag. It does not delete `qobuz_dl.db`; use `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --purge` if you also want to remove duplicate-tracking history.

`qobuz-dl` extracts the app ID and app secrets from the current Qobuz web bundle before it saves the config atomically. It rejects incomplete data, conflicting fragments that make the result ambiguous, and invalid secret encoding before saving. A first-run failure leaves no invalid config file, and a failed reset preserves the existing config byte for byte. The fixed `Unable to create configuration from the Qobuz web bundle: ... Configuration was not saved.` error reports a web-bundle format mismatch. It does not claim that Qobuz is down.

## 2. Primary downloads

These are the main content-oriented use cases.

### Download a single track

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/track/TRACK_ID
```

With explicit max available quality:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/track/TRACK_ID --quality 27
```

### Download an album

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID
```

With explicit max available quality:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --quality 27
```

### Download all albums from an artist

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/artist/ARTIST_ID
```

### Download main artist albums only

Skip singles, EPs, and Various Artists releases where applicable:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/artist/ARTIST_ID --albums-only
```

For a more practical artist-discography filter that tries to reduce likely spam/extras and prefer useful remaster/quality choices:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/artist/ARTIST_ID --smart-discography
```

You can combine both:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/artist/ARTIST_ID --albums-only --smart-discography
```

## 3. Other downloads

### Download a Qobuz playlist

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/playlist/PLAYLIST_ID
```

### Download a label catalog

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/label/LABEL_ID
```

Only main albums from the label:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/label/LABEL_ID --albums-only
```

### Download many URLs from a text file

Create a text file with one URL per line. Lines starting with `#` are ignored.

```text
https://play.qobuz.com/album/ALBUM_ID
https://play.qobuz.com/track/TRACK_ID
# https://play.qobuz.com/artist/SKIPPED_ARTIST_ID
https://play.qobuz.com/playlist/PLAYLIST_ID
```

Then run:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl urls.txt
```

### Download a Last.fm playlist

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://www.last.fm/user/USERNAME/playlists/PLAYLIST_ID
```

## 4. Discovery and selection

Use discovery when you do not already have the exact Qobuz URL.

### Search interactively, select results, and queue downloads

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl fun
```

Limit the number of search results shown per query:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl fun --limit 10
```

Interactive mode lets you search for albums, tracks, artists, or playlists, select numbered results, and queue one or more downloads. Selection accepts comma-separated numbers and ranges such as `1,3-5`.

### Lucky download: search and download the first match

By default, `lucky` searches albums:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl lucky "artist album name"
```

Download the first matching track:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl lucky --type track "artist song title"
```

Download the first matching artist result:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl lucky --type artist "artist name"
```

Download the first matching playlist:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl lucky --type playlist "playlist name"
```

Download the first N matches:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl lucky --type album --limit 3 "search terms"
```

## 5. Download preferences and configuration

Most download preferences can be supplied as command flags for one run. To make a preference permanent, edit the config file shown by `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --show-config`.

### Audio quality

Recommended user-facing choices:

| User choice | CLI quality | Meaning |
|---|---:|---|
| MP3 | `5` | MP3 320 kbps |
| CD quality | `6` | FLAC lossless, 16-bit / 44.1 kHz |
| Max available resolution | `27` | Requests the highest hi-res tier supported by the CLI; with fallback enabled, lower available quality may be used when needed |

Use MP3:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --quality 5
```

Use CD quality:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --quality 6
```

Use max available resolution for one run:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --quality 27
```

Make max available resolution the persistent default by setting this in the config file shown by `uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --show-config`:

```ini
default_quality = 27
```

Advanced note: the CLI also supports `--quality 7` for 24-bit up to 96 kHz, but the simpler product model is MP3, CD quality, or max available resolution.

### Quality fallback behavior

By default, fallback is enabled: if the requested quality is unavailable, `qobuz-dl` can fall back to an available lower quality.

Disable fallback and skip releases unavailable at the requested quality:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --quality 27 --no-fallback
```

### Download directory

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --directory "Music/Qobuz"
```

Short form:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID -d "Music/Qobuz"
```

### Folder and track naming

Set folder naming for one run:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID \
  --folder-format "{albumartist} - {album} ({year}) [{bit_depth}B-{sampling_rate}kHz]"
```

Set track filename naming for one run:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID \
  --track-format "{tracknumber}. {artist} - {tracktitle}"
```

Short forms:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID \
  --folder-format "{albumartist} - {album} ({year})" \
  --track-format "{tracknumber}. {tracktitle}"
```

Common pattern keys include:

- `artist`
- `albumartist`
- `album`
- `year`
- `sampling_rate`
- `bit_depth`
- `tracktitle`
- `tracknumber`
- `version`

### Cover art behavior

Default behavior downloads `cover.jpg`.

Embed cover art into audio files:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --embed-art
```

Download original-quality cover art when available:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --og-cover
```

Do not download `cover.jpg`:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --no-cover
```

Combine options:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --embed-art --og-cover
```

`--embed-art` and `--no-cover` are incompatible. `qobuz-dl` rejects the combination before it transfers any files.

If `cover.jpg` already exists at the destination, the downloader keeps it even with `--og-cover`. MP3 and FLAC files use the same best-effort artwork policy. With `--embed-art`, `qobuz-dl` first looks for `cover.jpg` beside the audio file, then in the parent directory. It embeds JPEG files up to and including 16,777,168 bytes. If the cover is missing, unreadable, or larger, `qobuz-dl` warns and finalizes the audio file without embedded artwork. Existing audio files are not automatically retagged when cover art becomes available.

### Playlist file behavior

By default, a playlist download rewrites its `.m3u` file from the ordered finalized outcomes of the current run. The file keeps the source order and repeated tracks. Each successful repeated occurrence appears in the `.m3u`. Later occurrences reuse an earlier artifact only while its destination and verified media facts still satisfy the request.

The rewrite excludes audio files that are present in the playlist directory but absent from the source. It omits unmatched Last.fm rows and every unavailable, refused, failed, or conflicted outcome. Later successful occurrences keep their source positions. Removing a source entry removes it from the next `.m3u` without deleting its audio file.

Qobuz playlist occurrences and matched Last.fm playlist occurrences use the same verified direct-track path. A verified artifact can satisfy an occurrence only at its expected playlist destination and effective quality. A different Qobuz track ID that resolves to the same sanitized path causes a conflict. `qobuz-dl` preserves the existing file and omits the conflicted occurrence.

Disable `.m3u` creation and leave an existing playlist file unchanged:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/playlist/PLAYLIST_ID --no-m3u
```

`--no-m3u` changes only `.m3u` writing. It does not change downloads, artifact reuse, conflicts, history records, source order, or repeated occurrence handling.

### Duplicate tracking

For a direct track or album request, `qobuz-dl` resolves the current destination and the effective Qobuz format before it considers the request complete. It reuses an artifact only when its exact path, Qobuz track ID, file size, SHA-256 digest, media properties, and effective quality still match the recorded evidence. Legacy ID-only rows remain historical records and cannot satisfy a direct request.

If a matching artifact is missing or deleted, `qobuz-dl` downloads it again. An album retry downloads only missing or nonmatching tracks. Partial albums, failures, and quality refusals retain their existing aggregate result. If the same track has verified evidence at the destination but Qobuz now resolves a different effective quality, `qobuz-dl` tags and verifies the replacement before publication. When hard links are unavailable, exclusive-copy publication can be observed before the copy finishes. `qobuz-dl` accepts the replacement only after it verifies the published file. An occupied path without matching evidence is a conflict. `qobuz-dl` neither adopts nor overwrites that path.

MP3 satisfaction requires explicit evidence for effective format `5` and nominal constant bitrate of 320 kbps. FLAC satisfaction uses the effective bit depth and sample rate returned for the current request.

Bypass duplicate tracking for one run:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl https://play.qobuz.com/album/ALBUM_ID --no-db
```

`--no-db` makes no persistent database reads or writes. Verified evidence created earlier in the same process can satisfy a later direct or playlist occurrence. An unexplained path that existed before the run still causes a conflict.

If a handled failure or interruption occurs after displacement, `qobuz-dl` retains a logged private `.qdl-*` recovery directory beside the destination. It retains that directory even when it restores the prior artifact. Recovery assumes that the destination parent stays stable and no other process modifies the private directory.

Delete the downloaded-IDs database so previously tracked releases may download again:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --purge
```

Short form:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl -p
```

`--purge` is idempotent for scripts: it exits with status `0` whether it deleted the database or found it already absent, and prints nothing. With `--verbose`, it writes `The database was deleted.` or `The database is already absent.` to standard error. A deletion failure exits `1`, reports the database path, and advises checking its permissions. Purge does not create `config.ini` or initialize the Qobuz client.

### View or edit persistent defaults

Show the config path and redacted settings:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --show-config
```

Then edit the displayed config file to make defaults persistent, for example:

- `default_folder`
- `default_quality`
- `default_limit`
- `no_m3u`
- `albums_only`
- `no_fallback`
- `og_cover`
- `embed_art`
- `no_cover`
- `no_database`
- `folder_format`
- `track_format`
- `smart_discography`

## 6. Troubleshooting and maintenance

### Show help

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --help
```

Command-specific help:

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl dl --help
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl fun --help
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl lucky --help
```

### Show version

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --version
```

### Inspect config and database locations

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --show-config
```

### Recover from a corrupted config

If the config is unreadable, malformed, incomplete, or contains an invalid typed value, the CLI refuses it before authentication and client initialization. The diagnostic identifies the requirement when possible and gives the reset command, but does not echo malformed values or config contents.

If a legacy Windows config contains non-UTF-8 bytes, run this command and re-enter the settings.

```sh
uvx --from git+https://github.com/pascalandy/qobuz-dl.git qobuz-dl --reset
```
