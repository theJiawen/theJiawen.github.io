# laijiawen.com

Jiawen Lai's personal site, served by GitHub Pages at https://www.laijiawen.com.

- `index.html` is the whole site: one hand-written page, styles inline, no JavaScript and no build step.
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
