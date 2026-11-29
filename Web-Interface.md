`salmon web` (since 0.16.0) is salmon in your browser. Each page starts the same code as the matching command, so it
runs the same checks, asks the same questions (in the page) and sends the same tracker requests. It offers nothing the
CLI cannot do, and the CLI keeps working as before.

It is not the spectral viewer that `salmon up` opens during spectral review (port 55110, see
[Configuration](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration#spectrals-viewer-settings-uploadspectrals_viewer)): that one is unchanged.

## Pages

| Page | What it runs |
|------|--------------|
| Dashboard | The salmon version, which tools (`flac`, `sox`, `lame`, ...) are installed, free space in your folders, the config warnings salmon printed at start (since 0.21.0), and a tracker connection check (`salmon checkconf`) that runs only when you press its button |
| Upload | `salmon up`: Folder, Trackers, Source, Store link, Conversions and the mode (upload the FLAC, or transcodes only into a group), with every other option folded into Overrides (since 0.21.0) |
| Spectrals | `salmon specs`: make and view an album's spectrals, discard them, upload them to a tracker's spectrals host |
| Checks | `salmon check all`; pick trackers to add the dupe search |
| Convert | `salmon transcode`, `salmon downconv`, `salmon compress` |
| Tag | `salmon tag` |
| Search | `salmon metas` (store search) and the metadata of one release URL |
| Tools | `salmon descgen` (description generator), `salmon images up` (image uploads) and, since 0.25.0, Lossy approval report (`salmon report`) |
| Cross-upload | `salmon cross-upload`, from torrent IDs or URLs |
| Jobs | Every job with its live log, the question it waits on, and a cancel button |
| Settings | Since 0.25.0: each tracker's session cookie and API key (see [below](#tracker-cookies-and-api-keys-settings-page)) |

Since 0.21.0 the questions an ordinary upload asks (the existing group, the metadata results, lossy master, spectral IDs, the field to edit, upload or re-run, requests, conversions, the next tracker) are buttons, checkboxes and cards instead of a text box. The spectrals question shows one spectral at a time (Previous / Next, arrow keys, Enter for Done), with a toggle back to the grid. Source is preset from the files, else from a `[WEB FLAC]`-style bracket in the folder name, and says why. The ticked trackers are final: a web upload never asks which tracker.

Albums are picked with a folder browser that shows `download_directory` and `library_dirs`, and nothing outside them. To pick new albums and still have salmon remove them after the upload, keep them in a folder inside `download_directory` (see [Setups](https://github.com/smokin-salmon/smoked-salmon/wiki/Setups)).
Since 0.19.0:

- It lists the newest folders first, by when a folder was last changed or copied in, so an album you just copied in is
  at the top. A Newest / Name toggle next to the listing switches to name order, and your choice is remembered in the
  browser.
- The path box starts with `download_directory`, so pasting an album folder's name after it is enough (except
  Cross-upload's optional album folder, which starts empty).
- `download_directory` and the `library_dirs` folders themselves are never offered as an album; the folders in them are.
- Since 0.21.0, a filter field narrows the listed folders as you type.

The Upload page remembers, in the browser, Auto-rename, Spectrals after upload, Recompress FLACs, Essential files only,
Scene release, -yyy and the trackers you picked. They are saved when you press Start, and "Reset to defaults" forgets
them. Nothing else is remembered: not the album's fields, Dry run, Transcodes only, or the options that skip a check or
change tags. Since 0.19.0.

## Starting it

```bash
salmon web
```

It listens on `127.0.0.1:55155` and prints a login link. `--host` and `--port` change the address, or set `host` and
`port` under `[web]`.

## Token and login

A token is always required.

- On a loopback address (`127.0.0.1`, `localhost`, `::1`) with no token set, salmon makes a new one at each start and
  prints a link with it: open it and you are logged in. The token is removed from the address bar.
- On any other address, salmon refuses to start without a token.
- Set it in the environment (`SALMON_WEB_TOKEN`, which wins) or as `token` under `[web]`. It must have at least 32
  characters. To make one:

  ```bash
  python -c "import secrets; print(secrets.token_urlsafe(32))"
  ```

## Settings `[web]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `host` | String | `"127.0.0.1"` | Address to listen on. |
| `port` | Integer | `55155` | Port to listen on. |
| `token` | String | unset | Login token, at least 32 characters. `SALMON_WEB_TOKEN` wins over it. |
| `allowed_hosts` | List | `[]` | The names or addresses your browser uses to reach salmon web, besides the loopback names and the bind address. A request with any other `Host` is refused ("This host name is not allowed"). Example: `["seedbox.lan", "192.168.1.20"]`. |
| `max_jobs` | Integer | `2` | How many jobs run at once; the others wait in line. Only one job at a time works on a given album folder. |

A config without `[web]` gets these defaults.

## Reaching it from another machine

salmon web speaks plain HTTP. On any address but loopback, your token and login cookie cross the network in clear, and
salmon prints a warning saying so. Choose one of:

- **An SSH tunnel** (simplest; salmon keeps listening on `127.0.0.1` only):

  ```bash
  ssh -L 55155:127.0.0.1:55155 user@server
  ```

  then open `http://127.0.0.1:55155` on your machine and log in with the token (or the printed link).
- **A reverse proxy that does TLS** (nginx, Caddy, Traefik) on the same machine, passing the `Host` header on. Add the
  name you open in the browser to `allowed_hosts`.
- **A VPN**, with `--host` set to the VPN address and that address in `allowed_hosts`.

Do not put it on the open internet.

## Docker

The image exposes port 55155. A compose service next to the CLI one:

```yaml
services:
  salmon-web:
    image: ghcr.io/smokin-salmon/smoked-salmon:latest
    command: web --host 0.0.0.0
    ports:
      - "55155:55155"
    environment:
      - SALMON_WEB_TOKEN=${SALMON_WEB_TOKEN:?set SALMON_WEB_TOKEN}
    volumes:
      - /path/to/your/music:/app/.music
      - /path/to/your/config:/config
      - /path/to/your/generated/dottorrents:/app/.torrents
```

Put the token in an environment variable or an `.env` file next to the compose file, not in the compose file itself.
Add the name or address you type in the browser to `allowed_hosts` in `config.toml`. With `network_mode: host`
instead of `ports`, leave `--host` at its default: salmon then listens on the host's `127.0.0.1` only, so use an SSH
tunnel or a reverse proxy on that machine.

After a real upload starts (not a dry run), the Upload page empties the store link, "search the stores anyway", group ID,
request, spectral tracks and lossy master together with the folder, so the next album doesn't take the last one's. Since
0.25.0.

## Tracker cookies and API keys (Settings page)

Since 0.25.0 the Settings page sets the `session` and `api_key` of each tracker salmon web started with, in your
`config.toml`. Every job started after a save uses the new values, without a restart; a running job keeps the ones it
started with.

- A save is checked as a start would check the whole file. A value salmon would refuse is not written, and the page says
  why. Only those two keys change: your comments and layout are kept.
- After a save, the page runs the tracker connection check for that tracker (at most two requests).
- The page never shows a saved value back: only whether it is set and, for a long one, its last 4 characters. Saved
  values are masked in the logs.
- Opened over plain HTTP from another machine (not HTTPS, not an SSH tunnel), the page warns that a save sends the cookie
  unencrypted, and a save needs a second click. It isn't refused, as a VPN carries plain HTTP safely.
- Adding or removing a tracker, and every other setting, still needs a restart of `salmon web`.
- To turn saving off, make the file read-only: `chmod a-w config.toml`. salmon never writes a file with no write bit,
  even as root in Docker.

## What it never does

- It never sends a tracker request the CLI would not send for the same album and answers. Every job shares salmon's
  rate limit per tracker account (5 requests in any 10.5 seconds), and the web adds no retries of its own.
- It never sends a request that changes something twice when the answer was lost: the job ends as "unknown outcome".
  Check the site before you try again.
- It never changes an album in `library_dirs` in place, nor one that shares files with another folder through a
  hardlink or symlink: jobs that retag, rename or delete work on a copy in `download_directory`.
- It never opens a folder outside `download_directory` and `library_dirs`, or follows a symlink out of them.
- Jobs never fetch a local or private address (a pasted release URL or a cover). With a `[proxy]`, a name that the
  proxy resolves to a different address than this machine does is not covered by that check.
- An image upload never sends a file that is not an image (checked by its content), and never one from your torrent
  or seedbox folders.
- It never shows a secret from your config: they are masked in the logs, questions and results the browser gets.
- It keeps nothing on disk: jobs and their history live in memory, and a restart loses them. The one file it writes is
  your `config.toml`, when you save on the Settings page.
