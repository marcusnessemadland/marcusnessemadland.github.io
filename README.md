# Marcus Nesse Madland

A small, text-first personal site built with Hugo.

## Run locally

Hugo is pinned in `.tools/hugo/hugo.exe` for this repository. From PowerShell, run:

```powershell
& .\.tools\hugo\hugo.exe server
```

Then open the local address Hugo prints.

## Add a blog post

Create a Markdown file in `content/blog/` with front matter like this:

```markdown
---
title: 'A New Post'
date: 2026-12-01
draft: false
description: 'A short description for feeds and metadata.'
---

Write the post here.
```

Posts appear on the Blog page in reverse chronological order. `content/blog/first-post.md` is intentionally placeholder content and can be deleted or replaced.

## Images and GIFs

Put images, GIFs, or other media in `static/images/`, then reference them from Markdown with a path such as `/images/example.gif`. The stylesheet keeps media responsive and supports standard Markdown images and HTML `<figure>` elements with captions.

## Build and publish

Build the static site into `public/` with:

```powershell
& .\.tools\hugo\hugo.exe --minify
```

The repository is configured for `https://marcusnessemadland.github.io/`. The included GitHub Actions workflow builds and deploys the site to GitHub Pages whenever `main` is updated.

