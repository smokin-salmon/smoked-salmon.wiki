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

## Setup and Updating

Follow the [installation guide](https://github.com/smokin-salmon/smoked-salmon/wiki/Installation).
All of the different configuration options can be found [here](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration).

The changes in each version are listed on the [releases page](https://github.com/smokin-salmon/smoked-salmon/releases). 0.11.0 removed the `web` command (the spectrals page now opens during `up`), replaced ptpimg with catbox as the default image host, and needs new Tidal credentials.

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
