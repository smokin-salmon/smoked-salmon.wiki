The spectrals command allows you to generate spectrals for a folder of audio files, upload them to an image host, and receive the links to them as output. The spectrals are deleted at the end of this process; however, you can preserve them with the `--no-delete-specs` / `-nd` flag. You can also receive BBCode output for spectral uploading with the `--format-output` / `-f` flag. If you want the output of this command to be copied to your clipboard, set the `copy_uploaded_url_to_clipboard` config option to `true` under `[upload.description]`.

In the event of multi-disc torrents, spectral IDs will continue to increment and not reset for the track numbers of the second disc.

By default, spectrals are served through salmon's built-in web server and a link is printed to stdout. You can access them at `http://127.0.0.1:55110/spectrals` (or whatever host/port you have configured under `[upload.web_interface]`). Press Enter in the terminal once you are finished viewing to continue the upload process.

On Linux, you can optionally use `feh` as a native image viewer instead of the web interface by setting `native_spectrals_viewer = true` under `[upload]` in `config.toml`. `feh` must be installed and available in your `PATH`. You can control whether it opens in fullscreen mode with the `feh_fullscreen` option (default: `true`).

On Windows, spectrals are opened with the system default image viewer when `native_spectrals_viewer = true`.

Read the [webserver page](Functions/webserver) to learn more about web server configuration, including SSH port forwarding and reverse proxy setup.

## Spectral storage location

By default, spectrals are generated in a `spectrals_<foldername>` subdirectory inside the album folder itself. If you set `tmp_dir` under `[directory]` in your config, spectrals will be generated there instead — useful when your music library is on a slow disk and you want spectral generation to happen on a faster one.

After the upload process completes, the spectral folder is automatically deleted unless `--no-delete-specs` is passed.

## Example spectral generation and uploading

```console
$ salmon specs -f "Panic! At The Disco - Pray For The Wicked (2018) [WEB FLAC] {Fueled By Ramen}"

Checking lossy master / spectrals...
Finished generating spectrals.
Spectrals are available at http://127.0.0.1:55110/spectrals . Press enter once you are finished viewing to shut down the webserver:

Is this release lossy mastered? [y]es, [N]o, [r]eopen spectrals, [a]bort, [d]elete folder [N]:
What spectral IDs would you like to upload? ("*" for all) []: 1
Uploading spectrals for 01. (Fuck A) Silver Lining.flac...
[hide=01. (Fuck A) Silver Lining.flac][img=https://ptpimg.me/0ebopc.png][img=https://ptpimg.me/5x4y20.png][/hide]
```

## Checking spectrals for an existing torrent

Use `salmon checkspecs` to generate spectrals for an existing torrent (identified by its ID or URL) and optionally update its description on the tracker:

```console
$ salmon checkspecs -i 12345 -t RED /path/to/local/files
```

The tracker is inferred automatically if you provide a full URL instead of a bare ID:

```console
$ salmon checkspecs -i "https://redacted.sh/torrents.php?id=...&torrentid=12345"
```

After generating and reviewing the spectrals, salmon will ask whether to update the torrent description with BBCode spectral links and whether to report the torrent for Lossy Master Approval (LMA) if applicable.