# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Page heading is now "tube-digest-spa" to match the repository name.
- GitHub Actions workflow updated to Node 24 action versions (`checkout@v7`, `configure-pages@v6`, `upload-pages-artifact@v5`, `deploy-pages@v5`).

## [1.0.0] - 2026-12-06

### Added
- Single-page app: paste a public YouTube link (watch, youtu.be, Shorts) or text and get a
  TL;DR, five key takeaways and a concept map from the Google Gemini API.
- Local URL validation (exact hosts, 11-character video ID) and text validation (200 to 30,000
  characters) with inline, accessible errors and a live character counter.
- Gemini settings: bring-your-own API key and a fixed model list, both stored in `localStorage`.
- Strict response validation: the model must return exactly `{title, tldr, takeaways[5], concepts}`
  or the result is rejected.
- Failure handling: 401/invalid key, 429/quota, 500/503, blocked response, network error,
  180 s timeout with elapsed-time status, and one retry for transient or invalid-JSON failures.
- Copy and Download as Markdown, with a sanitised filename.
- History of the last 10 real digests in `localStorage` (open, delete, clear all).
- Offline Demo mode with a clearly labelled sample that is never saved to history.
- Concept map prompt asks for 4 to 6 concepts with short noun-phrase names and 2 or 3 plain-language
  details, so the map is easy to scan; the Demo sample follows the same style.
- GitHub Pages deployment workflow and documentation in `docs/`.
- Code is split into `index.html`, `assets/styles.css` and `assets/app.js`, so the Content Security Policy
  does not need `'unsafe-inline'` for scripts or styles.

### Security
- CSP restricts network access to `generativelanguage.googleapis.com`; all model output is rendered
  with `textContent`; the API key is sent in a request header and never in a URL.
