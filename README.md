# hackwimbledon

The [HackWimbledon](https://hackwimbledon.org) website, built with [Hugo](https://gohugo.io/) and the [Ananke](https://github.com/gohugo-ananke/ananke) theme.

## Development

```zsh
hugo server
```

## Updating the Ananke theme

```zsh
# Get the latest version (or pin a specific one)
hugo mod get github.com/gohugo-ananke/ananke/v2@latest

# Regenerate the vendor directory
hugo mod vendor

# Check for warnings or errors
hugo build
```

After updating, check whether the project's copy of the theme's `baseof.html` needs updating against the new theme version. The only intended difference is `.Title` in place of the deprecated `.Params.Title` in the `<title>` element:

```zsh
diff layouts/baseof.html \
     _vendor/github.com/gohugo-ananke/ananke/v2/layouts/baseof.html
```

The header is built with the theme's header hooks, not by overriding the theme's header partials (deprecated in Ananke v3, see [#1120](https://github.com/gohugo-ananke/ananke/issues/1120)). The project's header component is `layouts/_partials/hooks/header/sitetitle.html`, configured in `[params.ananke.header]` in `config.toml`.

The files `head-additions.html`, `site-scripts.html`, and `tags.html` in `layouts/_partials/` are project-specific and do not need to be checked against the theme.

## Images

We prefer AVIF for photos in posts: it is much smaller than JPEG at similar quality, and Hugo can resize it for the header and body images. Keep logos, line art and SVGs in their existing formats.

Default settings, with ImageMagick (`magick`) and `avifenc` (libavif):

```zsh
magick photo.jpg -auto-orient -strip -resize 1600x1600\> photo.png
avifenc -q 55 -s 4 photo.png photo.avif
```

- `-auto-orient` applies the EXIF rotation before it is stripped.
- `-strip` removes metadata, including camera and location data.
- `-resize 1600x1600\>` shrinks the long edge to 1600px and never enlarges smaller images.
- `-q 55` is the quality (0-100, higher is better); `-s 4` is the encoder speed (0-10, lower is slower and smaller).

Screenshots with text need a higher quality, and no resize if they are already under about 1600px wide: use `avifenc -q 80 -s 4` on the PNG. That kept terminal and web page text crisp at around a tenth of the PNG size.

Check the result by eye. Raise `-q` for images with fine detail or text.

Post images live in the post's bundle folder (`content/news/<post>/images/`). Set `featured_image` in the front matter to use one as the post's header and thumbnail. Posts without one get the site header image (`/img/hwback2.jpg`) on the post page and no thumbnail on the home page.
