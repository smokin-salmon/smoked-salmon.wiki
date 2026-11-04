0.21 moves some config keys to where they belong and drops two that no longer do anything. Your config keeps working from 0.21 to 0.24: salmon reads each old name under its new one and prints a yellow warning at start naming the new key. **From 0.25.0, an old name stops salmon at start** with the same message, so rename the keys below before then. salmon never edits your config file.

If you set both the old and the new name, salmon refuses to start: remove the old one.

## Renamed or moved keys

| Old key (section) | New key (section) |
|---|---|
| `default_tracker = "RED"` in `[tracker]` | `default_trackers = ["RED"]` in `[tracker]`, a list: without `-t`, `salmon up` uploads to each in order, then offers your other trackers |
| `host` in `[upload.web_interface]` | `host` in `[upload.spectrals_viewer]` |
| `port` in `[upload.web_interface]` | `port` in `[upload.spectrals_viewer]` |
| `display_host` in `[upload.web_interface]` | `display_host` in `[upload.spectrals_viewer]` |
| `debug_tracker_connection` in `[upload]` | `debug_connection` in `[tracker]` |
| `review_as_comment_tag` in `[upload.description]` | `review_as_comment_tag` in `[upload.formatting]` |
| `fullwidth_replacements` in `[upload.description]` | `fullwidth_replacements` in `[upload.formatting]` |
| `empty_track_comment_tag` in `[upload.description]` | `empty_track_comment_tag` in `[upload.formatting]` |
| `lma_comment_in_t_desc` in `[upload.compression]` | `lma_comment_in_t_desc` in `[upload.description]` |
| `auto_compress_cover` in `[image]` | `embed_missing_cover` in `[image]` |

## Removed keys

| Key (section) | What to do |
|---|---|
| `token` in `[metadata.tidal]` | Remove it. It only worked with Tidal's retired API. Register a client at https://developer.tidal.com and set `client_id` and `client_secret` under `[metadata.tidal]`. |
| `static_root_url` in `[upload.web_interface]` | Remove it. The spectrals viewer always serves its files at `/static`. Left at `/static` it only gives a warning; any other value stops salmon at start. |

## Values left from the old template

These values came from the old `config.default.toml` and were never real settings. salmon now treats each as unset, with a warning naming the key:

| Key | Old placeholder | What happens |
|---|---|---|
| `session` in `[tracker.red]`, `[tracker.ops]`, `[tracker.dic]` | `get-from-site-cookie` | That tracker is left out: not offered, not contacted. Set its cookie, or remove the whole `[tracker.xxx]` table. RED or OPS with an `api_key` is kept and uses only its API key. If `default_tracker` names it, the default is ignored and salmon asks which tracker. |
| `ptscreens_key`, `oeimg_key`, `imgbb_key`, `ra_key` in `[image]` | `api_key` | Treated as no key: salmon refuses to start only if that host is the one chosen. |
| `discogs_token` in `[metadata]` | `discogs-token` | Unset. |
| `username`, `password` in `[metadata.beatport]` | `username`, `password` | Unset. |
| `app_id`, `user_auth_token` in `[metadata.qobuz]` | `app-id`, `user_auth_token` | Unset. |
