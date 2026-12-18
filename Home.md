smoked-salmon is a tool that will help you find, tag, clean, check and upload music to Gazelle-based trackers (RED, OPS, DIC).

## Usage

All commands can be listed by running `salmon` or `salmon -h`. To print help for sub-commands, run the command with the `-h` argument. For example `salmon up -h` prints the help message for the `up` command.

```bash
Usage: salmon [OPTIONS] COMMAND [ARGS]...

Options:
  -h, --help  Show this message and exit.

Commands:
  check       Check/evaluate various aspects of files and folders
  checkconf   Check config and connection to trackers, metadata sources, and seedbox
  checkspecs  Check and upload spectrals of a given torrent.
  compress    Recompress a directory of FLACs to level 8.
  cross-upload  Upload torrents that are on SOURCE_TRACKER to TARGET_TRACKER, from the files on disk.
  descgen     Generate a description from metadata sources.
  downconv    Downconvert a dir of 24bit FLACs to 16bit.
  health      Check the status of smoked-salmon's config files and CLI dependencies
  images      Create and manage uploads to image hosts.
  meta        Scrape metadata from release link.
  metas       Search for releases from metadata providers.
  play        This is so sad Alexa play something
  specs       Generate and open spectrals for a folder.
  tag         Interactively tag an album.
  transcode   Transcode a dir of FLACs into "perfect" MP3.
  up          Command to upload an album folder to a Gazelle Site.
```

### Key Commands

