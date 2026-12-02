# Eric-YHS.github.io

[![CI](https://github.com/Eric-YHS/Eric-YHS.github.io/actions/workflows/ci.yml/badge.svg)](https://github.com/Eric-YHS/Eric-YHS.github.io/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Bilingual interactive personal portfolio & project directory for **Jiahai Huang (`Eric-YHS`)**, hosted on GitHub Pages at <https://eric-yhs.github.io>.

**中英双语个人作品集与项目导航站**，托管于 GitHub Pages（<https://eric-yhs.github.io>）。

## Features · 特性

- **Single-file, zero-dependency**: Inline CSS & vanilla JS, no external fonts/CDNs, fast loading everywhere.
- **Bilingual (`EN / 中文`)**: Instant language switching with `localStorage` persistence and browser-language auto-detection.
- **Track filtering & live search**: Filter 30+ open-source projects across AI4S, LLM & Agents, Full-Stack, Systems & ML, Competitions, and Study Notes.
- **Light & Dark theme**: Follows `prefers-color-scheme` with manual toggle support.

## Local Preview · 本地预览

```bash
python3 -m http.server 8000
# open http://127.0.0.1:8000
```

> Note: Previously served via custom domain `ericyhs.me`; `CNAME` was removed after domain expiration so <https://eric-yhs.github.io> serves directly over HTTPS. Re-add a `CNAME` file anytime if binding a new custom domain.
