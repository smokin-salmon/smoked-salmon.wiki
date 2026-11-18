# Installation

This page covers all installation methods for smoked-salmon.

## System Requirements

The following command-line tools must be available in your `PATH`:

| Tool | Purpose | Required |
|------|---------|----------|
| `flac` | FLAC encoding/decoding and integrity checking | ✅ Required |
| `sox` | Spectral generation and audio conversion | ✅ Required |
| `lame` | MP3 transcoding | ✅ Required |
| `mp3val` | MP3 integrity checking | ✅ Required |
| `curl` | HTTP downloads | ✅ Required |
| `git` | Cloning the repository (manual install) | ✅ Required |
| `rclone` | Remote file transfer for seedbox support | ⚪ Optional |
| `puddletag` | Manual tag editing (Linux GUI) | ⚪ Optional |
| `feh` | Native spectral image viewer (Linux) | ⚪ Optional |
| `oxipng` | Spectral compression on Python 3.14 (see below) | ⚪ Optional |

Run `salmon health` after installation to verify all required tools are detected.

smoked-salmon needs **Python 3.13 or later** (since 0.24.0). `uv` and `pipx` download a suitable Python themselves.

---

## Quick Install (Recommended)

These steps use [`uv`](https://github.com/astral-sh/uv) to install smoked-salmon as an isolated tool.
[`pipx`](https://github.com/pypa/pipx) also works as an alternative to `uv`. Installing with plain
`pip` is **not recommended** because `uv` and `pipx` manage Python versions and isolate the
installation from the system Python environment.

The install lines below follow the `stable` branch, which moves only when a version is released. Without `@stable`, uv
installs the development version, `master`, like the `:alpha` Docker image. To see which one you have, run
`uv tool list --show-version-specifiers`: an install that shows salmon without `@stable` follows `master`. To switch it,
run once: `uv tool install --force git+https://github.com/smokin-salmon/smoked-salmon@stable`. This takes you back to the latest
release. Fixes merged since then come with the next one.

> **Python 3.14:** if smoked-salmon runs on Python 3.14 (uv may pick it on a fresh install), spectral
> images are uploaded uncompressed, because `pyoxipng` is not available for it. To have them
> compressed, install with `uv tool install --python 3.13 git+https://github.com/smokin-salmon/smoked-salmon@stable`
> instead, or install the `oxipng` program (winget, scoop, brew, apt, or its
> [GitHub releases](https://github.com/oxipng/oxipng/releases)), which salmon uses when it finds it.

### Linux

1. Install system packages:
    ```bash
    sudo apt install sox libsox-fmt-mp3 flac mp3val curl lame git
    ```
    Debian and Ubuntu's `sox` package reads MP3 files only when `libsox-fmt-mp3` is also installed.

2. Install `uv`:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

3. Install smoked-salmon from GitHub:
    ```bash
    uv tool install git+https://github.com/smokin-salmon/smoked-salmon@stable
    ```

### Windows

Run these commands in **PowerShell** (Start menu, "Windows PowerShell"), not in Command Prompt (`cmd`). They fail in Command Prompt.

1. Install required system packages using winget:
    ```powershell
    winget install -e ChrisBagwell.SoX Xiph.FLAC LAME.LAME ring0.MP3val.WF Git.Git
    ```
    Git is needed to install salmon from GitHub. Add `Rclone.Rclone` if you plan to use remote seeding.
    Then close PowerShell and open a new window, so it finds the new programs.

2. Fix sox Unicode filename handling issue on Windows:
    ```powershell
    $soxDir = $((Get-Command sox).Source | Split-Path)
    $zipPath = Join-Path -Path $soxDir -ChildPath "sox_windows_fix.zip"
    Invoke-WebRequest -Uri "https://raw.githubusercontent.com/DevYukine/red_oxide/master/.github/dependency-fixes/sox_windows_fix.zip" -OutFile $zipPath
    Expand-Archive -Path $zipPath -DestinationPath $soxDir -Force
    regedit "$soxDir\PreferExternalManifest.reg"
    Remove-Item $zipPath
    ```

3. Install `uv`:
    ```powershell
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```
    Then close PowerShell and open a new window, so it finds `uv`.

4. Install smoked-salmon from GitHub:
    ```powershell
    uv tool install git+https://github.com/smokin-salmon/smoked-salmon@stable
    ```
    smoked-salmon has no window or Start menu entry: you type `salmon` in PowerShell (see Initial Setup below).
    If PowerShell says `salmon` is not recognized, run `uv tool update-shell`, then open a new PowerShell window.

### macOS

1. Install [Homebrew](https://brew.sh/) if you haven't already:
    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

2. Install system packages using Homebrew:
    ```bash
    brew install sox flac mp3val curl lame git
    ```
    Add `rclone` if you plan to use remote seeding.

3. Install `uv`:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

4. Install smoked-salmon from GitHub:
    ```bash
    uv tool install git+https://github.com/smokin-salmon/smoked-salmon@stable
    ```

---

## Initial Setup

smoked-salmon is a command-line program: run every `salmon` command in a terminal (PowerShell on Windows). After installing it with any method above, follow these steps:

1. **Run salmon for the first time.** It will detect that no config file exists and offer to create one:
    ```
    salmon
    Could not find configuration path at ~/.config/smoked-salmon/config.toml.
    Do you want smoked-salmon to create a default config file at ~/.config/smoked-salmon/config.toml? [y/N]: y
    ```
    On Windows the file is created in `%LOCALAPPDATA%\smoked-salmon\`, on macOS in
    `~/Library/Application Support/smoked-salmon/`.

2. **Edit `config.toml`** with your preferred text editor to add your tracker session cookies,
   API keys, and configure your preferences. See the [Configuration](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration) page for all available options.

3. **Verify your tracker connection:**
    ```bash
    salmon checkconf
    ```

4. **Check that all CLI dependencies are installed:**
    ```bash
    salmon health
    ```

---

## Updating

### uv tool install (recommended)

```bash
uv tool upgrade salmon
```

It keeps what you installed: an install made with `@stable` gets the latest release, one made without it gets the latest
`master` (see above to switch).

An install made on Python 3.11 or 3.12 fails to upgrade to 0.24.0 or later with `the current Python version (3.1x) does not satisfy Python>=3.13`. Upgrade it once with:

```bash
uv tool upgrade salmon --python 3.13
```

### Manual / development install

```bash
cd /path/to/smoked-salmon
git pull
uv sync
```

---

## Manual / Development Install

Use this method if you want to contribute to smoked-salmon or modify the source code directly.

### System Dependencies

**Linux (apt):**
```bash
sudo apt install sox libsox-fmt-mp3 flac mp3val git wget curl lame
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**macOS (Homebrew):**
```bash
brew install sox flac mp3val curl lame git
curl -LsSf https://astral.sh/uv/install.sh | sh
```

`sox`, `flac`, `lame`, and `mp3val` are required for spectral generation, audio encoding, and
integrity checking. `git` and `curl` are needed for cloning the repository.

### Clone and Install

```bash
# Clone the repository
git clone https://github.com/smokin-salmon/smoked-salmon ~/.smoked-salmon
cd ~/.smoked-salmon

# Install Python dependencies into a virtual environment
uv sync

# Verify tracker connections
uv run salmon checkconf
```

### Creating a Shell Alias (Linux / macOS)

To run `salmon` from any directory without navigating to the project folder:

```bash
# For bash
echo "alias salmon='$HOME/.smoked-salmon/.venv/bin/salmon'" >> ~/.bashrc && source ~/.bashrc

# For zsh
echo "alias salmon='$HOME/.smoked-salmon/.venv/bin/salmon'" >> ~/.zshrc && source ~/.zshrc
```

### Config File Location (Manual Install)

When using a manual/development install, you can place a `config.toml` directly in the project
root directory (e.g. `~/.smoked-salmon/config.toml`). This takes precedence over the user config
directory and is convenient for development.

---

## Docker Installation

A Docker image is published per release on the GitHub Container Registry.

> **Note:** The Docker image is community-maintained. Feedback on Docker-specific issues is appreciated.

### Pull the Image

```bash
# Stable release
docker pull ghcr.io/smokin-salmon/smoked-salmon:latest

# Alpha: built on every push to master (the same code as `uv tool install git+...` without `@stable`)
docker pull ghcr.io/smokin-salmon/smoked-salmon:alpha
```

The container runs one salmon command and exits. The exception is `salmon web` (since 0.16.0), the
browser interface, which you can run as a long-lived service: see [Web Interface](https://github.com/smokin-salmon/smoked-salmon/wiki/Web-Interface#docker)
for its compose service. When `up` reaches spectral review, it starts the
spectrals web page itself (port `55110` by default) and stops it when you continue. With
`--network=host` the page is reachable from your browser; set `display_host` under
`[upload.spectrals_viewer]` to the host's address so the printed link works.

> **Upgrading from 0.10.x:** if you kept a container running with the old `command: web` on port 55110, stop and remove
> it. It holds port 55110 and never shows the spectrals of an `up` run ([#426](https://github.com/smokin-salmon/smoked-salmon/issues/426)).

### Setup Steps

1. **Prepare your config file.** Copy the contents of
   [`config.default.toml`](https://github.com/smokin-salmon/smoked-salmon/blob/master/src/salmon/data/config.default.toml)
   to `config.toml` in a directory on your host (e.g. `/path/to/config/config.toml`) and edit it
   with your folders and tracker cookies. Every other setting is documented, commented out with its default, in
   [`config.reference.toml`](https://github.com/smokin-salmon/smoked-salmon/blob/master/src/salmon/data/config.reference.toml). This directory is mounted at `/config` in the container. If you
   use rclone, copy your rclone config (`rclone config file` prints its path) into the same directory as
   `rclone.conf`. See the [Configuration](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration) page.

2. **Check your configuration** by running `checkconf`:
    ```bash
    docker run --rm -it --network=host \
      -v /path/to/your/music:/app/.music \
      -v /path/to/your/config:/config \
      -v /path/to/your/torrents:/app/.torrents \
      ghcr.io/smokin-salmon/smoked-salmon:latest checkconf
    ```

3. **Upload**, or run any other salmon command, the same way:
    ```bash
    docker run --rm -it --network=host \
      -v /path/to/your/music:/app/.music \
      -v /path/to/your/config:/config \
      -v /path/to/your/torrents:/app/.torrents \
      ghcr.io/smokin-salmon/smoked-salmon:latest up "/app/.music/path/to/album" -s WEB
    ```
    Paths passed to salmon are paths inside the container (`/app/.music/...`).

### Shell Alias

To avoid repeating the long `docker run` command:

```bash
alias salmon='docker run --rm -it --network=host \
  -v /path/to/your/music:/app/.music \
  -v /path/to/your/config:/config \
  -v /path/to/your/torrents:/app/.torrents \
  -e RCLONE_CONFIG=/config/rclone.conf \
  ghcr.io/smokin-salmon/smoked-salmon:latest'
```

Then `salmon checkconf`, `salmon health` and `salmon up "/app/.music/path/to/album" -s WEB` work
as with a native install.

### Docker Compose

```yaml
services:
  salmon:
    image: ghcr.io/smokin-salmon/smoked-salmon:latest
    network_mode: host
    environment:
      - RCLONE_CONFIG=/config/rclone.conf  # Optional: only if using rclone features
    volumes:
      - /path/to/your/music:/app/.music
      - /path/to/your/config:/config
      - /path/to/your/torrents:/app/.torrents
```

Run each command on demand:

```bash
docker compose run --rm salmon checkconf
docker compose run --rm salmon up "/app/.music/path/to/album" -s WEB
```

### Volume Mapping Reference

| Container Path | Purpose |
|----------------|---------|
| `/app/.music` | Music library / source files |
| `/config` | Config directory: `config.toml`, and `rclone.conf` if you use rclone (with `-e RCLONE_CONFIG=/config/rclone.conf`) |
| `/app/.torrents` | Output directory for generated `.torrent` files |

> **Upgrading from 0.14.x or earlier:** the image now reads its config from `/config` (it sets
> `SALMON_CONFIG_DIR=/config`). A mount at `/root/.config/smoked-salmon/` still works, but move
> `config.toml` into a `/config` mount when you can, and put `rclone.conf` next to it.

### Hardlinks in Docker

With `hardlinks = true` (the default), salmon hardlinks the release into `download_directory`
instead of copying it. A hardlink cannot cross mounts, even two bind mounts of the same host disk,
so point `download_directory` at a folder **inside the music mount** (e.g.
`download_directory = "/app/.music/seeding"`) rather than mounting it separately. Otherwise salmon
falls back to a full copy.

An album whose files already have another hardlink, or that is or holds a symlink (for example a folder
your torrent client seeds, hardlinked into your music folder), is never retagged in place: `salmon up` and
`salmon tag` work on a real copy, which takes the album's size in disk space, and `salmon compress` and the
integrity check's sanitize refuse it (since 0.19.0).

### Notes on Docker Permissions

If your torrent client runs as a different user than the container, files written by the container
may not be accessible. You can work around this by:

- Running the container with a matching user: `--user "1001:100"` (the image runs under any uid: `/app/.music` and `/app/.torrents` are writable by every user, and the config is read from `/config`)
- Manually adjusting permissions with `chown`/`chmod` after upload

### Updating Docker

```bash
docker pull ghcr.io/smokin-salmon/smoked-salmon:latest
```

The next `docker run` / `docker compose run` uses the new image.
