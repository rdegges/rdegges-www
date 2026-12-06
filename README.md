# rdegges-www

My personal website: https://rdegges.com


## Development

This site is built using [Hugo](https://gohugo.io/), a fast static site generator.
The development environment is fully containerized — just have Docker installed.

```bash
# Start development server with live reload (http://localhost:1313)
make dev

# Build the site for production
make build

# Clean build artifacts
make clean
```

### Without Docker

If you prefer running Hugo directly:

```bash
brew install hugo
hugo server
```

The pinned Hugo is v0.170.1 (see "Hugo version" below). There is only one Hugo
binary now: v0.170.0 removed the separate *extended* edition along with
LibSass, its only reason to exist.
This site has no Sass or SCSS (its CSS is plain `.css` in `assets/css/`, joined
with `resources.Concat`), so nothing else needs installing. Dart Sass is not
needed and is not installed. If Sass is ever added, use `css.Sass` with
Dart Sass, and install Dart Sass in `scripts/render-build.sh` the same way Hugo
is: pinned and checked against the published SHA-256.


## Images

Put the full-resolution JPEG or PNG in the post's folder, next to `index.md`.
Do not export a 500px copy by hand. A file that was already saved at 500px
stays 500px: resizing cannot put back detail the file never had.

Reference it with ordinary Markdown and write the alt text:

```markdown
![The workbench in the shop](workbench.jpg)
```

The build makes the sizes the page shows. The candidates are 480, 750, and
1125 pixels wide, plus the image's own width capped at 1500. Nothing is
scaled up, nothing is cropped, and a candidate almost as wide as the cap is
skipped. Resizing uses Lanczos. JPEGs are quality 85.

Say what the image is when the default would be wrong. In the post's front
matter:

```yaml
resources:
  - src: workbench.png
    params:
      kind: photo
```

`kind` is `photo`, `screenshot`, or `illustration`. A JPEG is a photo unless
you mark it: the page offers a lossy WebP at quality 85 and a JPEG of the
same widths. A PNG is a screenshot unless you mark it `photo`: a lossless
WebP is offered only when it is smaller than the PNG, and the PNG stays as
the fallback. An illustration takes that same lossless path. Use `photo` for
a PNG photograph, and `screenshot` for a JPEG that is mostly UI or text.

The `<img>` itself is always a JPEG or PNG, so a feed or mail client that
ignores `<picture>` still gets a real image, sized for the page rather than
the multi-megabyte original. The image links to the committed original when
the master is wider than the content column (about 750px), when the page
sets `linkOriginals` (the About photos do, because the squares are a CSS
crop), or when a heavy master was re-encoded for display. A file the column
already shows at full size is not a link. A GIF is left as it is.


## Testing

```bash
make test
```

The tests in `tests/` check the *built* site in `./public` rather than the
templates: every internal link and image resolves, every page has a title,
description and language, every sitemap URL exists, and the feed is valid
Atom. They use only Python's standard library, so there's nothing to install.
`tests/test_render_build.py` is the exception to "built site": it exercises
`scripts/render-build.sh` against a stubbed download and needs no build.

A change that affects how a page looks has to be checked at three widths
before it merges: a phone (about 390px), a tablet (about 768px), and a
desktop (about 1280px). The stylesheet follows Bootstrap's breakpoints, and
a media query sees the viewport *including* the scrollbar, about 15px wider
than the page in a screenshot. The About photos are the case this caught.
They float beside the text from Bootstrap's `md` breakpoint (992px) up, and
below that they stack and center. `tests/test_about.py` checks that the
stacking rule covers a tablet width. The test does not replace looking at
the three widths.

CI runs the same build with `--panicOnWarning`, so a Hugo deprecation fails
the build the day it appears, then runs these tests and
[zizmor](https://docs.zizmor.sh) over the workflows.


## Deployment

[Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/)
serves production. After the tests pass, every push to `main` deploys to the
Worker `rdegges-www`, which serves https://rdegges.com. The configuration is in
`cloudflare.config.ts` and `wrangler.config.ts`. The workers.dev URL and the
per-version preview URLs are off (`workersDev: false`, `previewUrls: false`).
Until Render is removed, https://rdegges-www.onrender.com also serves a copy
of the site.

**Monthly deploy:** On the 1st of each month, a scheduled run rebuilds and
deploys `main`. Each build sets the Expires date in `security.txt` to 180 days
out, so this run keeps the file valid when nothing else is merged. After every
deploy, the `deploy` job checks that the live `security.txt` has the same
Expires date as the package it uploaded. If the check fails on a scheduled run,
GitHub emails the failure to the person who last changed the cron line; on a
push or manual run, it emails the person who started the run.

GitHub turns off a public repository's schedule after 60 days with no
repository activity. So with no merges at all, the file stays valid for about
7 months. Any merge to `main` restarts both clocks. A scheduled rebuild also
publishes any post whose future publish date has passed.

The custom domain `rdegges.com` was attached to the Worker by hand.
`cloudflare.config.ts` does not list it, so a deploy leaves it in place. A
Cloudflare redirect rule sends `www.rdegges.com` to `rdegges.com`.

[Render](https://render.com) also deploys every push to `main`, from
`render.yaml`. It is kept only as the rollback host until it is removed.

On every run, CI packages the tested `public/` with `npx cf build`, then runs
`npx cf deploy --prebuilt --dry-run`. On `main`, the `deploy` job then uploads
that same package with `npx cf deploy --prebuilt`. It does not rebuild. You can
also start a deploy of `main` from the Actions tab (Build, then Run workflow).

**Cloudflare deploy token:** The `deploy` job gets `CLOUDFLARE_API_TOKEN` from
the `cloudflare` GitHub environment. Only `main` can use that environment. The
account ID is the environment variable `CLOUDFLARE_ACCOUNT_ID`, not a secret.

The token has one permission: Individual Workers Editor, on the `rdegges-www`
Worker only. It can deploy new versions of that Worker. It cannot change other
Workers. It also cannot create Workers or change routes or custom domains.
The `rdegges-www` Worker existed before this repo used it, and the deploy
reuses it.

The token has no expiry date. The owner chose this. To rotate the token:

1. In the Cloudflare dashboard, create a new account API token. Give it
   Individual Workers Editor on Specified Workers, then `rdegges-www`.
2. Copy the new token, then run:
   `pbpaste | gh secret set CLOUDFLARE_API_TOKEN --env cloudflare --repo rdegges/rdegges-www`
3. Run the Build workflow on `main` and make sure that the `deploy` job passes.
4. Delete the old token in the dashboard.

Response headers live in two files: `render.yaml` for Render and
`static/_headers` for Cloudflare. `tests/test_headers.py` fails when the two
files differ. The exceptions are Content-Type and Link, which only Cloudflare
sets. Link names the HTML post as the canonical URL of its Markdown copy.

`/static/*` is cached for a year because those filenames are fingerprinted.
`/img/*` is the same rule for image derivatives: every file there has Hugo's
`_hu_` processing hash in its name. The original image next to a post is not
covered by either rule, so replacing that file does not leave a year-old
copy in the browser.

`package.json` exists only for this Cloudflare tooling. It pins `cf` and
`wrangler` to exact versions. `cf` hands static-asset packaging to the
`wrangler` package, and only `wrangler.config.ts` can set the assets
directory. Nobody runs the `wrangler` CLI directly.

`package.json` also has an `overrides` entry that pins `ws` to 8.23.1. The
`miniflare` releases that `cf` and `wrangler` pull in pin `ws` 8.21.0 exactly,
which has a high-severity advisory,
[GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)
(memory exhaustion from pong replies). The fix is a patch release within the
same major, so the override keeps `npm audit` clean without waiting for new
`cf` and `wrangler` releases. Remove it once the `miniflare` versions they pull
in depend on `ws` 8.23.0 or later (miniflare 5.20261201.0-beta is the first).

**Hugo version:** It lives in exactly one place — the image tag in
`docker-compose.yml`:

```yaml
image: ghcr.io/gohugoio/hugo:v0.170.1
```

Local dev (`make dev`, `make build`) uses that image directly. CI and
production both run `scripts/render-build.sh`, which parses the same tag out of
`docker-compose.yml`, downloads that Hugo (verifying its checksum) and builds
with it. `tests/test_render_build.py` covers the script's download, checksum and
cleanup behaviour, including that a changed tag changes the version it
downloads. So upgrading
Hugo means editing one line, and Dependabot's weekly Docker PR does it for you —
merge it and local dev, CI and production all move together.

The build script exists because Render's static-site image ships its own pinned
Hugo (0.124.x) and ignores `HUGO_VERSION`; setting that variable has no effect
on which binary `hugo` resolves to. The script downloads the plain `hugo_*`
archive, not `hugo_extended_*` (which v0.170.0 keeps only as an alias), and
checks it against the SHA-256 in Hugo's published checksums file before
running it. The site has never needed the extended edition: v0.169.0 and
v0.170.0 build it to identical output, apart from the Hugo version in the
`generator` tag and feed.

`hugo.toml` also sets `[module.hugoVersion] min`, but that's the *oldest* Hugo
the layouts support rather than the version we pin — it stays put when you
upgrade, and only moves if the templates start relying on a newer feature.


## Theme

I've built my own custom theme here for my personal usage — feel free to take
from it what you want. I release it into the public domain.
