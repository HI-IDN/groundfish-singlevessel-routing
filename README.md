# `docs` branch

Documentation site for
[groundfish-singlevessel-routing](https://github.com/HI-IDN/groundfish-singlevessel-routing),
published at <https://hi-idn.github.io/groundfish-singlevessel-routing/>.

The code lives on [`main`](https://github.com/HI-IDN/groundfish-singlevessel-routing/tree/main).
This branch holds only the web version of the paper (`docs/`, built with Zensical via
`zensical.toml`) and pins the LaTeX source of the paper as the `paper/` submodule
([gsp-survey-lion20](https://github.com/HI-IDN/gsp-survey-lion20)).

```bash
git clone --branch docs --recurse-submodules https://github.com/HI-IDN/groundfish-singlevessel-routing.git
pip install zensical==0.0.37
zensical serve
```

Pushing to `docs` rebuilds and deploys the site (`.github/workflows/docs.yml`). The workflow does
not fetch the `paper/` submodule, so it works even while that repository is private.
