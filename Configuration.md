# smoked-salmon Configuration Options

The configuration file uses [TOML](https://toml.io/) format.

**Config file location (platform-dependent):**
- **Linux**: `~/.config/smoked-salmon/config.toml`
- **Windows**: `%USERPROFILE%\AppData\Local\smoked-salmon\config.toml`
- **macOS**: `~/Library/Application Support/smoked-salmon/config.toml`

A `config.toml` placed in the project root directory (for development purposes) will take precedence over the user config directory.

On first run, smoked-salmon will offer to create a `config.default.toml` template in the config directory. Copy it to `config.toml` and edit as needed:
```bash
cp ~/.config/smoked-salmon/config.default.toml ~/.config/smoked-salmon/config.toml
```

Use `salmon checkconf` to verify tracker connections after editing your config.
Use `salmon health` to check that all required CLI dependencies are installed.

---

## Directory Settings `[directory]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `download_directory` | Path | **Required** | Directory where files are copied/hardlinked after upload. Usually the seeding folder for your torrent client. |
| `dottorrents_dir` | Path | **Required** | Directory where `.torrent` files are saved after upload. Can be a watch folder for your torrent client. |
| `hardlinks` | Boolean | `true` | Use hardlinks instead of file copies when moving files to `download_directory`. Requires source and destination to be on the same filesystem volume. Set to `false` to use standard copies. |
| `tmp_dir` | Path | `null` | If set, spectrals are generated in this directory instead of inside the album folder. Useful for generating spectrals on a fast SSD. |
| `clean_tmp_dir` | Boolean | `false` | If `true`, all files inside `tmp_dir` are deleted at startup. Only has effect when `tmp_dir` is set. **Use with caution** — all contents of `tmp_dir` will be removed. |

---

## Image Upload Settings `[image]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `image_uploader` | String | `"ptpimg"` | Default host for general image uploads. Options: `ptpimg`, `ptscreens`, `oeimg`, `catbox`, `imgbb`, `imgbox`. |
| `cover_uploader` | String | `"ptpimg"` | Host for cover image uploads. Same options as above. |
| `specs_uploader` | String | `"ptpimg"` | Host for spectral image uploads. Same options as above. |
| `ptpimg_key` | String | Required for ptpimg | PTPImg API key. Log into ptpimg, open Developer Tools → Elements tab, and search for `api_key`. |
| `ptscreens_key` | String | Required for ptscreens | PTScreens API key. Log into ptscreens → Settings → API. |
| `oeimg_key` | String | Required for oeimg | OEImg API key. Log into oeimg → Settings → API. |
| `imgbb_key` | String | Required for imgbb | ImgBB API key. Log into imgbb → About → API. |
| `remove_auto_downloaded_cover_image` | Boolean | `false` | Remove cover images that were automatically downloaded into the source folder during the upload process. |
| `auto_compress_cover` | Boolean | `false` | Automatically compress cover images (including embedded covers in audio files) before uploading. |

> **Note:** `catbox` and `imgbox` do not require an API key.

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

### Qobuz `[metadata.qobuz]`

Remove or comment out this entire section to disable Qobuz as a metadata source.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `app_id` | String | **Required** | Qobuz application ID. See instructions below. |
| `user_auth_token` | String | **Required** | Qobuz user authentication token. See instructions below. |
| `no_genres_from_qobuz` | Boolean | `false` | Set to `true` to ignore genres returned by Qobuz. Useful when Qobuz returns non-English genre names. |

### Apple Music `[metadata.apple_music]`

This section is optional. Remove or comment it out to use the default storefronts.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `storefronts` | List[String] | `["us:en-US", "jp:ja", "cn:zh-Hans-CN"]` | Apple Music storefronts to search. Format is `"storefront:language"`, e.g. `"us:en-US"`, `"jp:ja"`, `"cn:zh-Hans-CN"`. All storefronts are searched in parallel; results are interleaved by relevance rank. |

---

## Tracker Settings `[tracker]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `default_tracker` | String | `null` | Code of the default tracker to use when not specified with `-t`. Options: `"RED"`, `"OPS"`, `"DIC"`. If unset and multiple trackers are configured, you will be prompted to choose. |

### Per-Tracker Settings

Each tracker uses a subsection: `[tracker.red]`, `[tracker.ops]`, or `[tracker.dic]`.  
Remove a tracker's section entirely to disable it.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `session` | String | **Required** | Session cookie for authentication. Log in to the tracker with "Remember Me" checked, open Developer Tools → Application → Cookies, and copy the `session` cookie value. |
| `api_key` | String | `null` | API key with uploading privileges (optional; reserved for future use). |
| `dottorrents_dir` | Path | `null` | Tracker-specific `.torrent` output directory. Overrides the global `dottorrents_dir` for this tracker only. |

**Supported trackers:**

| Code | Site | URL |
|------|------|-----|
| `RED` | Redacted | `https://redacted.sh` |
| `OPS` | Orpheus | `https://orpheus.network` |
| `DIC` | DICmusic | `https://dicmusic.com` |

---

## Seeding Settings `[[seedbox]]`

Multiple seedbox entries can be defined as a TOML array of tables (using `[[seedbox]]` repeated for each entry). Remove or comment out this section entirely to disable seedbox functionality.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `name` | String | `""` | Descriptive name for this seedbox entry (used in log output). |
| `enabled` | Boolean | `false` | Whether this seedbox entry is active. |
| `url` | String | `""` | For `rclone` type: the rclone remote name (as shown by `rclone listremotes`). For `local` type: not used. |
| `type` | String | `"local"` | Seedbox type: `"local"` (direct filesystem access) or `"rclone"` (transfer via rclone). |
| `directory` | String | `""` | Destination directory path when adding a torrent to the download client. |
| `flac_only` | Boolean | `false` | If `true`, only FLAC uploads are sent to this seedbox; transcoded MP3 formats are skipped. |
| `extra_args` | List[String] | `[]` | Extra arguments passed directly to the `rclone copy` command. Example: `["--checksum", "-P", "--sftp-path-override", "@/volume3"]`. |
| `torrent_client` | String | `""` | Torrent client connection URL in libtc format (see below). |
| `label` | String | `""` | Category/label applied to torrents in the download client. |
| `add_paused` | Boolean | `false` | If `true`, torrents are added to the client in paused state. |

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
| `native_spectrals_viewer` | Boolean | `false` | Use `feh` (Linux) to view spectrals natively instead of the built-in web interface. |
| `feh_fullscreen` | Boolean | `true` | Open `feh` in fullscreen mode when viewing spectrals. |
| `prompt_puddletag` | Boolean | `false` | Prompt to open files in PuddleTag for manual tag editing during upload. |
| `log_dupe_tolerance` | Float (0.0–1.0) | `0.5` | Similarity threshold for flagging possible log-based duplicate uploads. |
| `windows_use_recycle_bin` | Boolean | `true` | On Windows, send deleted files to the Recycle Bin instead of permanent deletion. |
| `multi_tracker_upload` | Boolean | `true` | After completing an upload to one tracker, offer to upload to other configured trackers as well. |
| `debug_tracker_connection` | Boolean | `false` | Print full HTTP responses from tracker connections (useful for diagnosing login/API issues). |
| `update_notification` | Boolean | `true` | Check GitHub for a newer version of smoked-salmon on each run and notify if one is available. |
| `update_notification_verbose` | Boolean | `true` | When an update is available, display the changelog between your local version and the latest release. |
| `yes_all` | Boolean | `false` | Automatically answer "Yes" to all interactive prompts. Enables faster batch uploads but bypasses safety checks. **Use with caution.** |
| `upload_to_seedbox` | Boolean | `true` | Transfer files and inject torrents to configured seedboxes after a successful upload. |

---

## Search Settings `[upload.search]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `limit` | Integer | `3` | Maximum number of results shown per metadata source during the metadata selection step. |
| `excluded_labels` | List[String] | `["edm comps"]` | Record labels excluded from metadata search results. |
| `blacklisted_genres` | List[String] | `["Soundtrack", "Asian Music"]` | Genres that are filtered out or replaced during metadata processing. |

---

## File & Folder Naming `[upload.formatting]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `folder_template` | String | `"{artists} - {title} ({year}) [{source} {format}]"` | Template for the output folder name. See [Template Keys](#template-keys) below. |
| `file_template` | String | `"{tracknumber}. {artist} - {title}"` | Template for individual audio file names. See [Template Keys](#template-keys) below. |
| `remove_source_dir` | Boolean | `false` | Delete the original source directory after copying files to `download_directory`. |
| `no_artist_in_filename_if_only_one_album_artist` | Boolean | `true` | When all tracks share the same album artist, use `one_album_artist_file_template` instead of `file_template`. |
| `one_album_artist_file_template` | String | `"{tracknumber}. {title}"` | Alternative file name template used when all tracks share a single album artist. |
| `lowercase_cover` | Boolean | `true` | Rename `Cover.jpg` / `Cover.png` to `cover.jpg` / `cover.png`. |
| `various_artist_threshold` | Integer | `4` | When the number of main artists reaches this threshold, replace the artist string with `various_artist_word`. |
| `various_artist_word` | String | `"Various"` | The word used to represent multiple artists when the threshold is exceeded. |
| `blacklisted_substitution` | String | `"_"` | Character used to replace OS-reserved characters (`:`, `?`, `*`, etc.) in file and folder names. |
| `guests_in_track_title` | Boolean | `false` | If `true`, guest artists are appended to the track title (e.g. `Song Title (feat. Guest)`) instead of the artist field. |
| `strip_useless_versions` | Boolean | `true` | Remove redundant version descriptors like "Original Mix" from track titles. |
| `add_edition_title_to_album_tag` | Boolean | `true` | Append the edition title (e.g. "Remastered") to the album tag (e.g. `Album (Remastered)`). |

### Template Keys

**Folder template** (`folder_template`) supports these keys:

| Key | Description |
|-----|-------------|
| `{artists}` | Compiled main artist string (respects `various_artist_threshold`) |
| `{title}` | Album title |
| `{year}` | Release year |
| `{edition_title}` | Edition title (e.g. "Deluxe Edition", "Remastered") — omitted if empty |
| `{label}` | Record label — omitted if empty |
| `{catno}` | Catalog number — omitted if empty |
| `{rls_type}` | Release type (e.g. "Album", "EP", "Single") |
| `{source}` | Media source (e.g. "WEB", "CD", "Vinyl") |
| `{format}` | Audio format string (e.g. "FLAC", "24bit FLAC", "MP3 V0", "MP3 320") |

**File template** (`file_template`) supports these keys:

| Key | Description |
|-----|-------------|
| `{tracknumber}` | Track number (zero-padded to 2 digits) |
| `{artist}` | Track artist string |
| `{title}` | Track title |
| `{isrc}` | ISRC code — omitted if empty |

---

## Description & Tagging Options `[upload.description]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `bitrates_in_t_desc` | Boolean | `false` | Include per-track bitrate information in the torrent description. |
| `include_tracklist_in_t_desc` | Boolean | `false` | Include a full tracklist with timestamps in the torrent description. |
| `copy_uploaded_url_to_clipboard` | Boolean | `false` | Copy the torrent permalink or spectral URLs to the clipboard after upload. **Do not enable over SSH.** |
| `review_as_comment_tag` | Boolean | `true` | Write the album review/comment into the `comment` tag of each audio file. |
| `empty_track_comment_tag` | Boolean | `true` | Clear the per-track `comment` tag before upload. |
| `icons_in_descriptions` | Boolean | `true` | Include source-specific icons in the release description (e.g. Bandcamp, Qobuz logos). |
| `fullwidth_replacements` | Boolean | `false` | Replace OS-reserved characters with their Unicode fullwidth equivalents (e.g. `:` → `：`) in descriptions and file names, instead of using `blacklisted_substitution`. |
| `lma_comment_in_t_desc` | Boolean | `false` | *(Moved to `[upload.compression]`)* Include the full Lossy Master Approval report text in the release description. |

---

## Compression Settings `[upload.compression]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `flac_compression_level` | Integer (0–8) | `8` | FLAC encoder compression level. Higher values produce smaller files but take longer to encode. |
| `compress_spectrals` | Boolean | `true` | Compress spectral PNG images using `pyoxipng` before uploading. |
| `lma_comment_in_t_desc` | Boolean | `false` | Include the full Lossy Master Approval report text in the release description. |
| `use_upc_as_catno` | Boolean | `true` | Use the UPC/EAN barcode as the catalog number when no catalog number is found in metadata. |

---

## Request Handling `[upload.requests]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `check_requests` | Boolean | `true` | Search the tracker for open requests that match the release being uploaded. |
| `always_ask_for_request_fill` | Boolean | `false` | Always prompt for a request ID/URL, even when no matching requests are found automatically. |
| `check_recent_uploads` | Boolean | `true` | Check the tracker's recent upload history for possible duplicate releases before uploading. |
| `last_minute_dupe_check` | Boolean | `false` | Perform an additional duplicate check immediately before submitting the upload. |

---

## Web Interface Settings `[upload.web_interface]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | String | `"127.0.0.1"` | Host address the web server binds to. Use `"0.0.0.0"` to allow external access. |
| `port` | Integer | `55110` | Port for the salmon web interface. Must be between 1 and 65535. |
| `static_root_url` | String | `"/static"` | URL prefix for static assets. Change when using a custom nginx reverse proxy location block. |

The spectral viewer is accessible at `http://localhost:55110/spectrals` by default.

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

Removing both `app_id` and `user_auth_token` (or the entire `[metadata.qobuz]` section) disables Qobuz metadata.

### Tidal `client_id` and `client_secret`

Tidal retired the API that used the `X-Tidal-Token` from the web player, so a `token` no longer works.
salmon uses Tidal's developer API instead, with the client-credentials flow. This needs salmon
0.11.0 or later (until 0.11.0 is released, install from `master`); in 0.10.1, Tidal metadata does not work.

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