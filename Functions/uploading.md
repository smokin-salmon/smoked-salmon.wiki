There are multiple sources for uploading a torrent. The base uploader functionality of salmon uploads a folder on your disk to a Gazelle-based tracker, running it through the entire metadata process and then handling the generation of details for the upload. On top of the metadata process, spectrals will be generated and opened for review. Lossy master status will be specified then, along with selecting spectrals to upload to an image host of choice and hyperlink in the torrent description. **Please be respectful of image hosts when uploading spectrals. Uploading 30 spectrals per album is unnecessary — only a few are required to demonstrate the quality of the album.** Multiple tracks can be selected by entering multiple integers with a space delimiter. If the lossy master status is set to true during the upload procedure, the torrent will be automatically reported by the script for approval.

While this script does automate much of the boring work associated with uploading, it is not meant to lower the amount of scrutiny that should be applied to uploaded torrents. Manual confirmation is required for each step of the upload process, so please do not speed-confirm parts of the upload process out of laziness. You are still responsible for your uploads made with this tool, although hopefully this tool reduces the amount of manual preparation required for well-made uploads.

The dupe checking is not perfect. Specifically, it fails with special characters like umlauts. Please check those manually.

## Exit codes

Since 0.24.0, `salmon up` exits with:

| Code | Meaning | What to do |
|---|---|---|
| `0` | Everything it set out to upload went up. A skipped tracker (`[s]kip`) counts. | Nothing. |
| `1` | No tracker can have taken an upload. | A retry is safe; keep the album. |
| `2` | A usage error (an unknown option, a missing argument). | Fix the command. |
| `3` | A tracker may have taken an upload, or refused one: a torrent is up, an upload was refused, an outcome is unknown, or a seedbox copy or client add failed. | Don't retry the whole run, and don't delete the album. Check the tracker first. |

A script that retries `salmon up` until it succeeds should stop on `3` and give up after a few `1`s. A `3` doesn't mean the source folder is still there: `remove_source_dir` may have removed it, and the renamed folder in `download_directory` holds the album (unless `remove_local_after_copy` moved it to the seedbox). Other commands exit `1` after "There was an error" or a missing dependency.

## Example search and upload process

