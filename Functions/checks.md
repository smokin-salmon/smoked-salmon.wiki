The `salmon check` subcommand group lets you run quality and integrity checks on audio files and CD rip logs independently of the upload process. All of these checks also run automatically during `salmon up`, and each one has a corresponding flag to skip it if needed.

## Log Checking

CD rip log files are scored and verified with `salmon check log`. Scoring is handled by [Cambia](https://github.com/arg274/cambia) via the `pycambia` package — no external logchecker binary is required.

Three operations are performed: the log is parsed and given a score from 0 to 100, the embedded checksum is verified to confirm the log has not been edited, and the CRC32 values recorded in the log are compared against the actual audio in the FLAC files. A score below 100 means the torrent will be trumpable on most trackers. A checksum mismatch indicates the log has been tampered with and will block the upload entirely. A CRC mismatch means the audio files do not match what was recorded during the rip, which will also block the upload.

Range rip logs (where a single CRC covers the entire disc rather than individual tracks) are handled correctly. Salmon reconstructs the full disc audio by concatenating the decoded PCM from each track in order, inserting silence for pre-gap sectors as indicated by the TOC, and comparing the result against the range CRC. This matches the behaviour of EAC and XLD range rips exactly.

```bash
salmon check log /path/to/album/
salmon check log /path/to/album.log
```

During upload, use `--skip-log-check` to bypass log checking for CD source releases.

### Example log check

```console
$ salmon check log "Artist - Album (2021) [CD FLAC]/"

Checking log: Artist - Album (2021).log
Score: 100/100
Checksum: valid
CRC: all tracks OK
```

## Audio Integrity

FLAC files are verified using `flac -wt`, which decodes the stream without writing output and reports any decoding errors. MP3 files are checked with `mp3val`, which detects structural problems such as invalid frame headers and truncated frames.

If an integrity failure is found, salmon offers to sanitize the file. For FLAC files this means re-encoding at the configured compression level and cleaning up metadata blocks via `metaflac`. For MP3 files, `mp3val -f` is run in fix mode. In both cases the original file is renamed to `.corrupted` before sanitization begins, and restored if sanitization fails.

```bash
salmon check integrity /path/to/album/
salmon check integrity /path/to/file.flac
salmon check integrity /path/to/file.mp3
```

During upload, use `--skip-integrity-check` to bypass.

## MQA Detection

`salmon check mqa` scans a FLAC file for MQA (Master Quality Authenticated) content. MQA is a proprietary codec that embeds high-resolution audio data in the least-significant bits of an otherwise standard FLAC file. Because the lossless container actually contains lossy-encoded data, MQA files are generally not permitted as lossless uploads on RED or OPS.

Detection works by decoding the first second of audio as 32-bit PCM stereo, XOR-ing the left and right channel samples, and searching for the MQA magic syncword (`0xBE0498C88`, 36 bits) across 8 bit positions. Only the first second of audio is analysed to keep the check fast.

```bash
salmon check mqa /path/to/file.flac
salmon check mqa /path/to/album/
```

During upload, only the first audio file in the folder is checked as a representative sample. Use `--skip-mqa` to bypass.

## Upconvert Detection

`salmon check upconv` checks whether 24-bit FLAC files may have been upsampled from a lower bit depth. An upconvert is a file originally recorded or mastered at 16-bit that has been re-encoded as 24-bit; the additional bits carry no real audio information. Uploading these as genuine hi-res releases is against the rules on most trackers.

Detection uses `flac -ac` (analyse mode), which reports wasted bits per audio block. If the average wasted bits across the file is 8 or more, it is flagged as likely upconverted. A genuine 24-bit recording will use all 24 bits of precision, while a 16-bit source padded to 24-bit will leave the lower 8 bits consistently empty.

```bash
salmon check upconv /path/to/album/
salmon check upconv /path/to/file.flac
```

During upload, this check runs only for 24-bit FLAC files. Use `--skip-up` to bypass.

## Important Notes

The upconvert check is a heuristic, not a definitive test. Some genuine 24-bit recordings — particularly those mastered from analogue sources or with heavy noise shaping — may score above the threshold and be flagged incorrectly. Conversely, upconverts that use dithering may not be detected at all. Always apply your own judgement alongside this check.

The MQA detection is also heuristic. False positives are extremely rare in practice, but theoretically possible.

## Duplicate Detection

In addition to the audio checks, salmon checks for duplicate uploads on the tracker before submitting. The `check_recent_uploads` option under `[upload.requests]` compares the release against recently uploaded torrents using fuzzy string matching; the sensitivity is controlled by `log_dupe_tolerance` (default: `0.5`, range `0.0`–`1.0`). The `check_requests` option searches for existing torrent groups matching the artist and album, and offers to upload into an existing group if one is found. An optional last-minute dupe check immediately before final submission is available via `last_minute_dupe_check`.

Note that dupe checking is not perfect and may fail with special characters such as umlauts. It is always worth checking manually for releases with non-ASCII characters in the title or artist name.