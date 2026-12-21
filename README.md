# lychee-tools.github.io

Source of the landing page at <https://lychee.tools> for the open-source project
[Lychee](https://github.com/lychee-tools).

Build AI apps fast from plug-and-play services.

The site is a single static file, `index.html` (inline CSS, no build step).
`CNAME` binds the custom domain `lychee.tools`.

## Preview locally

Open `index.html` in a browser, or serve the directory:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Hosting

- **Pages:** GitHub Pages serves the `main` branch (root); every push to `main` republishes the site.
- **DNS:** Cloudflare zone `lychee.tools` with DNS-only (not proxied) records:
  apex `A`/`AAAA` records pointing at GitHub Pages, and `www` as a `CNAME` to `lychee-tools.github.io`.
  Records stay DNS-only so GitHub can issue and renew the HTTPS certificate.
- **HTTPS:** enforced in the repository's Pages settings.

## Brand assets

Use the [light](brand/wordmark-light.svg) and [dark](brand/wordmark-dark.svg)
wordmarks in site headers or README files. Select the dark version with a
`<picture>` source using `prefers-color-scheme: dark`, and use the light version
as the fallback, as in [the landing page](index.html). The lettering is outlined
from [Inter Bold](https://github.com/rsms/inter) (SIL Open Font License 1.1), so
no installed font is needed. Use the [primary icon](brand/primary-icon.svg) for
the whole fruit without lettering or the [stacked lockup](brand/stacked.svg)
when horizontal space is limited.

For package READMEs shown on npm, use the [wordmark banner](brand/wordmark-banner.svg)
as the `<img>` fallback and the dark wordmark as the `<source>`. The banner's
cream plate keeps the lettering readable when a renderer displays the fallback
on a dark background.

The [full-bleed square mark](brand/mark-square.svg) is the source for avatars
and app icons. Use the same opaque [1024 px PNG](brand/avatar-1024.png) for the
GitHub org avatar and iOS app icon. For npm/Gravatar and other social avatars,
choose the [512 px PNG](brand/avatar-512.png) or the 1024 px PNG. Use the
[180 px export](brand/apple-touch-icon.png) for Apple touch icons. The
[rounded mark](brand/mark-rounded.svg) supplies the site's SVG and ICO favicons;
the [circle](brand/mark-circle.svg) is an alternative for placements that need
transparent corners.

The site uses the [Open Graph card](brand/og-image.png) for link previews.
Upload the separate [GitHub social preview](brand/github-social-preview.png)
in the product repository's settings.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
