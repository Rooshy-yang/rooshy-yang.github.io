# Personal Homepage

This directory contains an English-first academic homepage inspired by a clean
Jekyll / GitHub Pages research-site style.

## Structure

- `_config.yml`: site metadata and profile fields
- `index.md`: landing page
- `_pages/`: additional pages such as publications, news, service, and CV
- `_data/`: structured content for navigation, publications, and news
- `assets/css/style.css`: custom site styling

## Update First

Before deployment, replace these placeholders:

- change `url` and `repository` in `_config.yml` only if you do not plan to use the default GitHub user-site setup
- add a real CV PDF if needed

## Local Preview

If you have a modern Ruby environment and Bundler installed:

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000`.

Note:

- this project is Jekyll-compatible and GitHub Pages-friendly
- the current machine used during setup only had system Ruby `2.6`, which was
  too old for the dependency chain resolved by Bundler
- if you hit the same issue locally, use a newer Ruby version or deploy through
  GitHub Pages directly

## Build Static Site

```bash
bundle exec jekyll build
```

The generated site will appear in `_site/`.

## GitHub Pages Deployment

This project is now preconfigured for the GitHub user-site pattern:

- `url: https://rooshy-yang.github.io`
- `baseurl: ""`
- `repository: Rooshy-yang/rooshy-yang.github.io`

Recommended steps:

1. Put the contents of this `homepage` directory at the root of the repository `rooshy-yang.github.io`.
2. Commit the Jekyll source files, including `.github/workflows/pages.yml`.
3. Push to the `main` branch.
4. In GitHub repository settings, ensure Pages is enabled for GitHub Actions.
5. Let the workflow build and deploy the site automatically.

If you instead publish this site from a project repository, update:

- `url` to `https://rooshy-yang.github.io`
- `baseurl` to `/<repo-name>`
- `repository` to `Rooshy-yang/<repo-name>`

## Portrait Setup

To display a real portrait on the homepage:

1. Place your image in `assets/images/`, for example `assets/images/profile.jpg`
2. Update `profile_image` in `_config.yml` to match that path if needed:

```yml
profile_image: /assets/images/profile.jpg
```

The current CSS displays the portrait as a centered circular image at roughly
`132x132`, which works well for the sidebar card on desktop and mobile.

## Content Notes

The current version is personalized around:

- reinforcement learning
- embodied AI
- vision-language-action models
- scalable training and evaluation for real-world robotic systems

You can continue editing `_data/publications.yml` and `_data/news.yml` as your
latest papers and milestones arrive.

### Publication media previews

Representative publication cards can show an optional image or video on the
left, with the existing title, authors, venue, and links on the right. Add a
`media` block to an entry in `_data/publications.yml`:

```yml
- title: "Example Paper Title"
  authors: "A. Author, B. Author"
  venue: "Conference"
  year: 2026
  selected: true
  media:
    type: image
    src: /assets/images/publications/example.jpg
    alt: "Example paper preview"
```

For videos, use `type: video` and point `src` to an MP4/WebM file, for example
`/assets/videos/publications/example.mp4`. You can also add a `poster` image
that appears before the video is played. Videos autoplay muted and loop by
default for compact paper-preview cards; add `controls: true` if playback
controls are needed.

```yml
  media:
    type: video
    src: /assets/videos/publications/example.mp4
    poster: /assets/images/publications/example.jpg
    alt: "Example paper video preview"
    controls: true
```
