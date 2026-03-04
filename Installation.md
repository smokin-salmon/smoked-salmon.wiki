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

Run `salmon health` after installation to verify all required tools are detected.

---

## Quick Install (Recommended)

These steps use [`uv`](https://github.com/astral-sh/uv) to install smoked-salmon as an isolated tool.
[`pipx`](https://github.com/pypa/pipx) also works as an alternative to `uv`. Installing with plain
`pip` is **not recommended** because `uv` and `pipx` manage Python versions and isolate the
installation from the system Python environment.

### Linux

1. Install system packages:
    ```bash
    sudo apt install sox flac mp3val curl lame git
    ```

2. Install `uv`:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

3. Install smoked-salmon from GitHub:
    ```bash
    uv tool install git+https://github.com/smokin-salmon/smoked-salmon
    ```

### Windows

1. Install required system packages using winget:
    ```powershell
    winget install -e ChrisBagwell.SoX Xiph.FLAC LAME.LAME ring0.MP3val.WF
    ```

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

4. Install smoked-salmon from GitHub:
    ```powershell
    uv tool install git+https://github.com/smokin-salmon/smoked-salmon
    ```

### macOS

1. Install [Homebrew](https://brew.sh/) if you haven't already:
    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

2. Install system packages using Homebrew:
    ```bash
    brew install sox flac mp3val curl lame git
    ```

3. Install `uv`:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

4. Install smoked-salmon from GitHub:
    ```bash
    uv tool install git+https://github.com/smokin-salmon/smoked-salmon
    ```

---

## Initial Setup

After installing smoked-salmon with any method above, follow these steps:

1. **Run salmon for the first time.** It will detect that no config file exists and offer to create one:
    ```
    salmon
    Could not find configuration path at ~/.config/smoked-salmon/config.toml.
    Do you want smoked-salmon to create a default config file at ~/.config/smoked-salmon/config.default.toml? [y/N]: y
    ```

2. **Copy the default config** to `config.toml`:
    ```bash
    # Linux / macOS
    cp ~/.config/smoked-salmon/config.default.toml ~/.config/smoked-salmon/config.toml

    # Windows (PowerShell)
    Copy-Item "$env:LOCALAPPDATA\smoked-salmon\config.default.toml" "$env:LOCALAPPDATA\smoked-salmon\config.toml"
    ```

3. **Edit `config.toml`** with your preferred text editor to add your tracker session cookies,
   API keys, and configure your preferences. See the [Configuration](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration) page for all available options.

4. **Initialize the database** (required before first use):
    ```bash
    salmon migrate
    ```

5. **Verify your tracker connection:**
    ```bash
    salmon checkconf
    ```

6. **Check that all CLI dependencies are installed:**
    ```bash
    salmon health
    ```

---

## Updating

### uv tool install (recommended)

```bash
uv tool upgrade salmon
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
sudo apt install sox flac mp3val git wget curl lame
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

# Initialize the database
uv run salmon migrate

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
directory and is convenient for development. The standard user config directory is still used for
the database (`smoked.db`).

---

## Docker Installation

A Docker image is published per release on the GitHub Container Registry.

> **Note:** The Docker image is community-maintained. Feedback on Docker-specific issues is appreciated.

### Pull the Latest Image

```bash
docker pull ghcr.io/smokin-salmon/smoked-salmon:latest
```

### Setup Steps

1. **Prepare your config file.** Copy the contents of
   [`config.default.toml`](https://github.com/smokin-salmon/smoked-salmon/blob/master/data/config.default.toml)
   to a file on your host (e.g. `/path/to/config/config.toml`) and edit it with your API keys
   and preferences. See the [Configuration](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration) page.

2. **Check your configuration** by running `checkconf`:
    ```bash
    docker run --rm -it --network=host \
      -v /path/to/your/music:/app/.music \
      -v /path/to/your/config:/root/.config/smoked-salmon/ \
      -v /path/to/your/data:/root/.local/share/smoked-salmon/ \
      -v /path/to/your/torrents:/app/.torrents \
      ghcr.io/smokin-salmon/smoked-salmon:latest checkconf
    ```

3. **Initialize the database:**
    ```bash
    docker run --rm -it --network=host \
      -v /path/to/your/config:/root/.config/smoked-salmon/ \
      -v /path/to/your/data:/root/.local/share/smoked-salmon/ \
      ghcr.io/smokin-salmon/smoked-salmon:latest migrate
    ```

4. **Start the persistent web container** (for spectral viewing):
    ```bash
    docker run -d --name smoked-salmon --network=host \
      -v /path/to/your/music:/app/.music \
      -v /path/to/your/config:/root/.config/smoked-salmon/ \
      -v /path/to/your/data:/root/.local/share/smoked-salmon/ \
      -v /path/to/your/torrents:/app/.torrents \
      ghcr.io/smokin-salmon/smoked-salmon:latest web
    ```

5. **Run commands inside the container:**
    ```bash
    docker exec -it smoked-salmon /bin/sh
    # Inside the container:
    salmon up "/path/to/your/music/album" -s WEB
    ```

### Docker Compose / Portainer

```yaml
version: "3"
services:
  smoked-salmon:
    image: ghcr.io/smokin-salmon/smoked-salmon:latest
    container_name: smoked-salmon
    network_mode: host
    restart: unless-stopped
    volumes:
      - /path/to/your/music:/app/.music
      - /path/to/your/config:/root/.config/smoked-salmon/
      - /path/to/your/data:/root/.local/share/smoked-salmon/
      - /path/to/your/torrents:/app/.torrents
      # Optional: only needed if using rclone for seedbox support
      - /path/to/rclone.conf:/root/.config/rclone/rclone.conf
    command: web
```

### Volume Mapping Reference

| Container Path | Purpose |
|----------------|---------|
| `/app/.music` | Music library / source files |
| `/root/.config/smoked-salmon/` | Config directory (contains `config.toml`) |
| `/root/.local/share/smoked-salmon/` | Data directory (contains `smoked.db` database) |
| `/app/.torrents` | Output directory for generated `.torrent` files |
| `/root/.config/rclone/rclone.conf` | rclone config file (optional, for seedbox support) |

### Notes on Docker Permissions

If your torrent client runs as a different user than the container, files written by the container
may not be accessible. You can work around this by:

- Running the container with a matching user: `--user "1001:100"`
- Setting `PUID`/`PGID` environment variables if the image supports it
- Manually adjusting permissions with `chown`/`chmod` after upload

### Updating Docker

```bash
docker pull ghcr.io/smokin-salmon/smoked-salmon:latest
docker restart smoked-salmon
```
