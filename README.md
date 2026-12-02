# Daegyu Lim — personal website

This is a Jekyll site deployed with GitHub Pages. Edit the source files below; Jekyll creates the published website from them.

## Repository map

| Location | Purpose |
| --- | --- |
| `_posts/papers/` | Publication metadata and individual paper pages |
| `_posts/projects/` | Project descriptions and video archives |
| `menu/` | Top-level pages such as News, Contact and Publications |
| `_data/` | Site settings and the press archive |
| `_layouts/`, `_includes/`, `_sass/` | Page templates, shared components and styles |
| `assets/img/publications/` | Optimized publication thumbnails |
| `assets/img/` | Original research images, project images and profile photo |
| `assets/papers/`, `assets/posters/` | Recently added paper and poster files |
| `assets/daegyulim_cv.pdf` | Downloadable CV |
| `_scripts/` | CV generation script and instructions |
| `_site/` | **Generated build output**, ignored by Git. Do not edit this folder. |

The `assets` directory at the root is the source; `_site/assets` is the copy generated for the website. The generated `_site` folder can be deleted and recreated by a build. Older paper PDFs and images remain at their original `assets/` paths so existing links continue to work.

Each paper's `thumbnail` field points to an image in `assets/img/`. Thumbnails use the paper's own figures, poster, video or existing research images. The disturbance-adapting walking paper uses a clearly labeled related-research image because a figure from that paper was unavailable. The collision-detection figure is from [coauthor Jiwon Park's publication page](https://ziwon-park.com/publication/2024_kros_robros/).

## Build locally

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open the local address printed by Jekyll. To update the CV after editing publication metadata, follow [_scripts/README.md](_scripts/README.md).
