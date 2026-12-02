# Eric-YHS.github.io

[![CI](https://github.com/Eric-YHS/Eric-YHS.github.io/actions/workflows/ci.yml/badge.svg)](https://github.com/Eric-YHS/Eric-YHS.github.io/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Source of the project index hosted on GitHub Pages at <https://eric-yhs.github.io>.

个人项目索引页源码，托管在 GitHub Pages（<https://eric-yhs.github.io>）。

## Contents

- `index.html` holds the full page (inline CSS and JS, bilingual EN/中文 toggle, category filter, light and dark themes).
- `_config.yml` keeps the legacy GitHub Pages setup.
- `.github/workflows/ci.yml` checks HTML dependencies, repository links, and accidental credentials.

## Local preview

```bash
python3 -m http.server 8000
# open http://127.0.0.1:8000
```
