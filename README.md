# lychee-tools.github.io

Source of the landing page at <https://lychee.tools> for the open-source project
[Lychee](https://github.com/lychee-tools): a toolkit for running LLM jobs and
conversations with persistent history and dependency-injected services.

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

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
