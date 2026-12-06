# tube-digest-spa

> **Too busy to watch? Paste the link.**

YouTube has some of the best educational content in the world, but most videos run 30, 60, even 90 minutes.

**tube-digest-spa** is a small, static web app that turns a public YouTube link, or any text you paste, into a short, structured digest. There is no server, no account and no build step: it runs entirely in your browser and talks directly to the Google Gemini API using **your own API key**.

Each digest contains:

- **TL;DR** — the core idea in one paragraph
- **5 key takeaways** — the points worth remembering
- **Concept map** — a tree showing how the ideas connect

> **This is not a transcription service.**
> Gemini is instructed to write a fresh synthesis in its own words and never to copy sentences verbatim.

**Live app:** https://kalaiguna.github.io/tube-digest-spa/ *(available once GitHub Pages is enabled, see [Hosting](#hosting-on-github-pages))*

This is the browser-only sibling of [tube-digest](https://github.com/kalaiguna/tube-digest), the Telegram-and-email pipeline.

---

## How it works

```
Paste a YouTube link  ─┐
                       ├─►  validate locally  ─►  Gemini API (your key)  ─►  strict JSON
Paste text instead   ──┘                                                        │
                                                                                ▼
                                          validate shape  ─►  render as plain text  ─►  Copy / Download .md / History
```

1. **Input** — a YouTube URL (watch, `youtu.be` or Shorts) or 200 to 30,000 characters of text.
2. **Request** — for a link, the video URL is sent to Gemini, which reads the video itself; for text, the text is sent. Your browser never downloads anything from YouTube.
3. **Validation** — the response must be JSON with exactly `title`, `tldr`, `takeaways` (5 items) and `concepts`. Anything else is rejected and you can retry once.
4. **Output** — rendered with `textContent` only, so model output can never inject HTML.

Try **Try demo** first: it needs no key and makes no network request.

---

## Quick start

1. Open the live app, or open `index.html` from a clone by double-clicking it.
2. Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/).
3. Open **Settings**, paste the key and pick a model.
4. Paste a public YouTube link, or switch to **Paste text**, and press **Digest**.

Long videos can take a few minutes (the request times out after 180 seconds). If a video is private, too long or unsupported, switch to **Paste text** and paste its transcript.

---

## Privacy and security

- **Your key stays in your browser.** It is stored in `localStorage` (unencrypted) and sent only to `generativelanguage.googleapis.com`, in a request header, never in a URL.
- **Your content goes to Google.** The video link or text you submit is sent to the Gemini API under your key and Google's terms.
- **No analytics, no backend, no third-party scripts.** A Content Security Policy limits network access to the Gemini endpoint and blocks inline scripts and styles.
- **`localStorage` is shared per origin.** On `github.io`, every project under the same account shares one origin, so another page you host there could read a stored key. Use a restricted key (see below), clear it when you are done, or serve this app from its own domain.
- **Restrict your key.** In Google AI Studio or Google Cloud, limit the key to the Generative Language API, set quotas, and never reuse a billing-enabled key from another project.

See [docs/spec.md](docs/spec.md) for the full threat notes.

---

## Hosting on GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes only `index.html` and `assets/`.

1. Push this repository to GitHub (default branch `main`).
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. Push to `main` (or run the workflow manually). The app is served at `https://<user>.github.io/tube-digest-spa/`.

Any static host works too: the app has no build step and uses only relative paths.

---

## Project layout

```
tube-digest-spa/
├── index.html              # markup (one page: Input, Result, History)
├── assets/
│   ├── styles.css          # all styling
│   ├── app.js              # validation, Gemini call, rendering, storage, export
│   └── favicon.svg
├── docs/
│   ├── spec.md             # behaviour, data contract, failure handling, security
│   ├── guide.md            # user guide, developer guide, deployment
│   └── backlog.md          # roadmap and known limitations
├── .github/workflows/pages.yml
├── CHANGELOG.md
├── LICENSE
└── README.md
```

---

## Cost

The app is free; Gemini usage is billed to **your** key under Google's current pricing and free-tier limits. Video input uses far more tokens than text, which is why requests use low media resolution for videos. Pasting a transcript is the cheapest path. Check Google's pricing page for current numbers.

---

## Known limitations

- Only **public** videos work with the link option, and very long videos may time out or be refused.
- Model names are a fixed list in `assets/app.js` (`models`) and may change as Google updates its API.
- There is no automated test suite yet; see the [backlog](docs/backlog.md).

---

## Documentation

| Document | Contents |
|---|---|
| [docs/spec.md](docs/spec.md) | Behaviour, data contract, failure handling, security model |
| [docs/guide.md](docs/guide.md) | User guide, developer guide, deployment |
| [docs/backlog.md](docs/backlog.md) | Roadmap, known limitations, ideas |

---

## About this repository

**Description:** Paste a YouTube link or any text and get a TL;DR, 5 key takeaways and a concept map. A static, no-backend SPA that runs in your browser using your own Google Gemini API key.

**Topics:** `youtube` `summarizer` `gemini` `google-gemini` `ai` `llm` `spa` `vanilla-js` `github-pages` `static-site` `concept-map` `byok` `no-backend` `privacy-first`

---

## Contributing

Issues and pull requests are welcome. Keep the app dependency-free (vanilla JavaScript, no build step), render model output only through `textContent`, and update `CHANGELOG.md` for user-visible changes.

## License

MIT — see [LICENSE](LICENSE).
