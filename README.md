# TADMat 2027

Thinking, Acting, and Discovering
An Online Workshop on Generative and Embodied Intelligence for Materials
March 23, 2027

## Editing

Edit `docs/index.html` and `docs/style.css`. Keep original portraits in the ignored `preview/images/` folder. Export only approved 300 × 300 grayscale JPEGs without metadata to
`docs/images/` and use relative URLs so the site works under `/tad27/`.
The local `preview/` directory contains earlier designs and is ignored by Git.

## Preview

Open `docs/index.html` in a browser, or run the following from the repository root
and visit [the local site](http://127.0.0.1:8000/docs/).

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## GitHub Pages

Choose **GitHub Actions** as the source under
[Settings → Pages](https://github.com/tad-workshops/tad27/settings/pages).
The workflow in `.github/workflows/pages.yml` publishes only `docs/`.
Pushing changes to that directory or the workflow on `main` triggers deployment.
The workflow can also run manually on `main`.

Expected project URL: https://tad-workshops.github.io/tad27/