| Command | Description |
|---------|-------------|
| `salmon checkconf` | Verify tracker connections, metadata sources, and seedbox config |
| `salmon checkconf --seedbox` | Log in to your torrent clients and test your rclone remotes |
| `salmon health` | Check that all required CLI tools are installed |
| `salmon web` | Start salmon in your browser: every command as a page ([Web Interface](https://github.com/smokin-salmon/smoked-salmon/wiki/Web-Interface)) |
| `salmon up /path/to/album -s WEB` | Upload an album with WEB source |
| `salmon up /path/to/album -s WEB --dry-run` | Go through the whole upload on a copy and send nothing: print what each upload would send |
| `salmon up /path/to/album -s WEB --conversions 16bit` | Select only the 16-bit downconversion by default after the FLAC (`none`, `all`, or a list such as `16bit,V0`); overrides `conversions` under `[upload]` for this run |
| `salmon up /path/to/album -s WEB -g GROUP_ID --skip-flac-upload` | The FLAC is already in that group: upload only transcodes of it |
| `salmon up /path/to/album -s WEB --source-url URL --skip-search` | Take the metadata from that store page without searching the stores (since 0.20.0); with no usable URL, or when the page cannot be read, salmon says why and searches |
| `salmon report 123456 --tracker RED` | Prepare and send a lossy approval report for your own FLAC upload, after the upload (since 0.25.0; see [below](#reporting-a-lossy-master-after-the-upload-salmon-report)) |
| `salmon cross-upload 123456 RED OPS` | Upload a torrent that is on RED to OPS, from the files you already seed |
| `salmon check all /path/to/album -t RED,OPS` | Run every check on a folder and print a verdict per check and tracker, without uploading |
| `salmon specs /path/to/album` | Generate and view spectrals for a folder, with the frequency analysis |
| `salmon check log /path/to/album` | Check and score a CD rip log file |
| `salmon check integrity /path/to/album` | Verify integrity of FLAC/MP3 files |
| `salmon check mqa /path/to/file.flac` | Check if a FLAC contains MQA markers |
| `salmon check upconv /path/to/album` | Check 24-bit FLACs for upconversion |
| `salmon metas "Artist Album"` | Search metadata sources for a release |
| `salmon tag /path/to/album -s CD` | Interactively tag an album without uploading |
| `salmon transcode /path/to/album -b V0` | Transcode FLACs to MP3 V0 |
| `salmon downconv /path/to/album` | Downconvert 24-bit FLACs to 16-bit |
| `salmon images up cover.jpg` | Upload images to the configured image host (`-i` to pick another, `-t RED` for a tracker's host) |

### What `salmon up` checks before uploading

- **MQA**: every FLAC file is checked for an MQA marker (`--skip-mqa` skips it; `mqa_check_all_tracks = false` under `[upload]` checks the first file only).
- **24-bit upconversion**: offered for 24-bit releases (`--skip-up` skips it).
- **CD logs**: the log's CRCs are checked against the audio. The upload stops when the audio cannot be verified; a log salmon cannot check at all is shown as "Log not checked" (`--skip-log-check` skips it).
- **Integrity**: FLACs are decoded with `flac`, MP3s checked with `mp3val`. On a failure salmon offers to sanitize (re-encode the FLAC, or `mp3val -f`) and checks the files again. A file that does not decode stops the upload, even if you decline or use `yes_all`; a FLAC with only a missing MD5, or an MP3 with repairable stream damage, can be uploaded after you decline (`--skip-integrity-check` skips the check).
- **Missing cover**: since 0.21.0 the folder's cover is embedded in FLACs that have no picture, before the torrents are made (`embed_missing_cover = false` under `[image]` keeps the files as they are).
- **Embedded pictures**: FLACs whose embedded pictures plus padding exceed RED's 1 MiB limit are stripped, keeping the front cover as a file (`strip_oversized_pictures = false` under `[image]` only lists them). Scene releases are never changed.
- **Tags and paths**: an ID3 tag inside a FLAC is stripped (scene releases only get a warning); an uncompressed FLAC and an MP3 with a filled-in ID3v1 tag next to a blank ID3v2 tag get a warning. Paths are measured against each tracker's limit (RED 180 characters, OPS 255). Since 0.21.0, file and folder names holding `: ? < > \ * | " /` are listed before anything is uploaded, with an offer to rename them.
- **Media source**: detected from the files when they prove it (a CD ripper's log, a store URL or store-only tag) and offered as the default answer to the source question. Since 0.20.0 a store URL counts only when it names a release or track page (an Apple Music `/song/` page too), not an artist or label page. Since 0.21.0, when the files prove nothing, a single source word in a bracket of the folder name (`[WEB FLAC]`) is the default, and salmon says why.
- **Ripper and store markers**: a warning when a file's tags name a ripper or a store that its audio contradicts.
- **Frequency analysis**: before the lossy-master question, each track is measured for the marks a lossy encoder leaves (a brick-wall lowpass, highs that flip between content and silence). When a track carries them, "yes" becomes the question's default, and the question is asked even with `-yyy`. It is a measurement, not a verdict: high-bitrate AAC can leave neither mark. `salmon specs` prints the same analysis.
- **Do-Not-Upload lists**: salmon ships a copy of RED's and OPS's lists (fakes, unreleased albums, bootlegs, some whole discographies and labels; some entries only for WEB). A listed release is never uploaded to that tracker, `-yyy` included: salmon names the entry and why, and the run goes on to the other trackers. A legitimate copy needs that tracker's staff approval first. The lists are updated with salmon's releases.
- **16-bit files above 48 kHz**: OPS refuses them, so the upload to OPS is skipped (the other trackers go on); RED can trump them, so it gets a warning and the upload goes on.
- **Dupes and requests**: the tracker is searched for an existing group, similar recent uploads and open requests. The searches after the metadata review use the title and artists as you edited them. A torrent in the same edition with a different catalogue number is still shown as a dupe risk, since sites and uploaders write catalogue numbers differently.
- **The group's editions**: since 0.25.0, uploading into an existing group, salmon reads the editions it holds. When one names the same release in other words (same year, the same label and catalogue number written differently, a UPC against its EAN-13), salmon shows both and asks "Use RED's edition fields?" (default yes, `-yyy` included), so the site doesn't file a second edition.
- **DSD**: since 0.25.0, `.dsf` and `.dff` albums are tagged, checked and uploaded to RED as DSD (DSD64 to DSD512), without transcodes. DSD has no checksum, so the integrity check compares each file's headers with its size. OPS takes no DSD, and DIC isn't known to, so salmon refuses DSD there before sending anything. `salmon transcode` and `salmon downconv` refuse a DSD folder.
- **Notes for the torrent description**: since 0.25.0, after the metadata review, salmon asks once per run "Would you like to add notes to the torrent description?" (default no, not asked under `-yyy`). What you write goes at the top of every torrent description of the run, conversions included; the group description never carries it.

### How retagging pairs files with the tracklist

Since 0.20.0, `salmon up` and `salmon tag` pair your files with the source's tracklist by content, then by order:

1. **ISRC**, then **exact title**, then the file's title as whole words of the track's ("Django" fits "Django (Original Mix)"). When two tracks fit one title, such as an Original Mix and an Extended Mix, the durations decide. A duration alone never places a file.
2. Files nothing placed are paired by order: their DISCNUMBER and TRACKNUMBER tags when they line up with the tracklist (one disc on either side, or the same number of tracks per disc), else one folder per disc, else file names, but only names that start with a number.
3. When your files all carry their own track numbers, salmon keeps them unless an ISRC or an exact title says a file is another track. Then it lists the moves and asks, defaulting to no. Declining, or `-yyy`, skips the retag instead of moving files.

When nothing settles the order (unnumbered names with no usable track tags, or two same-title files only their durations tell apart), salmon refuses to retag and asks you to fix the DISCNUMBER and TRACKNUMBER tags or number the files. It also refuses rather than put two files in one track's place.

### Albums in your library (`library_dirs`)

salmon never changes or deletes an album inside a folder listed in `library_dirs` (under `[directory]`). It copies the album into `download_directory` (a real copy, never a hardlink) and works on the copy. Since 0.19.0 it does the same, with or without `library_dirs`, for an album that shares files with another folder: a file with a second hardlink, or a symlink, as when a torrent client's seeding folder is hardlinked into your music folder. `salmon compress` and the integrity check's sanitize refuse such an album. See [Configuration](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration#directory-settings-directory).

### Trying an upload without sending it (`--dry-run`)

`salmon up /path/to/album -s WEB --dry-run` goes through the whole upload (checks, prompts, review, torrents, transcodes) on a copy of the album in `download_directory/.salmon-staging`, and prints each upload's form (secrets masked), the torrent's files and piece size instead of sending it. It only reads from the tracker (the login check and searches), uploads no image, copies nothing to a seedbox and adds nothing to a torrent client. The copy is removed when the run ends.

### Checking a folder before uploading (`salmon check all`)

`salmon check all /path/to/album` runs every check above on a folder and prints one row per check: `OK`, `WARN`, `BLOCK`, or `INFO` when the check does not apply. With `-t RED,OPS` the rows are per tracker, and each named tracker gets the dupe search `up` sends; without `-t` no tracker is contacted. `--report` adds a plain-text summary to paste into a tracker help thread (it names the album folder and no other path). It exits with 1 when a row is `BLOCK`, so it can be scripted. It only reads: nothing in the folder is changed. It is advisory: `up` runs its own checks.

### Cross-uploading between RED, OPS and DIC (`salmon cross-upload`)

`salmon cross-upload 123456 RED OPS` uploads a torrent that is on RED to OPS, from the files you already have. Give the source torrent's ID, URL or `.torrent` file (up to 5 per run), then the source and target trackers. The files must be exactly the torrent's, in `download_directory/<the torrent's folder>` (or give the folder with `--path`).

- salmon reads each torrent, checks its files, its log and its images, and shows a plan before sending anything to the target.
- The files are checked against the source torrent's pieces, so an album still downloading is not uploaded. For an ID or URL, salmon downloads the source `.torrent` once (through the tracker's API with your API key, otherwise with your session cookie; never with a freeleech token). When pieces differ, salmon says how many and asks whether to go on (default no; `-yyy` stops). From DIC, only a `.torrent` file gets this check.
- The target's Do-Not-Upload list and its rule on 16-bit files above 48 kHz apply, as in `up`.
- The target is checked for dupes as `up` does, and the release goes up with the source's group and torrent data, the source's description (links to the source tracker removed) and its images rehosted where needed. A lossy master or lossy WEB approval does not carry over: when the source approved the torrent, salmon files a lossy report on the target after the upload.
- `--transcode V0` (or `320`, may be given twice), `--downconvert` or `--all` also upload conversions of the FLAC.
- Since 0.26.0, files in the folder that the source torrent doesn't list (an `origin.yaml`, say) no longer stop a cross-upload. The new torrent holds exactly the source torrent's files; the others are left out of it, of its conversions and of a copy into the target's `download_directory`, and are never moved, changed or deleted. The plan names them. A listed file missing or of another size is still refused.
- From RED to DIC, images hosted on RED are fetched and rehosted, since DIC cannot show them. salmon asks RED's API for access to its image host with your API key (or your session cookie when no API key is set), once per run, just before the first images it fetches.
- A release whose file or folder names hold an invisible Unicode character (a no-break space, a zero-width character) is refused before the upload, with the names listed. Nothing is renamed, as your client seeds those files: fix the torrent on the source tracker first.
- The album folder is never changed: the new torrent seeds from the same files, and a seedbox only gets the new torrent.
- `--dry-run` reads from both trackers and sends nothing.

**The same tracker twice** (since 0.26.0): `salmon cross-upload 123456 OPS OPS --conversions V0,320` uploads only a FLAC torrent's missing conversions, into its own group and edition on that tracker, without looking the release up again or asking the edition questions. It needs a conversion option (`--conversions`, `--transcode`, `--downconvert` or `--all`) and refuses `--group-id`. `--path`, `--dry-run`, `-yyy` and up to 5 torrents work as for a cross-upload, and salmon web's Cross-upload page does the same.

DIC support follows chodeus's fork and has not been checked against DIC itself yet.

### salmon in your browser (`salmon web`)

`salmon web` starts a web interface on `127.0.0.1:55155` and prints a login link. Each page (upload, spectrals, checks, convert, tag, search, tools, cross-upload, jobs) runs the same code as the matching command, with the same checks, questions and tracker requests. A login token is always required. See [Web Interface](https://github.com/smokin-salmon/smoked-salmon/wiki/Web-Interface) for the settings, reaching it from another machine, Docker, and what it never does.

### Uploading only transcodes (`--skip-flac-upload`)

`salmon up /path/to/album -g GROUP_ID --skip-flac-upload` uploads the MP3 (and 16-bit) transcodes of a FLAC that is already in that group. The folder you give it is never changed: salmon copies it into `download_directory/.salmon-staging/`, works on the copy and removes it at the end, so `download_directory` needs free space for one copy of the album, and the folder must hold FLAC files only. The transcodes link to the group's FLAC of the same edition (media, year, edition title; the catalogue number is not compared, since sites and uploaders write it differently); formats the edition already has are marked `DUPE RISK` and left out of the default choice. Since 0.19.0 the same goes for the conversions offered after a normal FLAC upload into an existing group. Since 0.20.0, after salmon's own FLAC upload, a format counts as held only in the edition the site filed that FLAC under (year, edition title, label and catalogue number, ignoring case and punctuation); `--skip-flac-upload` keeps the rule above.

Since 0.26.0, before the transcodes cite the group's FLAC (with `--skip-flac-upload`, or `m` at the group question), salmon checks that your files are that torrent's: the same audio files, by path and exact size (covers, logs and cues don't count). When they match, nothing changes. When they differ, salmon shows the torrent and the first differences and asks whether they are the same rip (default no). On no, and always with `-yyy`, the transcodes are described as made from your own FLAC instead of citing the torrent. A retagged or renamed copy differs too. No request is added.

### Uploading only what the edition is missing

Since 0.25.0, when a tracker's edition already holds the format you upload, the group question offers "upload only the [m]issing formats", and it is the default there, `-yyy` included (before 0.25.0, `-yyy` aborted). Abort (`a`) stays available by hand.

- When something is missing, your source is not uploaded to that tracker. Each conversion the edition lacks is made from your files and filed as a transcode of the torrent the site holds, as `--skip-flac-upload` does. salmon prints one line for each format it skips, naming the tracker, the format and the torrent that holds it.
- When nothing is missing (the source and every conversion the run makes by default), that tracker is skipped and the run goes on to the next one.
- When several FLACs in the edition match, salmon asks which one the transcodes belong to; `-yyy` picks none and skips the tracker.
- With `--spectrals-after`, a tracker that holds your source is skipped.

### Reporting a lossy master after the upload (`salmon report`)

Since 0.25.0, `salmon report 123456 --tracker RED` (or a RED or OPS torrent permalink) prepares the lossy approval report for a FLAC you uploaded, when the one at upload time was skipped or failed. It needs no local audio. RED picks Lossy WEB or Lossy Master from the torrent's media; OPS uses its one approval category.

- It reports only the FLAC you pick, and only when your account uploaded it: salmon checks this with your session cookie and refuses otherwise. It never reports other formats or transcodes of it.
- `--folder PATH` uploads spectrals of the album as evidence before you confirm. `--dry-run` previews the report without contacting the tracker.
- You confirm the report before it is sent. salmon web has the same under **Tools → Lossy approval report**.

## Setup and Updating

Follow the [installation guide](https://github.com/smokin-salmon/smoked-salmon/wiki/Installation).
All of the different configuration options can be found [here](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration).
[Setups](https://github.com/smokin-salmon/smoked-salmon/wiki/Setups) shows where your files go with a local torrent client, a remote seedbox, or library albums, and what you clean up yourself.

The changes in each version are listed on the [releases page](https://github.com/smokin-salmon/smoked-salmon/releases); read its "Behaviour changes" section before updating. Recent ones:

- **0.21.0**: a short config and a guided first run; some config keys moved (they still work in 0.21, see [Upgrading to 0.21](https://github.com/smokin-salmon/smoked-salmon/wiki/Upgrading-to-0.21)); `default_trackers` replaces `default_tracker`; trackers named with `-t` are final; the folder cover is embedded in FLACs that have none (`embed_missing_cover`); the existing-group question is skipped when nothing was found (`confirm_new_group`); `--conversions` is final; `-yyy` answers the retag and rename questions; `preferred_sources` and `skipped_sources`; `remove_local_after_copy`; salmon web's simpler Upload form and questions as cards.
- **0.20.0**: retagging pairs files with the tracklist by ISRC and title, and asks before moving a numbered file (`-yyy` skips the retag); unnumbered file names are no longer a track order; `salmon up --skip-search`; `catbox_userhash` under `[image]`; `clean_tmp_dir` leaves a running salmon's files alone; salmon never deletes a conversion folder it made; `DUPE RISK` after a FLAC upload goes by the edition the site filed it under; an artist or label page in the tags no longer suggests WEB.
- **0.19.0**: albums that share files through a hardlink or symlink are copied before salmon changes anything; `salmon web` lists the newest folders first and remembers the upload page's options; `strip_ep_from_title` under `[upload.formatting]`; an upload the tracker took is kept when a later step fails; conversions the edition already holds are left out of the default after a FLAC upload; salmon no longer deletes a `Spectrals` folder it did not make, or the download folder through an empty folder name.
- **0.18.0**: FLAC and MP3 tags hold one `GENRE` value per genre and a new `ARTISTS` tag listing the track's main artists and guests (`ARTIST` is unchanged); Discogs tagging no longer adds an artist twice when the release credits them under another name; cross-upload from RED to DIC fetches RED-hosted images with your API key, no session cookie needed.
- **0.17.0**: FLAC tag names are written in uppercase; `conversions` under `[upload]` and `salmon up --conversions` choose the conversions made by default; unknown config keys are named at startup; Discogs artist fixes; cross-upload from RED to DIC fetches RED-hosted images with your RED session cookie; names are resolved through the system (fixes `Could not contact DNS servers` on Linux).
- **0.16.0**: new `salmon web` (salmon in your browser); tracker requests are spaced out per tracker account (5 in any 10.5 seconds, each tracker its own budget); invisible Unicode characters are cleaned from folder and file names; a release with mixed sample rates gets no lossless downconversion; `skip` goes on without spectrals that failed to upload.
- **0.15.0**: new `cross-upload` and `check all` commands and `--dry-run`; uploads a tracker's Do-Not-Upload list forbids are skipped, and OPS uploads of 16-bit files above 48 kHz too; ID3 tags in FLACs are stripped; albums in `library_dirs` are never changed; the Docker image takes one `/config` mount; Qobuz works without an account; `tracker.dic.api_key` is ignored (DIC takes no API keys).
- **0.14.0**: MQA is checked on every FLAC, embedded pictures over 1 MiB are stripped, a file that does not decode stops the upload, MP3 stream damage fails the integrity check, `--skip-flac-upload` works on a copy, and a tracker asking to wait more than a minute stops the request.
- **0.13.0**: a `[[seedbox]]` with `enabled = false` is skipped, and the upload stops when the log check cannot verify the audio.
- **0.11.0**: the old `web` command is gone (the spectrals page opens during `up`; 0.16.0 brings a new, different `salmon web`), catbox replaced ptpimg as the default image host, and Tidal needs new credentials.

### Updating smoked-salmon

For **uv tool installs**:
```bash
uv tool upgrade salmon
```

For **manual/development installs**:
```bash
cd smoked-salmon
git pull
uv sync
```

For **Docker users**:
```bash
docker pull ghcr.io/smokin-salmon/smoked-salmon:latest
```

`uv tool upgrade salmon` keeps what you installed: an install made with `@stable` gets the latest release, one made without it gets the latest commits on `master` (see [Installation](Installation) to switch).