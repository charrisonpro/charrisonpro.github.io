# Prodigal Proofs

Connor Harrison's research website: Markdown and LaTeX, built with [Hugo](https://gohugo.io/), served by GitHub Pages.

## Write a post

```sh
hugo new content posts/my-slug/index.md   # or notes/my-slug/index.md
hugo server -D                            # preview with drafts at localhost:1313
```

The folder name becomes the address, `/posts/<year>/my-slug/`; do not change it after publication. Keep figures in the same folder. To publish, set `draft: false` and push to `main`. A post dated in the future stays hidden until the first build after that date.

- **Math:** `$...$` inline, `$$...$$` displayed. Write a literal dollar sign as `\$`. Invalid LaTeX stops the build and names the line.
- **Topic:** exactly one, from the list in `content/topics/_index.md`. An unknown topic stops the build.
- **Series:** posts with the same `series` are ordered by `series_order`. Describe a series in `content/series/<name>/_index.md`.

## Standing pages

| Page | File | Optional |
| --- | --- | --- |
| Home introduction | `content/_index.md` | |
| Research | `content/research/index.md` | |
| CV | `content/cv/index.md` | a PDF in the same folder is linked at the top |
| About | `content/about/index.md` | `photo.jpg` in the same folder is shown |
| Personal paragraph | `content/personal/_index.md` | published only after `draft: false`; until then it shows in `hugo server` |

Social links are listed under `params.social` in `hugo.yaml`. The site shows no email address.

### Give Personal its own page

1. In `content/personal/_index.md`, delete the `build` block.
2. Add entries under `content/personal/`.
3. Add `{ name: Personal, pageRef: /personal, weight: 60 }` to the menu in `hugo.yaml`.
4. Remove the Personal block from `layouts/about/page.html`, or keep it as a summary.

## Deployment

`.github/workflows/site.yml` builds every pull request and deploys each push to `main`. It needs **Settings → Pages → Source** set to **GitHub Actions**. For a custom domain, set it on the same settings page; the workflow picks up the address.

KaTeX's stylesheet in `assets/css/katex.min.css` and its fonts must match the KaTeX version inside Hugo (0.18.4 in Hugo 0.173.2). Check it when raising `HUGO_VERSION`.

`docs/` holds the previous site. This build does not use it.
