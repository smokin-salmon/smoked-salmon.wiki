salmon has support for image uploading via the command line, to many different image hosts. Some of them require special authentication, while others will work out of the box. Each image host listed below has its setting value as the title.

```console
Usage: salmon images [OPTIONS] COMMAND [ARGS]...

  Create and manage uploads to image hosts

Options:
  -h, --help  Show this message and exit.

Commands:
  ls      View previously uploaded images
  up      Upload images to an image host
```

### Upload

The upload command will upload an image to an image host of your choice. By default, it uses the `image_uploader` configuration option under `[image]`. You can specify a custom image host with the `--image-host` / `-i` flag. The available options are listed below (the titles of every image host section are the valid option values). Every upload made with the `images up` command is saved in the local database for you to view later.

### List

This lists all the images previously uploaded with the `images up` command. It provides a numerical ID, the timestamp, the URL, and if the host supports it, a deletion URL. By default, the most recent 20 image uploads are shown, but a different number can be specified with the `--limit` / `-l` flag. Similarly, older uploads can be shown by offsetting the list with the `--offset` / `-o` flag. If you wanted to view the most recent 50 uploads starting at the 100th most recent upload, you would use the following flags: `--limit 50 --offset 100`.

## Image Hosts

### ptpimg

The official image host for Redacted. Does not offer image deletion. While ptpimg does allow miscellaneous personal uploads, it is recommended to use this image host only for RED-related images. Requires a `ptpimg_key` in `[image]`. Get it by logging into ptpimg, opening Developer Tools, going to the Elements tab, and searching for `api_key`.

### ptscreens

PTScreens image host. Requires a `ptscreens_key` in `[image]`. Get it from Settings → API in your account.

### oeimg

OEImg image host. Requires an `oeimg_key` in `[image]`. Get it from Settings → API in your account.

### imgbb

ImgBB is a well known image host that offers image deletion. Requires an `imgbb_key` in `[image]`. Get it from the About → API section of your account.

### catbox

catbox.moe is a reliable, free image host that works out of the box with no authentication required. This is the **default image host in the code** (i.e. when no `[image]` section is present in your config). The `config.default.toml` template sets ptpimg as the default instead, so if you generated your config from the template you will need to change this manually if you prefer catbox.

### imgbox

imgbox is another free image host that works without authentication.

## Removed Hosts

**imgur**: Support has been removed. imgur restricted their API significantly and is no longer a viable option for anonymous uploads.

**emp**: Support has been removed.

**mixtape**: mixtape.moe no longer exists.

**vgy**: vgy does not allow images to be used for torrent site-related purposes and no longer allows uploading without logging in. Support has been removed.