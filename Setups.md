# Setups

Where salmon reads an album from, where it puts what it makes, and what is left behind, for the four usual
setups. Each setting is described in full on [Configuration](https://github.com/smokin-salmon/smoked-salmon/wiki/Configuration).

Whatever the setup, `salmon up` puts the album it uploads in `download_directory` under its new name
(`folder_template`), and makes the conversions (MP3, 16-bit) there too. What changes between setups is who seeds
from that folder, and what happens to the folder you started from.

## 1. Torrent client on the same machine

salmon and the torrent client see the same disk (one machine, or a NAS). The client seeds straight from
`download_directory`.

```toml
[directory]
download_directory = '/data/seeding'   # the folder your torrent client seeds from

[upload.formatting]
remove_source_dir = true               # remove the folder you started from once the run has uploaded it

# Optional: add the torrents to the client directly. Without a [[seedbox]], put the .torrent
# files in a watch folder instead (dottorrents_dir).
[[seedbox]]
name = "local"
type = "local"
torrent_client = "qbittorrent+http://admin:password@127.0.0.1:8080"
directory = ""                         # empty: the client's save path is download_directory
```

Folder layout:

```
/data/seeding/
├── incoming/                      ← put new albums here
│   └── some album [FLAC]/
├── Artist - Title (2024) [WEB FLAC]/   ← made by salmon, seeded
└── Artist - Title (2024) [WEB MP3]/    ← conversions, seeded
```

What happens:

1. Move the album into `/data/seeding/incoming/` (`mv`, or a plain copy).
2. `salmon up /data/seeding/incoming/some\ album\ \[FLAC\]` (or pick it in `salmon web`).
3. salmon hardlinks it to `/data/seeding/<new name>`, which is instant on the same disk, and works on that folder.
4. With `remove_source_dir = true`, it removes `incoming/some album [FLAC]` when the run ends, after an upload (a run that uploads nothing, or is aborted, keeps it). One copy is left, the one the
   client seeds.

The folder you started from is **kept** (salmon says why) when:

- it shares files with another folder through a hardlink or symlink, for example a folder your client is
  already seeding, hardlinked into `incoming`. salmon then works on a real copy and leaves the original alone,
  so it never deletes files another torrent still seeds. Move albums into `incoming`, don't hardlink them;
- it is in `library_dirs` (see 3 below);
- the run is a `--dry-run` or `--skip-flac-upload`, which work on a throwaway copy;
- it already has its final name, directly in `download_directory`: nothing is copied or removed, it is seeded
  where it is.

Keep `incoming` on the same disk as `download_directory`: across disks the hardlink becomes a full copy, slower
but otherwise the same.

`salmon web` only lists `download_directory` and `library_dirs`, so an `incoming` folder inside
`download_directory` is also the one place the browser can pick new albums from and still remove them.

**Docker:** the client is given `download_directory` as the save path, so mount that folder at the same path in
salmon's container and in the client's. For hardlinks, `download_directory` must be inside the same mount as the
albums: see [Hardlinks in Docker](https://github.com/smokin-salmon/smoked-salmon/wiki/Installation#hardlinks-in-docker).

## 2. Remote seedbox (rclone)

salmon runs on one machine (home server, VPS) and the torrent client on another. salmon copies each folder to the
seedbox with rclone, then adds the torrent to the client there.

```toml
[directory]
download_directory = '/home/me/salmon/staging'   # local working folder, not seeded

[upload.formatting]
remove_source_dir = true

[[seedbox]]
name = "seedbox"
type = "rclone"
url = "seedbox"                          # the rclone remote's name (rclone listremotes)
directory = "/home/user/torrents/music"  # where the folders go on the remote, and the client's save path
torrent_client = "qbittorrent+http://admin:password@seedbox.example:8080"
extra_args = ["--checksum", "-P"]
```

What happens:

1. salmon renames the album into `download_directory` and makes the conversions there, as in setup 1.
2. For each folder, it runs `rclone copy <folder> seedbox:/home/user/torrents/music/<folder name>`.
3. It adds the torrent to the client with `directory` as the save path. If the copy failed, that torrent is not
   added.
4. With `remove_local_after_copy = true` on the seedbox (since 0.21.0), it then removes the folder from
   `download_directory`, when everything went right on every seedbox. Not with a client that watches
   `dottorrents_dir`, and not if you cross-upload later: `salmon cross-upload` reads the files from
   `download_directory`.

Only the folder's name is taken from the local side: `download_directory` can be anywhere, and never appears in
a path on the seedbox. It needs room for the album and its conversions, plus one more copy for library albums,
`--dry-run` and `--skip-flac-upload` (in `download_directory/.salmon-staging`).

**Paths seen by the client:** when the client sees the files under another path than rclone does (an SFTP
remote rooted elsewhere), `--sftp-path-override` in `extra_args` sets it. With `"@/volume3"` and
`directory = "/music"`, rclone copies to `/music` on the remote and the client is given `/volume3/music`. Without
the `@`, the client is given the override as it is.

**File names:** if rclone changes the Unicode form of file names (`--local-unicode-normalization` in
`extra_args`), set `torrent_name_normalization = "NFC"` under `[upload]`, or the client will not find the files.

**What is left locally:** the renamed folder and the conversions stay in `download_directory` after the copy.
salmon does not remove them. Delete them once the seedbox is seeding, or keep them if you plan to
`salmon cross-upload` those torrents later: cross-upload reads the files from
`download_directory/<the torrent's folder>`.

## 3. Albums from your library

Your curated music folder, which salmon must never change.

```toml
[directory]
download_directory = '/data/seeding'
library_dirs = ['/data/music']
```

An album inside `/data/music` is copied (a real copy, never a hardlink) into `download_directory` under its new
name, and the upload works on the copy. The original is never retagged, renamed or removed, whatever
`remove_source_dir` says. The copy is then seeded as in setup 1, or copied to the seedbox as in setup 2.

An album that shares files with another folder through a hardlink or symlink gets the same treatment, with or
without `library_dirs`. So does an album reached through a symlinked folder inside a library, such as
`/data/music/Artist` linking to another disk (since 0.22.0).

`library_dirs` must not contain `download_directory`, `dottorrents_dir` or `tmp_dir`, nor be inside
`download_directory` or `tmp_dir`. Each path counts as written: since 0.22.0, a `download_directory`,
`dottorrents_dir` or `tmp_dir` inside a library is refused even when it is a symlink to a folder outside, as salmon
would write through a folder that appears in the library. Move it out of the library.

## 4. Seeding your library as it is

Your albums already sit in one folder, named the way you want, and you want to seed them from there without a
second copy (for example on mergerfs or SnapRAID, where hardlinks are not an option). Make that folder
`download_directory`, and leave `library_dirs` unset:

```toml
[directory]
download_directory = '/data/music'   # your library, each album directly inside it
tmp_dir = '/data/scratch'            # optional: spectrals outside the album folders
```

When salmon offers a new folder name, answer **n**: the album already has its final name directly in
`download_directory`, so nothing is copied and the client seeds it where it is. `-yyy` accepts the new name, so
run without it, or set `folder_template` to the names you already use.

- salmon writes to the album itself (tags, a missing cover, oversized embedded pictures): that is what gets
  uploaded and seeded, so don't retag it afterwards.
- Conversions (MP3, 16-bit) are made in `download_directory` too, next to your albums.
- Only albums directly inside `download_directory` are seeded in place. With an `Artist/Album` layout, each
  album is copied to `download_directory/<new name>`.

## What you clean up yourself

| Setup | Folder you started from | Renamed folder and conversions in `download_directory` |
|---|---|---|
| 1. Same machine | Removed with `remove_source_dir`, unless it shares files with another folder | Seeded: keep |
| 2. rclone seedbox | Removed with `remove_source_dir`, unless it shares files with another folder | Left: delete once seeding, or keep to cross-upload; `remove_local_after_copy` removes it |
| 3. Library album | Never touched | As in 1 or 2 |
| 4. Library as `download_directory` | Seeded where it is | Conversions next to your albums: keep |
