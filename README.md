# Résumé

Edit `resume.tex` to update the résumé.

## Build the PDF with Docker

```sh
docker run --rm \
  -v "$PWD:/work" -w /work \
  texlive/texlive:latest \
  latexmk -pdf -interaction=nonstopmode -halt-on-error resume.tex
```

Docker downloads the TeX Live image on the first run. A successful build writes `resume.pdf` next to `resume.tex`. On macOS, open the PDF with `open resume.pdf`.

