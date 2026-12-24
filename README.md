# phantom-editor-site

The landing page for [Phantom Editor](https://github.com/hassanaziz0012/phantom-editor), live at [phantom.hassandev.me](https://phantom.hassandev.me).

Plain HTML, CSS and JavaScript, with no dependencies. The content (pipeline stages, command list, videos) lives in `build.mjs`, which writes `index.html`:

```bash
node build.mjs            # regenerate index.html after editing content
python3 -m http.server    # preview at http://localhost:8000
```

`index.html` is committed, so there's no build step on deploy. The site is a Cloudflare Worker with static assets; pushing doesn't deploy it:

```bash
npx wrangler deploy
```

The clips in `assets/broll/` were rendered with `phantom broll clip`, and the thumbnails in `assets/thumbs/` are from the videos the page links to.

## Author

Built by [Hassan Aziz](https://hassandev.me).
