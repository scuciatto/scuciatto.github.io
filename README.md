# scuciatto.github.io

Personal site of Felipe Scuciatto: about, personal projects, and blog.

It's a plain Jekyll site. GitHub Pages builds it on every push, so there's nothing to install to publish. There are no plugins, no JavaScript, and no web fonts, just one stylesheet with a light and a dark theme.

## What's where

| Path | What it is |
| --- | --- |
| `_config.yml` | Name, role, social links, and navigation |
| `index.html` | Home page |
| `about.md` | About page |
| `_data/experience.yml` | Roles listed on the About page |
| `projects.html`, `_projects/` | Personal Projects page, and one file per project |
| `blog.html`, `_posts/` | Blog archive, and one file per post |
| `_layouts/`, `_includes/` | Templates |
| `assets/css/style.css` | All styles, including dark mode |
| `assets/img/` | Avatar and project images |
| `feed.xml`, `sitemap.xml`, `robots.txt` | Filled in by Jekyll at build time |

## Write a post

Create `_posts/YYYY-MM-DD-your-title.md`:

```markdown
---
title: Your title
description: One or two sentences for search results and link previews.
---

Write the post in Markdown.
```

It's published at `/blog/your-title/` and added to the RSS feed. Jekyll skips posts dated in the future, so a future-dated post appears on the first build after its date.

To add an image, put it under `assets/img/` and use the figure include:

```liquid
{% include figure.html src="/assets/img/example.png" alt="What the image shows" caption="Optional caption" width=1200 height=800 %}
```

`width` and `height` are the largest size to show the image at, in CSS pixels, and they keep the page from jumping while it loads. For a Retina (2x) screenshot, use half its pixel size. Images link to the full-size file, so readers can zoom in on a phone.

## Add a project

Create `_projects/name.md`. It gets a page at `/projects/name/` and appears on the Personal Projects page, sorted by `order`:

```yaml
---
title: Project name
tagline: The line under the title
summary: One sentence for project lists.
year: 2026
status: In development        # optional
platform: macOS               # optional
stack: [Swift, SwiftUI]       # the first item shows in lists
links:                        # optional
  - label: Source on GitHub
    url: https://github.com/scuciatto/name
icon: /assets/img/projects/name/icon.png   # optional
order: 4
---
```

## Preview locally

You need Ruby 3 (on a Mac, `brew install ruby`). Then:

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000. The site rebuilds when you save a file, except for `_config.yml`, which needs a restart.

## Publish

GitHub Pages builds the `master` branch of `scuciatto/scuciatto.github.io` and serves it at https://scuciatto.github.io. Changes go live a minute or two after each push.

If you edit in a clone of the repo, commit and push as usual. To publish from a folder that isn't a clone, replace the repo's contents with the folder's:

```sh
git clone https://github.com/scuciatto/scuciatto.github.io.git
cd scuciatto.github.io
git rm -r -q .
cp -R /path/to/this/folder/. .
git add -A
git commit -m "Update the site"
git push
```

`.gitignore` keeps build output and local files like `.DS_Store` out of the commit.

To use a custom domain, add a `CNAME` file containing the domain, point its DNS at GitHub Pages, and change `url` in `_config.yml`.
