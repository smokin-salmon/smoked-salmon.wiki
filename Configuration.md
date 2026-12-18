# smoked-salmon Configuration Options

The configuration file uses [TOML](https://toml.io/) format.

**Config file location (platform-dependent):**
- **Linux**: `~/.config/smoked-salmon/config.toml`
- **Windows**: `%USERPROFILE%\AppData\Local\smoked-salmon\config.toml`
- **macOS**: `~/Library/Application Support/smoked-salmon/config.toml`

A `config.toml` placed in the project root directory (for development purposes) will take precedence over the user config directory.

When the `SALMON_CONFIG_DIR` environment variable is set and `$SALMON_CONFIG_DIR/config.toml` exists, salmon uses that file. The Docker image sets it to `/config` (since 0.15.0).

With no config, in a terminal, salmon asks for your two folders, your trackers and their cookies (and API keys), writes a short `config.toml` and offers a connection check (since 0.21.0). Without a terminal (Docker without `-it`), it copies the short template and says what to fill in. `salmon checkconf --reset` replaces your config with the short template, after backing up the current one.

The short template (`config.default.toml`) holds only what a new user usually sets. Every setting is documented, commented out with its default, in `config.reference.toml`, shipped beside it (since 0.21.0). Its section headers are not commented, so a key you uncomment always lands in the right section.

Since 0.21.0 some keys moved or were renamed: an old name still works in 0.21 with a warning, and stops salmon from 0.22.0. See [Upgrading to 0.21](https://github.com/smokin-salmon/smoked-salmon/wiki/Upgrading-to-0.21).

Use `salmon checkconf` to verify tracker connections after editing your config. It starts by printing which config file it reads.

Since 0.17.0, salmon names every config key it does not know at startup, with the file it is in, and ignores it: `Unknown config key tracker.dic.remove_source_dir in /path/config.toml: ignored. Did you mean upload.formatting.remove_source_dir (under [upload.formatting])?`. The usual cause is uncommenting a setting from the template without uncommenting its section header (`# [upload.formatting]`): TOML then puts the key under the section above it. Uncomment the header too, or move the key under its section.

Use `salmon health` to check that all required CLI dependencies are installed.

---

## Directory Settings `[directory]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `download_directory` | Path | **Required** | Where salmon puts the album it uploads, under its new name, and the conversions it makes. With a torrent client on the same machine, the folder it seeds from; with an rclone seedbox, a local working folder that is copied to the seedbox and never seeded. See [Setups](https://github.com/smokin-salmon/smoked-salmon/wiki/Setups). |
| `dottorrents_dir` | Path | **Required** | Directory where `.torrent` files are saved after upload. Can be a watch folder for your torrent client. |
| `cross_upload_dottorrents_dir` | Path | `null` | Where `salmon cross-upload` saves its `.torrent` files. A cross-upload uses the first set of: the tracker's `cross_upload_dottorrents_dir`, this key, the tracker's `dottorrents_dir`, then `dottorrents_dir`, so this key outranks a tracker's own `dottorrents_dir` for a cross-upload. `salmon up` is not affected. Since 0.24.0. |
| `hardlinks` | Boolean | `true` | Use hardlinks instead of file copies when moving files to `download_directory`. Requires source and destination to be on the same filesystem volume. Set to `false` to use standard copies. With hardlinks on, the folder salmon renamed shares its files with the folder it came from, so running `salmon up` again on it stops at the rename (since 0.19.0): use `salmon cross-upload` to upload that album to another tracker. |
| `library_dirs` | List[Path] | `[]` | Curated music folders salmon must never change or delete (e.g. your library). An album inside one is copied (a real copy, never a hardlink) into `download_directory` before anything touches it, and the upload uses the copy. Each entry must exist, must not contain `download_directory`, `dottorrents_dir` or `tmp_dir`, and must not be inside `download_directory` or `tmp_dir`. Since 0.15.0. Set or not, an album that shares files with another folder (a file with a second hardlink, or a symlink, as when a torrent client's folder is hardlinked into your music folder) is copied the same way, and `salmon compress` and the integrity check's sanitize refuse it (since 0.19.0). An entry also matches the same folder given in another case on a case-insensitive volume, or reached through a second mount (since 0.19.0). To seed your library where it is instead, leave `library_dirs` unset: see [Setups](https://github.com/smokin-salmon/smoked-salmon/wiki/Setups#4-seeding-your-library-as-it-is). |
| `tmp_dir` | Path | `null` | If set, spectrals are generated in this directory instead of inside the album folder. Useful for generating spectrals on a fast SSD. |
| `clean_tmp_dir` | Boolean | `false` | If `true`, all files inside `tmp_dir` are deleted at startup. Only has effect when `tmp_dir` is set. **Use with caution**: all contents of `tmp_dir` will be removed. Since 0.20.0, nothing is cleaned while another salmon runs (a `salmon web` job, another CLI run, also in another container sharing the folder): it says "Another salmon is running: not cleaning tmp_dir." Where salmon cannot lock `tmp_dir` (Windows, a filesystem without file locks), it removes only what has not changed for 24 hours, so a salmon idle that long can lose its files. |

---

## Image Upload Settings `[image]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `image_uploader` | String | `"catbox"` | Default host for general image uploads. Options: `catbox`, `imgbox`, `imgbb`, `ptscreens`, `oeimg`, `ra`. |
| `cover_uploader` | String | `"catbox"` | Host for cover image uploads. Same options as above. Can be overridden per tracker, see below. |
| `specs_uploader` | String | `"catbox"` | Host for spectral image uploads. Same options as above, except `ra`. Can be overridden per tracker, see below. |
| `ptscreens_key` | String | Required for ptscreens | PTScreens API key. Log into ptscreens → Settings → API. |
| `oeimg_key` | String | Required for oeimg | OEImg API key. Log into oeimg → Settings → API. |
| `imgbb_key` | String | Required for imgbb | ImgBB API key. Log into imgbb → About → API. |
| `ra_key` | String | Required for ra | Ra API key. Log into Ra → Settings → API keys. |
| `catbox_userhash` | String | `null` | Optional. Your catbox.moe userhash (catbox.moe → My Account): images go to your catbox account instead of being uploaded anonymously. Hidden in what `salmon web` shows, like the other image host keys. Since 0.20.0. |
| `default_spectral_ids` | String | `null` | Default answer to "What spectral IDs would you like to upload?": `"*"` all, `"+"` a random selection, `"0"` none. Unset: salmon picks a default from context. |
| `remove_auto_downloaded_cover_image` | Boolean | `false` | Remove the cover file salmon added to the folder (downloaded from the metadata source, or taken from the FLACs' embedded front cover when there was nothing to download) once it is uploaded. Scene uploads always remove it. |
| `embed_missing_cover` | Boolean | `true` | Embed the folder's cover in every FLAC that has no picture, before the torrents are made, shrunk to a JPEG under RED's 1 MiB limit when it is too big (transparency becomes white). A missing cover is downloaded from the metadata first. FLACs that already have a picture, and the cover file itself, are never changed; scene releases are never touched. `false` keeps the files as they are. Since 0.21.0, on by default (it was `auto_compress_cover`, off by default). |
| `strip_oversized_pictures` | Boolean | `true` | Before an upload, remove the embedded pictures from FLACs whose pictures plus padding exceed RED's 1 MiB limit, keeping 8 KiB of padding and saving the front cover as `cover.jpg`/`cover.png` if the folder has no cover file. The audio is not changed and scene releases are never touched. `false` only lists the files. Since 0.14.0. |

> **Notes:**
> - `catbox` and `imgbox` do not require an API key. `catbox_userhash` only puts catbox uploads in your account.
> - When the folder has no cover file and the metadata source has none (or the download fails), salmon uses the front cover embedded in the FLACs (since 0.14.0).
> - **ptpimg** has shut down and was removed in 0.11.0. A config still set to `ptpimg` stops at startup with a message asking you to choose another host.
> - **Ra** ([thesungod.xyz](https://thesungod.xyz)) is invite-only, but the images it hosts are public, so they display on every tracker. Its owner asks that it not be used for spectrals, so `specs_uploader = "ra"` is refused.

### Per-Tracker Image Hosts `[image.red]`, `[image.ops]`, `[image.dic]`

Optional. Each setting in these sections overrides the `[image]` setting of the same name, for
uploads to that tracker only; unset ones use `[image]`. When several trackers share a host, the
image is uploaded once and reused.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cover_uploader` | String | `null` | Cover host for this tracker. Same options as `[image]`, plus `red`. |
| `specs_uploader` | String | `null` | Host for the spectrals in this tracker's description and lossy master reports. Same options as `[image]` `specs_uploader`. Since 0.15.0. |
| `image_uploader` | String | `null` | Host for description images for this tracker. `salmon up` uploads none yet; for now it is the default host of `salmon images up -t <tracker>`. Since 0.15.0. |

`red` is RED's own image host. Its images only display on RED and OPS, so it is only accepted under
`[image.red]` or `[image.ops]`, never in `[image]`, and never for spectrals. It authenticates with
`[tracker.red] api_key`, which must be set.

```toml
[image]
cover_uploader = "catbox"

[image.red]
cover_uploader = "red"

[image.dic]
specs_uploader = "imgbox"
```

---

## Metadata Services `[metadata]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `discogs_token` | String | Required for Discogs | Discogs personal access token. Obtain from [https://www.discogs.com/settings/developers](https://www.discogs.com/settings/developers). |

### Tidal `[metadata.tidal]`

Remove or comment out this entire section to disable Tidal as a metadata source.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `client_id` | String | **Required** | Client ID of your Tidal developer app. See instructions below. |
| `client_secret` | String | **Required** | Client secret of your Tidal developer app. See instructions below. |
| `regions` | List[String] | `["de", "nz", "us", "gb"]` | Tidal storefront regions to search for metadata. |

The old `token` setting no longer works (Tidal retired that API); salmon tells you to switch if it
finds one.

### Qobuz `[metadata.qobuz]`

Qobuz metadata works without an account: salmon reads the public album page (since 0.15.0). Set both `app_id` and `user_auth_token` to use the Qobuz API instead (faster, and needed for Qobuz search).

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `app_id` | String | `null` | Qobuz application ID. See instructions below. |
| `user_auth_token` | String | `null` | Qobuz user authentication token. See instructions below. |
| `no_genres_from_qobuz` | Boolean | `false` | Set to `true` to ignore genres returned by Qobuz. Useful when Qobuz returns non-English genre names. |

### Apple Music `[metadata.apple_music]`

This section is optional. Remove or comment it out to use the default storefronts.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `storefronts` | List[String] | `["us:en-US", "jp:ja", "cn:zh-Hans-CN"]` | Apple Music storefronts to search. Format is `"storefront:language"`, e.g. `"us:en-US"`, `"jp:ja"`, `"cn:zh-Hans-CN"`. All storefronts are searched in parallel; results are interleaved by relevance rank. |

### Beatport `[metadata.beatport]`

Optional. With a Beatport account, salmon uses Beatport's API instead of scraping its pages.
Remove the section to disable it. After the first login, salmon keeps its Beatport tokens in
`beatport_auth.json` next to `config.toml`.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `username` | String | `null` | Beatport account username. |
| `password` | String | `null` | Beatport account password. |

### Corrections `[metadata.corrections]`

Optional. Corrections for what a store always gets wrong. salmon applies them once the stores' metadata is combined with the files' own: in `salmon up` and `salmon tag` (a search pick, a pasted link or `--skip-search`), and in salmon web, before the metadata review, so a correction can still be undone there for one release. `salmon descgen` applies them too. Since 0.22.0.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `artists` | Table (String → String) | `{}` | An artist's name and the name salmon writes instead, e.g. `artists = { "Ryuichi Sakamoto" = "坂本龍一" }`. Applied in every role (main, guest, remixer, ...), in the release and in each track. Matched on the whole name, in any case, with outer spaces ignored; accents must match exactly. Names inside titles, such as a remixer's in "(... Remix)", are not changed. salmon refuses to start if a name or replacement is empty, or if one artist is named twice in two cases or spacings. |
| `genres` | Table (String → List[String]) | `{}` | A genre and the genres salmon writes in its place; an empty list drops it, e.g. `genres = { "Jazz contemporain" = ["Jazz"], "Free jazz & Avant-garde" = ["Free Jazz", "Avant-Garde"] }`. Matched as `artists` is, on each genre as the review shows it, the stores' and the files' own (not in manual metadata). The replacements are standardized as any genre is. `blacklisted_genres` still drops a store's genre before this. "Hardcore" is matched before salmon renames it "Hardcore Rock" or "Hardcore Dance". salmon refuses to start if a genre is empty, as a key or a replacement, or one genre is named twice in two cases or spacings. |

A credit that spells the replacement in another case or with other accents can still win, as salmon keeps the spelling with fewer capitals when it merges two spellings of one artist (since 0.25.0, on a tie, the spelling on more tracks). Since 0.25.0, names that differ only by a leading "The", "&" against "and", or punctuation ("The Ahmad Jamal Trio" and "Ahmad Jamal Trio", "JAŸ-Z" and "JAY Z") count as one artist, and so does a name Discogs credits under another spelling on a track. List multiple spellings/capitalization/accents in order to have them all change.

---

## Tracker Settings `[tracker]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `default_trackers` | List[String] | `[]` | Trackers `salmon up` uploads to without `-t`, in this order and without asking, e.g. `["RED", "OPS"]`. After the last one it offers your other trackers if `multi_tracker_upload` is on. Each must be `"RED"`, `"OPS"` or `"DIC"` with its `[tracker.x]` section. Empty: salmon asks which tracker when several are configured. salmon web ticks these on the Upload form when it remembers no earlier choice. Since 0.21.0 (it was `default_tracker`, one tracker). |
| `debug_connection` | Boolean | `false` | Print full HTTP requests and responses from tracker connections (useful for diagnosing login/API issues). Your session cookie, API key, authkey and passkey are shown as `[REDACTED]`. Since 0.21.0 (it was `debug_tracker_connection` under `[upload]`). |

### Per-Tracker Settings

Each tracker uses a subsection: `[tracker.red]`, `[tracker.ops]`, or `[tracker.dic]`.  
Remove a tracker's section entirely to disable it.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `session` | String | Required on DIC | Session cookie for authentication. Since 0.26.0 RED and OPS need it only without an `api_key`: a RED or OPS table with only `api_key` loads, checks and uploads. Without the cookie, the site log is not checked for recent uploads (an upload the search has not indexed yet is not caught as a dupe), the lossy master/WEB report and adding spectrals to a torrent's description are printed for you to do by hand, `salmon report` only previews its text (`--dry-run`), and `salmon cross-upload` from OPS cannot read whether a torrent is approved as lossy, so it asks. `salmon checkconf -t` says `Session cookie: not set`. Log in to the tracker with "Remember Me" checked, open Developer Tools → Application → Cookies, and copy the `session` cookie value. Encoded (`%2F`...) or decoded form both work. On RED, if salmon runs on another machine (a seedbox or remote server), copy the cookie from a login made through that machine's connection, for example a browser using `ssh -D` as a SOCKS proxy: RED ends a session that is used from a second IP, which logs you out everywhere. OPS doesn't do this. |
| `api_key` | String | `null` | Tracker API key, with upload privileges. When set, API requests and uploads use it instead of the session cookie. On RED and OPS it is enough on its own since 0.26.0 (see `session`). Required for the `red` image host. Cross-upload downloads the source `.torrent` through the API when it is set. A key without the Requests scope makes salmon skip the request search, saying why (since 0.26.0). DIC takes no API keys: since 0.15.0 `[tracker.dic] api_key` is ignored with a warning, and DIC uses the session cookie. |
| `dottorrents_dir` | Path | `null` | Tracker-specific `.torrent` output directory. Overrides the global `dottorrents_dir` for this tracker only. |
| `cross_upload_dottorrents_dir` | Path | `null` | `salmon cross-upload`'s own `.torrent` folder for this tracker. Outranks every other folder for a cross-upload (see `cross_upload_dottorrents_dir` under `[directory]`). Since 0.24.0. |
| `download_directory` | Path | `null` | Where this tracker's music data goes and is seeded from. Unset: `[directory] download_directory`. It is created on first write; it may be inside `[directory] download_directory`, but not inside a `library_dirs` entry or hold one, nor be inside `tmp_dir` with `clean_tmp_dir` on. `salmon up` renames the album into the first tracker's folder, and moves it into the next tracker's when the first refuses the release (on one filesystem only). Each later tracker's folder, and `salmon cross-upload`'s target folder, gets the album hardlinked or copied, as `[directory] hardlinks` says; a conversion is encoded once and placed the same way. A folder already there is never replaced or merged: for the first tracker the run stops, a later tracker is skipped, and `salmon cross-upload` skips that release. Since 0.26.0. |

**Supported trackers:**

| Code | Site | URL |
|------|------|-----|
| `RED` | Redacted | `https://redacted.sh` |
| `OPS` | Orpheus | `https://orpheus.network` |
| `DIC` | DICmusic | `https://dicmusic.com` |

---

## Seeding Settings `[[seedbox]]`

Multiple seedbox entries can be defined as a TOML array of tables (using `[[seedbox]]` repeated for each entry). Remove or comment out this section entirely to disable seedbox functionality. For a full example of each setup (client on the same machine, remote seedbox, library albums), see [Setups](https://github.com/smokin-salmon/smoked-salmon/wiki/Setups).

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `name` | String | `""` | Descriptive name for this seedbox entry (used in log output). |
| `enabled` | Boolean | `true` | `false` skips this seedbox entry. Before 0.13.0 the setting was ignored. |
| `url` | String | `""` | For `rclone` type: the rclone remote name (as shown by `rclone listremotes`). For `local` type: not used. |
| `type` | String | `"local"` | `"local"`: salmon copies nothing, the client reads the files where salmon left them. `"rclone"`: salmon copies the release to the remote with rclone, then adds the torrent. If the copy fails, the torrent is not added to that client. |
| `directory` | String | `""` | The save path given to the torrent client. For `rclone`, also the folder on the remote that each release is copied into (`<url>:<directory>/<folder name>`); `--sftp-path-override` in `extra_args` changes the path given to the client (`"@/volume3"` puts `/volume3` in front of it). For `local`, leave it empty to use `download_directory`. See [Setups](https://github.com/smokin-salmon/smoked-salmon/wiki/Setups). |
| `trackers` | List[String] | `[]` | Trackers whose uploads go to this seedbox, e.g. `["RED"]`. Empty sends every tracker's uploads here. Since 0.15.0. |
| `flac_only` | Boolean | `false` | If `true`, only FLAC uploads are sent to this seedbox; transcoded MP3 formats are skipped. |
| `extra_args` | List[String] | `[]` | Extra arguments passed directly to the `rclone copy` command. Example: `["--checksum", "-P", "--sftp-path-override", "@/volume3"]`. Values that may be secrets are shown as `[REDACTED]` in salmon's output. |
| `torrent_client` | String | `""` | Torrent client connection URL in libtc format (see below). |
| `label` | String | `""` | Category/label applied to torrents in the download client. |
| `cross_upload_label` | String | unset | Label for the torrents `salmon cross-upload` adds on this seedbox. Unset, they get `label`. `salmon up` always uses `label`. Since 0.24.0. |
| `add_paused` | Boolean | `false` | If `true`, torrents are added to the client in paused state. |
| `remove_local_after_copy` | Boolean | `false` | rclone only. After `salmon up`, remove the release folder from `download_directory` once every seedbox that took it copied it and added its torrents, nothing seeds it from `download_directory`, and every torrent made from it seeds on some seedbox. A `local` seedbox with this key is refused at start. salmon prints each folder it removed, and why it kept any. Leave this off if a torrent client watches `dottorrents_dir` or otherwise seeds from `download_directory`, and if you cross-upload later: `salmon cross-upload` reads the files from `download_directory`. Since 0.21.0. |

`salmon checkconf --seedbox` logs in to each torrent client and lists each rclone remote
(`rclone lsd <remote>:`), so it catches wrong credentials and broken remotes, not only typos.

### Torrent Client URL Formats

| Client | URL Format |
|--------|------------|
| qBittorrent | `qbittorrent+http://username:password@127.0.0.1:8080` |
| Transmission | `transmission+http://username:password@127.0.0.1:9091` |
| Deluge | `deluge://username:password@127.0.0.1:58846` |
| ruTorrent | `rutorrent+http://ADDRESS:9380/plugins/rpc/rpc.php` |

### Example Seedbox Configuration

```toml
[[seedbox]]
name = "my-nas"
enabled = true
url = "nas"              # rclone remote name
type = "rclone"
directory = "/data/torrents/music"
flac_only = false
extra_args = ["--checksum", "-P"]
torrent_client = "qbittorrent+http://admin:password@192.168.1.100:8080"
label = "smoked-salmon"
add_paused = false
```

---

## Upload & Processing Settings `[upload]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `simultaneous_threads` | Integer | `3` | Number of concurrent workers for spectral generation, transcoding, downconverting, and integrity checks. |
| `user_agent` | String | `"salmon uploading tools"` | User-agent string used for HTTP requests. |
| `default_editor` | String | `null` | Text editor for interactive JSON/text editing prompts. Accepts `"nano"`, `"vim"`, `"emacs"`, or any command available in PATH. Leave unset to use the system default. |
| `native_spectrals_viewer` | Boolean | `false` | View spectrals natively instead of the built-in web interface: in the terminal itself when it speaks the Kitty graphics protocol (see `terminal_spectrals_viewer`), else `feh` (Linux), Quick Look (macOS) or the Windows viewer. |
| `terminal_spectrals_viewer` | Boolean | `true` | With `native_spectrals_viewer`, a terminal that speaks the Kitty graphics protocol (kitty, Ghostty, WezTerm) shows the spectrals itself, a track at a time, over SSH too: ← → move between tracks, Enter goes on, q or Esc stops. tmux and screen fall back. `false` opens `feh` / Quick Look instead. (0.22.0) |
| `feh_fullscreen` | Boolean | `true` | Open `feh` in fullscreen mode when viewing spectrals. |
| `prompt_puddletag` | Boolean | `false` | Prompt to open files in PuddleTag for manual tag editing during upload. |
| `log_dupe_tolerance` | Float (0.0–1.0) | `0.5` | Similarity threshold for flagging a recent upload from the site log as a possible duplicate. The titles must also share a word, so a shared artist alone is not enough. |
| `compare_rip_logs` | Boolean | `true` | Before a CD FLAC with a rip log goes into an existing group on RED or OPS, compare its log with the logs of the group's CD FLACs with your track count (every edition), against that tracker's reporting thresholds. Each torrent within them is named as a likely dupe or a likely trump, and salmon asks "Upload anyway?" (default yes; not asked with `-yyy`, nor when the `DUPE RISK` lines already named every one). A CD FLAC of the group with no log is named too, without a request. Only reads, at most 4 requests per tracker per upload; a torrent past that cap is listed as not compared. Not run with `--skip-log-check`. Since 0.26.0. |
| `windows_use_recycle_bin` | Boolean | `true` | On Windows, send deleted files to the Recycle Bin instead of permanent deletion. |
| `multi_tracker_upload` | Boolean | `true` | After the uploads of a run without `-t` (to `default_trackers`, or the tracker salmon asked for), offer to upload to the other configured trackers. Trackers named with `salmon up -t` (or ticked in salmon web) are final, even just one: each is uploaded to, in that order and without asking, and no other is offered (since 0.21.0; before, a single `-t` still offered the others). |
| `update_notification` | Boolean | `true` | Check GitHub for a newer version of smoked-salmon on each run and notify if one is available. |
| `update_notification_verbose` | Boolean | `true` | When an update is available, display the changelog between your local version and the latest release. |
| `yes_all` | Boolean | `false` | Automatically answer "Yes" to all interactive prompts. Enables faster batch uploads but bypasses safety checks. **Use with caution.** Since 0.21.0 it also accepts the retag, rename and folder name questions (the changes are printed first), and answers the spectral IDs question as an empty answer would (`default_spectral_ids`, else a random third, all for a lossy master) instead of all. The folder check's questions (forbidden or invisible characters, `@eaDir`, unapproved extensions) do not take it yet. Since 0.11.0 it does not upload a new group without a cover: that tracker is skipped instead. It never bypasses the Do-Not-Upload lists or OPS's refusal of 16-bit files above 48 kHz, and the lossy-master question is still asked when the frequency analysis finds a lossy encoder's marks. |
| `conversions` | List | `["24bit", "16bit", "320", "V0"]` | The conversions `salmon up` selects by default after a FLAC upload, and makes with `-yyy` or `yes_all`: `"24bit"` and `"16bit"` (lossless downconversions), `"320"` and `"V0"` (MP3). Every possible conversion is still listed at the prompt and can be picked by number. `[]` makes none, without asking (since 0.21.0). `salmon up --conversions` (or the Conversions field in salmon web) overrides it for one run, and is final: salmon makes exactly those and asks nothing about conversions (since 0.21.0). Since 0.17.0. |
| `mqa_check_all_tracks` | Boolean | `true` | Check every FLAC file for an MQA marker before uploading. `false` checks only the first file: faster, but MQA on another track is missed. `--skip-mqa` skips the check. Since 0.14.0 (before, only the first file was checked). |
| `upload_to_seedbox` | Boolean | `true` | Transfer files and inject torrents to configured seedboxes after a successful upload. |
| `torrent_name_normalization` | String | `""` | Normalize file names in generated .torrent files to `"NFC"` or `"NFD"`. The form must match the file names your torrent client seeds. rclone copies names as they are unless `extra_args` has `--local-unicode-normalization`, which converts to NFC only (the destination folder's name too), and a local client on Linux compares names byte for byte. salmon warns when a seedbox gets this tracker's torrents but cannot match the normalized names. Two file names that become the same once normalized are refused before the upload. `""` (or `"none"`) leaves names as they are on disk. |
| `add_decade_tag` | Boolean | `false` | `salmon up` adds the group year's decade (`1990s`) to a new upload's tags, unless the tags would then pass the 200 bytes Gazelle takes for a new group's tags (salmon says so). Cross-uploads copy the source group's tags as they are. Since 0.24.0. |

---

## Search Settings `[upload.search]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `limit` | Integer | `3` | Maximum number of results shown per metadata source during the metadata selection step. |
| `excluded_labels` | List[String] | `["edm comps"]` | Record labels excluded from metadata search results. |
| `blacklisted_genres` | List[String] | `["Soundtrack", "Asian Music"]` | Genres a store gives that salmon leaves out. Each is matched on the whole genre, in any case, as the store's parser gives it: some parsers already split or rename a combined genre (Qobuz's "Pop/Rock" arrives as Pop and Rock), the rest are split after this. Genres read from the files are kept. |
| `preferred_sources` | List[String] | `[]` | Stores whose results are listed first, in this order, and marked "preferred", wherever salmon lists store results (`salmon up`, `salmon metas`, salmon web's question and Search page): any of `"Bandcamp"`, `"MusicBrainz"`, `"Apple Music"`, `"Discogs"`, `"Beatport"`, `"Qobuz"`, `"Tidal"`, `"Deezer"`. The result numbers follow the listing, so the number you type is still the one printed. Since 0.21.0. |
| `skipped_sources` | List[String] | `[]` | Stores salmon never searches for metadata, so never shows: the same names. A store cannot be in both lists. Since 0.21.0. |

---

## File & Folder Naming `[upload.formatting]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `folder_template` | String | `"{artists} - {title} ({year}) [{source} {format}]"` | Template for the output folder name. See [Template Keys](#template-keys) below. The name must be one folder: since 0.19.0 a name holding `/`, an empty name, `.`, `..`, or a name with no visible character is refused. |
| `file_template` | String | `"{tracknumber}. {artist} - {title}"` | Template for individual audio file names. See [Template Keys](#template-keys) below. |
| `remove_source_dir` | Boolean | `false` | Delete the folder you started from when the run ends, after an upload. A run that uploads nothing, or is aborted, keeps it. Since 0.21.0 (before, it was deleted at the folder rename, so a run stopped later left the album only under its new name). `salmon tag` removes it when it has renamed the folder. Never applies to an album in `library_dirs`, to one that shares files with another folder through a hardlink or symlink (since 0.19.0), to the folder given to `--skip-flac-upload`, or to a `--dry-run`: all of these work on a copy. Since 0.17.0 salmon says when it removes the folder, and why when it keeps it. The renamed folder in `download_directory` is never removed, even after an rclone seedbox copy. See [Setups](https://github.com/smokin-salmon/smoked-salmon/wiki/Setups). |
| `split_multi_disc_into_folders` | Boolean | `true` | Multi-disc releases: `true` puts each disc's tracks in its own folder (`CD01`, `CD02`; `LP01` for vinyl, `Part01` otherwise). `false` keeps every track in the release folder, numbered `<disc>.<track>` (`1.01`, `2.01`) through `{tracknumber}`, and adds the disc number to the other files moved out of a disc folder (`rip.2.log`). |
| `no_artist_in_filename_if_only_one_album_artist` | Boolean | `true` | When all tracks share the same album artist, use `one_album_artist_file_template` instead of `file_template`. |
| `one_album_artist_file_template` | String | `"{tracknumber}. {title}"` | Alternative file name template used when all tracks share a single album artist. |
| `lowercase_cover` | Boolean | `true` | Rename `Cover.jpg` / `Cover.png` to `cover.jpg` / `cover.png`. |
| `various_artist_threshold` | Integer | `4` | When the number of main artists reaches this threshold, replace the artist string with `various_artist_word`. The `ARTISTS` tag still lists each artist by name. |
| `various_artist_word` | String | `"Various"` | The word used to represent multiple artists when the threshold is exceeded. |
| `album_artists_when_various` | Boolean | `false` | Since 0.26.0 a retag writes an `ALBUMARTISTS` tag in FLAC and MP3 files (and MP3s made from them), one value per main artist of the album, beside the joined `ALBUMARTIST`, so library servers such as Navidrome list the album under each artist. M4A files get none. On a various artists album (`various_artist_threshold` reached) it is left out, and removed from a file that has one; `true` writes every main artist into it there too. `ALBUMARTIST` and the folder name stay `various_artist_word` either way. |
| `blacklisted_substitution` | String | `"_"` | Character used to replace OS-reserved characters (`:`, `?`, `*`, etc.) in file and folder names. |
| `colon_as_dash` | Boolean | `true` | A subtitle colon (a colon followed by a space) becomes ` - ` in folder and file names: `Tin Cup: The Movie Soundtrack` gives `Tin Cup - The Movie Soundtrack`. Other colons (`12:34`, `Re:Stage`) get `blacklisted_substitution`. `false` uses `blacklisted_substitution` for every colon, as before 0.25.0 (`Tin Cup_ The Movie Soundtrack`). `fullwidth_replacements` wins when it is on. Since 0.25.0. |
| `guests_in_track_title` | Boolean | `false` | If `true`, guest artists are appended to the track title (e.g. `Song Title (feat. Guest)`) instead of the artist field. The `ARTISTS` tag lists them either way. |
| `strip_useless_versions` | Boolean | `true` | Remove redundant version descriptors like "Original Mix" from track titles. Since 0.25.0 it applies to every store's title (before, only Deezer's and Tidal's), so a Beatport or Discogs "(Original Mix)" goes too, and a trailing "(feat. X)" goes when the track already credits everyone it names as a main artist or guest. A "(feat. X)" naming someone the track doesn't credit, or credits only as producer, composer or remixer, stays, as the title is then the only place they appear. |
| `strip_ep_from_title` | Boolean | `true` | Remove a bare "EP" that ends a release title (`Space EP` becomes `Space`). `false` keeps it, as it is often part of the release's name. A store's own marker (`Space - EP`, `Space (EP)`) is removed either way, and an "EP" inside a title (`The EP Sessions`) is kept either way. Since 0.19.0. Since 0.25.0, a store's `(Single)`, `[Single]` or ` - Single` is removed too and makes the release type Single, while a bare "Single" ending a title (`Forever Single`) is kept; this does not depend on the setting. |
| `add_edition_title_to_album_tag` | Boolean | `true` | Append the edition title (e.g. "Remastered") to the album tag (e.g. `Album (Remastered)`). |
| `review_as_comment_tag` | Boolean | `true` | Write the album review/comment into the `comment` tag of each audio file. Under `[upload.formatting]` since 0.21.0 (it was under `[upload.description]`). |
| `empty_track_comment_tag` | Boolean | `true` | Clear the per-track `comment` tag before upload. Under `[upload.formatting]` since 0.21.0 (it was under `[upload.description]`). |
| `fullwidth_replacements` | Boolean | `false` | Replace OS-reserved characters with their Unicode fullwidth equivalents (e.g. `:` → `：`) in descriptions and file names, instead of using `blacklisted_substitution`. Under `[upload.formatting]` since 0.21.0 (it was under `[upload.description]`). |

### Template Keys

**Folder template** (`folder_template`) supports these keys:

| Key | Description |
|-----|-------------|
| `{artists}` | Compiled main artist string (respects `various_artist_threshold`) |
| `{title}` | Album title |
| `{year}` | Year of this edition |
| `{group_year}` | Year of the original release |
| `{edition_title}` | Edition title (e.g. "Deluxe Edition", "Remastered"), omitted if empty |
| `{label}` | Record label, omitted if empty |
| `{catno}` | Catalog number, omitted if empty |
| `{rls_type}` | Release type (e.g. "Album", "EP", "Single") |
| `{upc}` | UPC/EAN barcode, omitted if empty |
| `{source}` | Media source (e.g. "WEB", "CD", "Vinyl") |
| `{format}` | Audio format string (e.g. "FLAC", "24bit FLAC", "MP3 V0", "MP3 320") |
| `{resolution}` | `24-96`, `16-48` and so on for lossless files that are not 16bit/44.1kHz; blank for lossy files, 16/44.1, and releases with mixed bit depths or sample rates. Pair it with `{source}` rather than `{format}`, which already says `24bit FLAC`: e.g. `[{source} FLAC {resolution}]`. Since 0.15.0. |

A key the release has no value for is left out with one space beside it, and its brackets only when nothing else is left inside them: with no catalog number, `[{catno}]` disappears whole, and `[{source} {catno}]` gives `[CD]` (since 0.24.0; before, `[CD`, so older configs gave such a key a bracket group of its own). A separator you put inside the group stays: `[{source} - {catno}]` gives `[CD -]`. A literal brace is doubled: `[{source} {format}] {{{catno}}}` gives `[CD FLAC] {82876 88125 2}`, and `[CD FLAC]` for a release without a catalog number.

**File template** (`file_template`) supports these keys:

| Key | Description |
|-----|-------------|
| `{tracknumber}` | Track number, zero-padded to 2 digits (3 for 100 tracks or more). With `split_multi_disc_into_folders = false`, `<disc>.<track>` (`1.01`, `2.01`). |
| `{artist}` | Track artist string |
| `{title}` | Track title |
| `{isrc}` | ISRC code, omitted if empty |

---

## Description & Tagging Options `[upload.description]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `bitrates_in_t_desc` | Boolean | `false` | Include per-track bitrate information in the torrent description. |
| `include_tracklist_in_t_desc` | Boolean | `false` | Include a full tracklist with timestamps in the torrent description. |
| `copy_uploaded_url_to_clipboard` | Boolean | `false` | Copy the torrent permalink or spectral URLs to the clipboard after upload. **Do not enable over SSH.** |
| `icons_in_descriptions` | Boolean | `true` | Include source-specific icons in the release description (e.g. Bandcamp, Qobuz logos). |
| `artist_tags_in_tracklist` | Boolean | `false` | Wrap artist names in `[artist][/artist]` BBCode in the group description's tracklist. |
| `lma_comment_in_t_desc` | Boolean | `false` | Include the full Lossy Master Approval report text in the release description. Under `[upload.description]` since 0.21.0 (it was under `[upload.compression]`). |
| `templates_dir` | Path | `""` | A folder of your own description templates (Jinja2), as a full path or `~/...` (`/config/templates` in Docker). A file in it named like one of salmon's replaces it: `group_description.bbcode.j2`, `torrent_description.bbcode.j2`, `links.bbcode.j2` or `spectrals.bbcode.j2`. Copy the one you want to change from `salmon/data/templates` and edit it; templates you don't copy stay salmon's, and other `.j2` files there are your own partials for `include` or `import`. The variables, filters and rules are in [docs/description-templates.md](https://github.com/smokin-salmon/smoked-salmon/blob/master/docs/description-templates.md). salmon's upload footer is always added after the torrent description. `""` uses salmon's own. Since 0.26.0. |

---

## Compression Settings `[upload.compression]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `flac_compression_level` | Integer (0–8) | `8` | FLAC encoder compression level. Higher values produce smaller files but take longer to encode. |
| `compress_spectrals` | Boolean | `true` | Compress spectral PNG images with oxipng before uploading: `pyoxipng`, or the `oxipng` program when `pyoxipng` is not installed. On Python 3.14, which `pyoxipng` does not support, spectrals are uploaded uncompressed unless the `oxipng` program is on your PATH (see [Installation](https://github.com/smokin-salmon/smoked-salmon/wiki/Installation)). |
| `use_upc_as_catno` | Boolean | `true` | Use the UPC/EAN barcode as the catalog number when no catalog number is found in metadata. |

---

## Upload Scripts `[upload.scripts]`

Programs of yours that `salmon up` (and an upload from salmon web) runs on the album folder. Since 0.26.0; with neither set, nothing changes. Each is a list: the program, as a full path (`~` works) or a name on your PATH, then its arguments. The folder's full path is added as the last one: `pre_torrent = ["python3", "~/checksums.py"]` runs `python3 ~/checksums.py "/music/Artist - Album"`.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `pre_upload` | List[String] | `[]` | Runs before salmon reads or changes anything, and may change anything in the folder. That is your own folder, unless the album is in `library_dirs` or hardlinked elsewhere (then it is salmon's copy). If the script makes a backup, let it copy the files: one that hardlinks them stops the upload. |
| `pre_torrent` | List[String] | `[]` | Runs when everything else is done: once on the album, after the "upload the torrent?" question and before the first image or torrent goes up, and once on each conversion the run makes. It may add, rename or change any file but the audio: if an audio file changed (its tags too), that folder is not uploaded. A conversion already there is left alone. |

- A script that fails (any exit code but 0) stops the upload, or leaves its conversion out; salmon first asks whether to run it again, except with `-yyy`. It gets no input and starts in an empty folder, so give full paths in its arguments.
- Its environment has `SALMON_STAGE` (`pre_upload` or `pre_torrent`), `SALMON_SOURCE` (in `pre_upload` only with `-s`), and in `pre_torrent` `SALMON_FORMAT` and `SALMON_ENCODING`, plus `SALMON_CONVERSION` (`24bit`, `16bit`, `320` or `V0`) on a conversion. A dry run runs the scripts on its copy, with `SALMON_DRY_RUN=1`. Scene releases skip both.
- An album that gets no torrent (`--skip-flac-upload`, cross-upload, only the missing formats) is left alone and the script runs on its new conversions. If the run can go on to another tracker, `pre_torrent` runs on the album, as that tracker may still take it: name the one tracker with `-t` to avoid that.
- Write it so that running it again on the same folder does no harm. With `remove_source_dir` on, a folder holding the only original of a file `pre_torrent` edited is kept.
- In Docker, the program and all it needs must be in the container. On Windows, name `python` or `powershell` as the program: `.bat` and `.cmd` files are refused.

## Request Handling `[upload.requests]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `check_requests` | Boolean | `true` | Search the tracker for open requests that match the release being uploaded. |
| `always_ask_for_request_fill` | Boolean | `false` | Always prompt for a request ID/URL, even when no matching requests are found automatically. |
| `check_recent_uploads` | Boolean | `true` | Check the tracker's recent upload history for possible duplicate releases before uploading. |
| `confirm_new_group` | Boolean | `false` | Ask "upload to an existing group?" even when the group search and the recent-uploads check both ran and found nothing. With `false`, salmon prints `No group found on RED: new group` and goes on; the question is still asked when either check found something or could not run. Since 0.21.0 (before, it was always asked). |
| `last_minute_dupe_check` | Boolean | `false` | Perform an additional duplicate check immediately before submitting the upload. |

---

## Spectrals Viewer Settings `[upload.spectrals_viewer]`

This section was `[upload.web_interface]` before 0.21.0; the old name still works in 0.21 with a warning.

The spectrals web page is started by `up` when it reaches spectral review (unless
`native_spectrals_viewer` is on), and stopped when you continue. It is not `salmon web`, the browser
interface, whose settings are under [`[web]`](#salmon-web-settings-web).

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | String | `"0.0.0.0"` | Address the web server binds to. Use `"127.0.0.1"` to only allow access from the same machine. |
| `port` | Integer | `55110` | Port for the spectrals page. Must be between 1 and 65535. |
| `display_host` | String | `"localhost"` | Host used in the printed link (`http://<display_host>:<port>/spectrals`). Set it to the server's address when salmon runs on another machine or in Docker, or to `""` to use `host`. |

---

## salmon web Settings `[web]`

Optional. Used by `salmon web`, the browser interface (see [Web Interface](https://github.com/smokin-salmon/smoked-salmon/wiki/Web-Interface)). A config without `[web]`
gets these defaults.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | String | `"127.0.0.1"` | Address to listen on. Any address but loopback requires a token. `--host` overrides it. |
| `port` | Integer | `55155` | Port to listen on. `--port` overrides it. |
| `token` | String | unset | Login token, at least 32 characters. `SALMON_WEB_TOKEN` wins over it. Unset on loopback: a new one is made at each start and printed in a login link. |
| `allowed_hosts` | List | `[]` | Names or addresses your browser uses to reach salmon web, besides the loopback names and the bind address; any other `Host` is refused. Example: `["seedbox.lan", "192.168.1.20"]`. |
| `max_jobs` | Integer | `2` | How many jobs run at once (at least 1); the others wait in line. |

---

## AI Metadata Review `[upload.ai_review]`

Optional. After salmon combines the metadata sources, an OpenAI-compatible model reviews the result
and suggests corrections, which you can accept or reject. `up --skip-initial-review` skips the manual
review before the AI one, and `up --apply-ai-suggestions` applies its suggestions automatically.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | Boolean | `false` | Turn AI review on. |
| `api_key` | String | `null` | API key; required when `enabled` is `true`. |
| `base_url` | String | `null` | API base URL, for an OpenAI-compatible provider (default: OpenAI). |
| `model` | String | `"gpt-5.4-2026-03-05"` | Model to use. |
| `reasoning_effort` | String | `"medium"` | `"low"`, `"medium"`, `"high"` or `"xhigh"`. |
| `use_web_search` | Boolean | `true` | Let the model search the web to check the metadata. |
| `timeout_seconds` | Integer (5–1800) | `45` | Request timeout. Raise it for high reasoning effort with web search. |
| `background` | Boolean | `false` | Run the request in background mode and poll for the result. |

---

## Proxy `[proxy]`

Optional. Send requests through a proxy, for every service or only for some. Without a `[proxy]`
section, or with an empty one, salmon connects directly.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `url` | String | `null` | Proxy for every service below that has no setting of its own. |

`[proxy.services]` takes one key per service, which overrides `url` for that service; an empty
string (`""`) connects it directly:

- Trackers: `red`, `ops`, `dic`
- Metadata sources: `qobuz`, `tidal`, `bandcamp`, `deezer`, `beatport`, `discogs`, `apple_music`, `musicbrainz` (also the Cover Art Archive's image list; since 0.25.0)
- Image hosts: `catbox`, `imgbb`, `oeimg`, `ptscreens`, `ra` (the `red` image host uses the `red` tracker setting)

Format: `scheme://[user:password@]host:port`, with scheme `http`, `socks4`, `socks4a`, `socks5` or
`socks5h`. Percent-encode special characters in the user and password (`@` is `%40`, `/` is `%2F`).
The proxy resolves the site names, so `socks4` works as `socks4a` and `socks5` as `socks5h`. An
`http` proxy carries HTTPS through CONNECT; a proxy reached over TLS itself (`https://`) is not supported.

Not proxied: the imgbox image host, cover image downloads, the AI review, torrent
clients and seedboxes, and the check for a new salmon version.

Since 0.25.0, MusicBrainz follows `url` like the other metadata sources, and no longer follows the `HTTP_PROXY`,
`HTTPS_PROXY` and `NO_PROXY` environment variables or the system's proxy settings. To keep it direct, set
`musicbrainz = ""` under `[proxy.services]`.

```toml
# Everything through one proxy, except Bandcamp
[proxy]
url = "socks5://user:password@host:port"

[proxy.services]
bandcamp = ""
```

```toml
# Only Qobuz through a proxy
[proxy.services]
qobuz = "http://host:port"
```

---

## How to Get API Tokens

### Qobuz `app_id` and `user_auth_token`

1. Create or log in to your account at [https://www.qobuz.com/](https://www.qobuz.com/).
2. Open the [Qobuz Web Player](https://play.qobuz.com/) in your browser.
3. Open Developer Tools (F12 or right-click → Inspect).
4. Go to the **Network** tab and reload the page.
5. Filter requests or look for an API call containing `/user/login` or `/auth`.
6. In the **Request Headers**, look for:
   - `X-App-Id` → this is your `app_id`
   - `X-User-Auth-Token` → this is your `user_auth_token`
7. Copy these values into `[metadata.qobuz]` in your `config.toml`.

Without `app_id` and `user_auth_token`, salmon reads Qobuz's public album pages instead, and Qobuz search is not available.

### Tidal `client_id` and `client_secret`

Tidal retired the API that used the `X-Tidal-Token` from the web player, so a `token` no longer works.
salmon uses Tidal's developer API instead, with the client-credentials flow. This needs salmon
0.11.0 or later; in 0.10.1 and earlier, Tidal metadata does not work.

1. Log in at [https://developer.tidal.com](https://developer.tidal.com) with your Tidal account (free).
2. In the developer dashboard, create an app.
3. Copy the app's client ID and client secret into `[metadata.tidal]` in your `config.toml`:
   ```toml
   [metadata.tidal]
   client_id = 'your-client-id'
   client_secret = 'your-client-secret'
   ```
4. Delete the old `token` line, and run `salmon checkconf -m` to test the connection.

Removing the entire `[metadata.tidal]` section disables Tidal metadata.

### Tracker Session Cookie

1. Log in to the tracker website in your browser with **"Remember Me"** checked.
2. Open Developer Tools (F12).
3. Go to **Application** (Chrome) or **Storage** (Firefox) → Cookies → tracker domain.
4. Find and copy the `session` cookie value.
5. Paste it into the relevant `[tracker.red]`, `[tracker.ops]`, or `[tracker.dic]` section.

> Session cookies expire periodically. If you get login errors, run `salmon checkconf` and re-fetch your session cookie.