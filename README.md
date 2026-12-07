# URPN 201: The Evolving City

This is an independently maintained educational resource developed for
URPN 201: The Evolving City, an undergraduate urban planning course at
Texas A&M University taught by Dr. Nathanael Rosenheim. It is a public,
version-controlled archive of course design, instructional resources, and
materials developed for Canvas, intended to support reproducibility and reuse.

The book is a work in progress; its pages are placeholders, not current
course instructions. Canvas remains the official platform for student
submissions, grades, and announcements. Consult Canvas for current materials.

## Read and build the book

The published book is available at
<https://npr99.github.io/URPN201/> when GitHub Pages is enabled. Its Markdown
source is in [`docs/`](docs/), and its navigation is in
[`mkdocs.yml`](mkdocs.yml).

To preview locally, use Python 3 and run:

```sh
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Open the local address printed by MkDocs. To check the production build, run
`python -m mkdocs build --strict`.

The workflow in [`.github/workflows/pages.yml`](.github/workflows/pages.yml)
builds and publishes the book on pushes to the default branch. In repository
settings, configure Pages to use **GitHub Actions** as its source.

## Contributing and reuse

See [CONTRIBUTING.md](CONTRIBUTING.md) for editing guidance and
[CREDITS.md](CREDITS.md) for attribution. Original repository content is
available under [CC BY 4.0](LICENSE); third-party materials may have different
rights and are not automatically covered.
