# `docs` branch

Website for
[groundfish-singlevessel-routing](https://github.com/HI-IDN/groundfish-singlevessel-routing),
published at <https://hi-idn.github.io/groundfish-singlevessel-routing/>. The code lives on
[`main`](https://github.com/HI-IDN/groundfish-singlevessel-routing/tree/main).

| Path | Content |
|---|---|
| `index.qmd` | The paper as an HTML article |
| `slides.qmd` | The LION 20 presentation |
| `paper.pdf` | Camera-ready PDF |
| `paper/` | Camera-ready LaTeX sources (comments removed) |
| `figs/`, `slides-figs/` | Figures used by the article and the slides |
| `_extensions/`, `styles/`, `img/` | HÍ look, from [HI-IDN/quarto-hi](https://github.com/HI-IDN/quarto-hi) |

`index.qmd` was converted from `paper/` once; edit both if the text changes.

```bash
quarto preview
```

Pushing to `docs` renders and deploys the site (`.github/workflows/docs.yml`).