```console
$ salmon up "/home/user/music/Kordz & Lontalius - Accept & Connect (2018) {Majestic Casual Records}" -s WEB

Processing /home/user/music/Kordz & Lontalius - Accept & Connect (2018) {Majestic Casual Records}
Uploading from WEB.

No groups found on RED matching this release.

Checking lossy master / spectrals...
Finished generating spectrals.
Spectrals are available at http://127.0.0.1:55110/spectrals . Press enter once you are finished viewing to shut down the webserver:

Is this release lossy mastered? [y]es, [N]o, [r]eopen spectrals, [a]bort, [d]elete folder [N]:
What spectral IDs would you like to upload? ("*" for all) []:

Checking metadata...

Previous metadata:
> TRACK COUNT   : 2
> ARTISTS:
>>>  Kordz [main]
>>>  Lontalius [main]
> TITLE         : Accept & Connect
> GROUP YEAR    : 2018
> YEAR          : 2018
> EDITION TITLE : None
> LABEL         : Majestic Casual Records
> CATNO         : None
> GENRES        :
> RELEASE TYPE  : Single
> COMMENT       : None

Results for Beatport:
> 01 Lontalius, Kordz, Zagareli & Strings - Accept & Connect Majestic Casual Records | https://pro.beatport.com/release/a/2368494

Results for Tidal:
> 02 [DE] [C] Kordz - Accept & Connect {Tracks: 2} 2018 Majestic Casual Records | https://tidal.com/album/93209990

Results for Deezer:
> 03 Kordz - Accept & Connect {Tracks: 2} 2018 | https://www.deezer.com/album/...

No results found from Bandcamp.
No results found from MusicBrainz.
No results found from Apple Music.
No results found from Discogs.
No results found from Qobuz.

Which metadata results would you like to use? Other options: paste URLs, [m]anual, [a]bort, prefix choice or URL with "*" to indicate source (WEB): 1 2 3

Pending metadata:
> TRACK COUNT   : 2
> ARTISTS:
>>>  Kordz [main]
>>>  Lontalius [main]
>>>  Zagareli [main]
>>>  Strings [main]
> TITLE         : Accept & Connect
> GROUP YEAR    : 2018
> YEAR          : 2018
> EDITION TITLE : None
> LABEL         : Majestic Casual
> CATNO         : MR 309
> GENRES        : Hip Hop; Rhythm & Blues; Electronic; Downtempo
> RELEASE TYPE  : Single
> COMMENT       : None

Are there any metadata fields you would like to edit? [a]rtists, artist a[l]iases, [t]itle, [g]enres, [r]elease type, [y]ears, [e]dition info, [c]omment, trac[k]s, [n]othing: l
# Input for the aliasing:
# Zagareli -->
# Strings --> Zagareli & Strings

Pending metadata:
> TRACK COUNT   : 2
> ARTISTS:
>>>  Kordz [main]
>>>  Lontalius [main]
>>>  Zagareli & Strings [main]
> TITLE         : Accept & Connect
> GROUP YEAR    : 2018
> YEAR          : 2018
> EDITION TITLE : None
> LABEL         : Majestic Casual
> CATNO         : MR 309
> GENRES        : Hip Hop; Rhythm & Blues; Electronic; Downtempo
> RELEASE TYPE  : Single
> COMMENT       : None

Are there any metadata fields you would like to edit? [a]rtists, artist a[l]iases, [t]itle, [g]enres, [r]elease type, [y]ears, [e]dition info, [c]omment, trac[k]s, [n]othing: n

Proposed tag changes:
> 02. Kordz - Accept & Connect (Orchestral Edit).flac
  artist               ••• Kordz >>> Kordz & Zagareli & Strings

Album tags (applied to all):
> album         ••• Accept & Connect
> genre         ••• None >>> Downtempo; Electronic; Hip Hop; Rhythm & Blues
> date          ••• 2018 >>> 2018
> label         ••• Majestic Casual Records >>> Majestic Casual
> catalognumber ••• None >>> MR 309
> albumartist   ••• Kordz & Lontalius >>> Various
> upc           ••• 425132263251

Would you like to auto-tag the files with the updated metadata? [Y/n]:

Retagged files.

Checking tags...
> artist: Kordz & Lontalius
> title: Accept & Connect
> isrc: DEVF11800390
> tracknumber: 1
> discnumber: 1
> tracktotal: 2
> disctotal: 1
> album: Accept & Connect
> genre: Downtempo; Electronic; Hip Hop; Rhythm & Blues
> date: 2018
> label: Majestic Casual
> catalognumber: MR 309
> albumartist: Various
> upc: 425132263251

Are the above tags acceptable? ([n] to open in tag editor) [Y/n]:

Renaming folder...
Old folder name        : Kordz & Lontalius - Accept & Connect (2018) {Majestic Casual Records}
New pending folder name: Kordz, Lontalius, Zagareli & Strings - Accept & Connect (2018) [WEB FLAC] {Majestic Casual}

Would you like to replace the original folder name? [Y/n]:

Is the new folder name acceptable? [Y/n]:
Renamed folder to Kordz, Lontalius, Zagareli & Strings - Accept & Connect (2018) [WEB FLAC] {Majestic Casual}.

Proposed filename changes:
   02. Kordz - Accept & Connect (Orchestral Edit).flac >>> 02. Kordz & Zagareli & Strings - Accept & Connect (Orchestral Edit).flac

Would you like to rename the files? [Y/n]:

Checking folder structure...
No paths exceed 180 characters in length.
No zero length folders were found.
File extensions have been validated.

Would you like to upload the torrent? (No to re-run metadata section) [Y/n]:
Uploading cover to ptpimg... done! https://ptpimg.me/94941j.jpg
Generating torrent file... done!
Uploading torrent...

Successfully uploaded https://redacted.sh/torrents.php?torrentid=1960632 (Kordz, Lontalius, Zagareli & Strings - Accept & Connect (2018) [WEB FLAC] {Majestic Casual}).
```