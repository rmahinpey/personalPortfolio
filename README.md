# Ryan Mahinpey’s portfolio

This Jekyll portfolio uses the Minimal Mistakes remote theme and the existing
GitHub Pages base path, `/personalPortfolio`.

## Editing

- Project pages live in `_projects/`; keep filenames unchanged to preserve URLs.
- Copy `templates/project.md` for a new project. The `templates/` directory is
  excluded from builds.
- `_layouts/project.html` renders the opening summary. Place media beside the
  decision it illustrates with `_includes/project-media.html`.
- Homepage and `/projects/` both use `_layouts/project-index.html` and the
  shared `project-card.html` include. Set a unique numeric `order` and a short,
  complete `excerpt`; cards never truncate text.
- Experience entries share `_includes/experience-entry.html`. See
  `templates/experience.md` for the call format.
- Use Liquid `{% comment %}...{% endcomment %}` for drafting questions.
  These stay out of rendered pages but are still visible to anyone who can
  read the source repository.
- The legacy `index.html` and unused blog archives are excluded from builds.
- Add verified contact destinations to About and the author links when available.

## Local preview

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

Open <http://localhost:4000/personalPortfolio/>. Check the homepage,
Projects, Experience, About, and all ten project pages at desktop and mobile
widths. No deployment is part of the local preview.

On this WSL checkout, the installed dependency cache can also be used with:

```sh
BUNDLE_PATH=/home/ryanm/.cache/portfolio-gems /usr/bin/bundle3.2 _2.4.19_ exec jekyll serve --host 0.0.0.0 --port 4000
```
