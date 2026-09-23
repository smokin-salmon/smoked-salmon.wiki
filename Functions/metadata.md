This script searches multiple sites for metadata, and compiles information in a similar fashion to YADG. Bandcamp, MusicBrainz, Apple Music, Discogs, Beatport, Deezer, Tidal, and Qobuz are used. Searching for releases is supported on all the sources, as well as getting information for one single specific release. This part of the script is primarily incorporated into the tagging process, but it can also be used independently to search or scrape metadata and generate descriptions.

## Copyright / Label

Some metadata sources do not provide label information, but they do provide a copyright. Sometimes this is the label, sometimes this is the artist themselves, other times it is some crackpot nothing. It is a very messy field full of useless strings, but salmon regexes out a lot of the cruft and leaves only the name of the copyright holder. Typically, with few exceptions (e.g. Hammock), whenever one comes across the artist name as the label/copyright name, the release can be labeled `Self-Released` or `Not On Label`.

## Description Generation

The description generated for uploads can also be created independently from metadata sources using `salmon descgen`. Multiple links are accepted. If the `copy_uploaded_url_to_clipboard` config option is set to `true`, the generated description will be copied to the clipboard.

## Source Overviews

### Bandcamp

Bandcamp is an independent music platform. The scraping is messy and can result in weird metadata, but it will usually work. Bandcamp is not recommended as a metadata source for compilations. Their genres are very messy and full of riff-raff, and as a result they are based on a whitelist. The genres are mapped to a standard list of tracker-compatible genre strings.

### MusicBrainz

MusicBrainz is a community-edited music encyclopedia. Their data is comprehensive for well-known releases, especially physical media. Search quality can be inconsistent for obscure or digital-only releases. They provide good ISRC, catalog number, and release country data.

### Apple Music

Apple Music carries music of all genres and has a large catalog. Multiple regional storefronts can be searched simultaneously, controlled by the `storefronts` option in `[metadata.apple_music]`. Metadata quality is generally good for mainstream releases. No API key is required.

### Discogs

Discogs is a large music database and a marketplace for physical music content. They expose an API which allows us to get information about releases they have. They are an invaluable source for physical media; less so for web releases. They will still come through sometimes. As a metadata source, they are superb for label, catalog number, and release year data. Requires a `discogs_token` in `[metadata]`.

### Beatport

Beatport is a major electronic music store. They do not have information for most non-electronic music, although some other genres, for example Grime, Reggae, and Funk are also sold there. Their releases will usually have label and catalog numbers, but sometimes the catalog numbers are the UPC code, which is removed by salmon. They will also sometimes have reviews, which are included by salmon into the description of a release. They have a decent but slow search, and do not categorize any artists as guests, which can cause issues.

### Qobuz

Qobuz is a high-resolution music streaming service. It provides good label and catalog number information, and often has accurate genre data. However, its genre tags may be in non-English languages depending on your region. If this is an issue, set `no_genres_from_qobuz = true` in `[metadata.qobuz]`. Requires `app_id` and `user_auth_token` in `[metadata.qobuz]` — see the [Configuration](../Configuration) page for instructions on obtaining these credentials.

### Tidal

Tidal has a lot of releases available for metadata scraping; however, the formatting is not consistent and the artists can be fucky. No catalog information is provided. It is good pretty much only as a base for downloaded content. Requires `client_id` and `client_secret` in `[metadata.tidal]`; the [Configuration](../Configuration) page explains how to get them. Multiple regions can be configured via `regions` in the same section.

### Deezer

Deezer is very similar to Tidal; it will sometimes have more information available (it at least has a genre), but is also really only good as a base for downloaded content. No API key is required.

## Example metadata scrape

```console
$ salmon meta https://www.deezer.com/album/47347952

{'artists': [('G-Eazy', 'main'), ('A$AP Rocky', 'guest'), ('Cardi B', 'guest')],
 'catno': None,
 'comment': None,
 'cover': 'https://cdns-images.dzcdn.net/images/cover/....jpg',
 'date': '2017-09-08',
 'edition_title': None,
 'genres': ['Rap/Hip Hop'],
 'group_year': 2017,
 'label': 'RCA Records',
 'rls_type': 'Single',
 'title': 'No Limit',
 'tracks': {1: {1: {'artists': [('G-Eazy', 'main'),
                                ('A$AP Rocky', 'guest'),
                                ('Cardi B', 'guest')],
                    'disc#': 1,
                    'isrc': 'USRC11702117',
                    'title': 'No Limit',
                    'track#': 1}}},
 'upc': '886446711249',
 'year': 2017}
```

## Example search

```console
$ salmon metas G-Eazy No Limit
Searching Bandcamp, MusicBrainz, Apple Music, Discogs, Beatport, Qobuz, Tidal, Deezer

Results from MusicBrainz:
> EXILE - No Limit {Tracks: 4} {CD} rhythm zone https://musicbrainz.org/release/94fa3e26-8395-437b-bfb3-4452a515c92e
> Art Pepper - No Limit {Tracks: 5} {CD} Contemporary https://musicbrainz.org/release/f253a2d5-cfe0-4dd5-90b5-6c357dd3b15d

Results from Apple Music:
> [E] G-Eazy - No Limit (feat. A$AP Rocky & Cardi B) - Single {Tracks: 1} 2017 RCA Records https://music.apple.com/us/album/1278388839
> [C] G-Eazy - No Limit (feat. A$AP Rocky & Cardi B) - Single {Tracks: 1} 2017 RCA Records https://music.apple.com/us/album/1278381375

Results from Tidal:
> [DE] [E] G-Eazy - No Limit {Tracks: 1} 2017 RCA Records https://tidal.com/album/78229033
> [DE] [E] G-Eazy - No Limit REMIX {Tracks: 1} 2017 RCA Records https://tidal.com/album/82315348

Results from Discogs:
> G-Eazy - The Beautiful & Damned {Album, CD} 2017 CD RCA 88985-46750-2 https://www.discogs.com/release/11270141
> G-Eazy - The Beautiful & Damned {LP, Album, Vinyl} 2018 Vinyl RCA 88985-46750-1 https://www.discogs.com/release/12010755

Results from Beatport:
> G-Eazy, A$AP ROCKY, Cardi B - No Limit BPG/RVG/RCA Records https://pro.beatport.com/release/no-limit/2103596

Results from Deezer:
> G-Eazy - No Limit {Tracks: 1} 2017 https://www.deezer.com/album/47347952
> G-Eazy - No Limit REMIX {Tracks: 1} 2017 https://www.deezer.com/album/53293952

No results found from Bandcamp.
No results found from Qobuz.
```

## Example Description Generation

```console
$ salmon descgen https://tidal.com/album/78229033
Getting metadata from Tidal.

Description:

[b][size=4]Tracklist[/b]

[b]01.[/b] G-Eazy (feat. A$AP Rocky & Cardi B) - No Limit

[b]More info:[/b] 
[pad=0|3][url=https://tidal.com/album/78229033][img]https://ptpimg.me/dhyvs6.png[/img] 
Tidal[/url][/pad]
```