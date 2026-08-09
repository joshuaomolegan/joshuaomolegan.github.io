# joshuaomolegan.github.io

My personal website, built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template (a fork of [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/)).

## Structure

- `_pages/about.md` — home page
- `_pages/experience.md` — work experience
- `_pages/projects.md` — research/personal projects
- `_pages/cv.md` — CV, with a downloadable PDF at `files/cv.pdf`
- `_pages/contact.md` — contact links
- `_config.yml` — site settings (title, author bio, social links)
- `_data/navigation.yml` — top navigation menu

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Deploying

Push to a repo named `<your-github-username>.github.io` and enable GitHub Pages (Settings → Pages → Source: `main` branch). GitHub Pages builds Jekyll sites automatically — no CI config needed.
