# skt329.github.io

The personal portfolio of Saurabh Tiwari, a Forward Deployed Engineer who builds AI agents, RAG pipelines and voice agents.

Live at [skt329.github.io](https://skt329.github.io).

## What's in it

The site is one page written in plain HTML, CSS and JavaScript, with no framework and no build step.

- `index.html` holds the whole page: styles, icons, content and scripts.
- `assets/` holds the photo, the site icons and the image that link previews show.
- `404.html` is the page GitHub Pages shows for an unknown address.
- `site.webmanifest`, `robots.txt` and `sitemap.xml` help browsers and search engines.

Most content lives in small arrays near the end of `index.html`: `projects`, `minor`, `kit`, `certs` and `scenes`. To add a project or a certification, add an entry there.

## Run it locally

Any static file server works. For example:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Every push to `main` runs `.github/workflows/deploy.yml`. It copies the public files to the `gh-pages` branch, and GitHub Pages serves them.
