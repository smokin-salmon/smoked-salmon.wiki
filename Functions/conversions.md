Bloated releases in 24bit FLAC may not be the ideal format to upload; an MP3 alternative to an existing FLAC may also be desirable. Salmon commands to easily make these conversions are `transcode` and `downconv`, which convert FLAC to MP3 320 or V0 and downconvert and, if necessary, downsample 24bit FLAC to 16bit FLAC, respectively. Downconversions will detect the sample rate and downsample the FLAC to a standard rate. Sample rates in the 44.1kHz family (88.2kHz, 176.4kHz, etc.) will be downsampled to 44.1kHz, and those in the 48kHz family (96kHz, 192kHz, etc.) will be downsampled to 48kHz.

Folder names will be manipulated so the resultant converted directory does not share a folder name with the source directory. For downconversions, `24bit FLAC` or similar variations will be replaced by `FLAC`. For transcodes, `FLAC` will be replaced by `MP3` and the bitrate/preset appended to the folder name. If any replacement values are not present in the source folder name, they will be appended.

To use the transcoding commands, you must have `flac` and `lame` installed and available in your `PATH`. You can verify this with `salmon health`.

You can also recompress FLAC files with salmon using the `compress` command.

## Transcode

`320` or `V0` must be specified with the `--bitrate` / `-b` flag. Only FLAC files will be transcoded to MP3. All other files (images, logs, cue sheets, etc.) will be copied. This command will error if lossy files are found in the source folder.

Transcoding uses a direct `flac | lame` pipe — no intermediate WAV files are written to disk:

```bash
flac -Vdsc -- input.flac | lame [quality flags] --add-id3v2 --ignore-tag-errors - output.mp3
```

Tags and embedded cover art are copied from the source FLAC files to the output MP3 files. FLAC files are transcoded concurrently (controlled by `simultaneous_threads` in `[upload]`).

### Supported bitrates

| Flag | LAME settings | Description |
|------|--------------|-------------|
| `V0` | `-V 0 --vbr-new` | Variable bitrate, ~245 kbps average |
| `320` | `-h -b 320` | Constant bitrate 320 kbps |

### Example transcode

```console
$ salmon transcode -b 320 "Artist - Album [WEB FLAC]"
Transcoding 01. Track One.flac
Transcoding 02. Track Two.flac
Transcoding 03. Track Three.flac
Copy cover.jpg
```

Output folder: `Artist - Album [WEB MP3 320]`

## Downconversion

Only the 24bit FLAC files in the folder will be downconverted using SoX with triangular dithering. All other files, including 16bit FLACs, images, and logs, will be copied to the destination folder unchanged.

The SoX command used for each file:

```bash
sox input.flac -R -G -b 16 output.flac rate -v -L <target_rate> dither
```

### Example downconversion

```console
$ salmon downconv "Artist - Album [WEB 24bit FLAC]"
Copy cover.jpg
Converting 01. Track One.flac
Converting 02. Track Two.flac
Converting 03. Track Three.flac
```

Output folder: `Artist - Album [WEB FLAC]`

## Recompression

This will recompress all FLAC files in the folder to the compression level configured in `[upload.compression]` → `flac_compression_level` (default: 8, the maximum). This is a lossless operation — only the container compression ratio changes.

### Example recompression

```console
$ salmon compress "Artist - Album [WEB FLAC]"
Recompressing 01. Track One.flac...
Recompressing 02. Track Two.flac...
Recompressing 03. Track Three.flac...
```

You can also trigger recompression during an upload with the `--compress` / `-c` flag:

```bash
salmon up /path/to/album -s WEB --compress
```
