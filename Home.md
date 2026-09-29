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
| `salmon up /path/to/album -s WEB` | Upload an album with WEB source |
| `salmon up /path/to/album -s WEB -g GROUP_ID --skip-flac-upload` | The FLAC is already in that group: upload only transcodes of it |
| `salmon specs /path/to/album` | Generate and view spectrals for a folder |
| `salmon check log /path/to/album` | Check and score a CD rip log file |
| `salmon check integrity /path/to/album` | Verify integrity of FLAC/MP3 files |
| `salmon check mqa /path/to/file.flac` | Check if a FLAC contains MQA markers |
| `salmon check upconv /path/to/album` | Check 24-bit FLACs for upconversion |
| `salmon metas "Artist Album"` | Search metadata sources for a release |
| `salmon tag /path/to/album -s CD` | Interactively tag an album without uploading |
| `salmon transcode /path/to/album -b V0` | Transcode FLACs to MP3 V0 |
| `salmon downconv /path/to/album` | Downconvert 24-bit FLACs to 16-bit |
| `salmon images up cover.jpg` | Upload images to the configured image host (`-i` to pick another) |

### What `salmon up` checks before uploading

- **MQA**: every FLAC file is checked for an MQA marker (`--skip-mqa` skips it; `mqa_check_all_tracks = false` under `[upload]` checks the first file only).
- **24-bit upconversion**: offered for 24-bit releases (`--skip-up` skips it).
- **CD logs**: the log's CRCs are checked against the audio. The upload stops when the audio cannot be verified; a log salmon cannot check at all is shown as "Log not checked" (`--skip-log-check` skips it).
- **Integrity**: FLACs are decoded with `flac`, MP3s checked with `mp3val`. On a failure salmon offers to sanitize (re-encode the FLAC, or `mp3val -f`) and checks the files again. A file that does not decode stops the upload, even if you decline or use `yes_all`; a FLAC with only a missing MD5, or an MP3 with repairable stream damage, can be uploaded after you decline (`--skip-integrity-check` skips the check).
- **Embedded pictures**: FLACs whose embedded pictures plus padding exceed RED's 1 MiB limit are stripped, keeping the front cover as a file (`strip_oversized_pictures = false` under `[image]` only lists them). Scene releases are never changed.
- **Dupes and requests**: the tracker is searched for an existing group, similar recent uploads and open requests. The searches after the metadata review use the title and artists as you edited them.

### Uploading only transcodes (`--skip-flac-upload`)

`salmon up /path/to/album -g GROUP_ID --skip-flac-upload` uploads the MP3 (and 16-bit) transcodes of a FLAC that is already in that group. The folder you give it is never changed: salmon copies it into `download_directory/.salmon-staging/`, works on the copy and removes it at the end, so `download_directory` needs free space for one copy of the album, and the folder must hold FLAC files only. The transcodes link to the group's FLAC of the same edition (year, catalogue number, edition title); formats the edition already has are marked `DUPE RISK` and left out of the default choice.

## Setup and Updating

Follow the [installation guide](https://github.com/smokin-salmon/smoked-salmon/wiki/Installation).
All of the different configuration options can be found [here](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration).

The changes in each version are listed on the [releases page](https://github.com/smokin-salmon/smoked-salmon/releases); read its "Behaviour changes" section before updating. Recent ones:

- **0.14.0**: MQA is checked on every FLAC, embedded pictures over 1 MiB are stripped, a file that does not decode stops the upload, MP3 stream damage fails the integrity check, `--skip-flac-upload` works on a copy, and a tracker asking to wait more than a minute stops the request.
- **0.13.0**: a `[[seedbox]]` with `enabled = false` is skipped, and the upload stops when the log check cannot verify the audio.
- **0.11.0**: the `web` command is gone (the spectrals page opens during `up`), catbox replaced ptpimg as the default image host, and Tidal needs new credentials.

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

`uv tool upgrade salmon` picks up new commits on `master` too, since the recommended install is from the git repository.
