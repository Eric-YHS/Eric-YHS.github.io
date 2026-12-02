# Eric-YHS.github.io

[English](README.md) · **中文**

[![CI](https://github.com/Eric-YHS/Eric-YHS.github.io/actions/workflows/ci.yml/badge.svg)](https://github.com/Eric-YHS/Eric-YHS.github.io/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

个人项目索引页源码，托管在 GitHub Pages（<https://eric-yhs.github.io>）。

## 目录内容

- `index.html`：单文件页面，内联 CSS/JS，带中英文切换、分类筛选和浅色/深色主题。
- `_config.yml`：GitHub Pages 基础配置。
- `.github/workflows/ci.yml`：自动校验页面无外部依赖、仓库链接可达性与密钥泄露。

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://127.0.0.1:8000
```
