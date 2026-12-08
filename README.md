
This is the Readme file for my own static site.

Use Jekyll to generate the most recent version.

`bundle exec jekyll serve`

English is the default language. To publish a Spanish post, add a dated Markdown file
in `_posts/` with `lang: es` and a `permalink` under `/es/articulos/`. To pair it with
an English translation, give both posts the same `translation_key`.

Spanish pages live under `es/`. The navigation and other shared labels are in
`_data/locales.yml`.

