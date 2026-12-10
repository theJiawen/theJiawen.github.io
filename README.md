# laijiawen.com

Jiawen Lai's personal site, served by GitHub Pages at https://www.laijiawen.com.

- `index.html` is the whole site: one hand-written page, styles and script inline, no build step. The portrait at the
  top is `face.json`: 4,200 points (x, y, brightness) sampled from his photo, drawn on a canvas that scatters from the
  pointer. Only the points ship, never the photo. `/writing/` lists the 2018 posts; `/about/` redirects home.
- `robots.txt`, `sitemap.xml`, `favicon.svg` and `404.html` go with it.
- Everything else (`posts/`, `archives/`, `about/`, `tags/`, `categories/`, `projects/`, `atom.xml` and the theme's
  assets) is the 2018 blog as Hexo built it in 2020, kept as it was so the old post addresses still work. Its source
  is on the `hexo` branch.

## Preview

```sh
python3 -m http.server 8791
```

Then open http://localhost:8791.

## Publish

GitHub Pages serves the `master` branch. Publishing is merging this branch into `master` and pushing it.
