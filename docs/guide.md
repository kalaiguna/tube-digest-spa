# tube-digest-spa — Guide

---

## 1. For users

### What is this?
A web page that summarises a public YouTube video, or any text you paste, into a TL;DR, five key takeaways and a concept map. Everything runs in your browser. You supply your own Google Gemini API key.

### What it is not
It is not a transcription service. The model is told to write an original synthesis and never to copy sentences verbatim. If you need a transcript, this is the wrong tool.

### First run
1. Click **Try demo** to see what a result looks like. No key or network needed.
2. Create a key in [Google AI Studio](https://aistudio.google.com/).
3. Open **Settings**, paste the key, choose a model.

### Make a digest
- **From a video:** stay on the *YouTube URL* tab, paste a public `watch`, `youtu.be` or Shorts link, press **Digest**.
- **From text:** switch to *Paste text*, paste 200 to 30,000 characters, press **Digest**.

Video digests can take a few minutes. If you see "private, too long or unsupported", switch to *Paste text* and paste the transcript instead.

### Use the result
- **Copy** or **Download .md** gives you the digest as Markdown.
- **History** keeps your last 10 digests in this browser. Open one, delete one, or clear all. Demo samples are never saved.

### Privacy
Your key is saved in this browser's `localStorage`, unencrypted. The link or text you submit is sent to Google's Gemini API. Clear the key field and your history on shared computers. See the [README](../README.md#privacy-and-security).

### Troubleshooting

| You see | Try |
|---|---|
| Authentication failed | Check the key, and that the Generative Language API is enabled for it |
| Rate limit or quota reached | Wait, or check your quota in Google AI Studio |
| Temporarily unavailable | Use **Retry once**, or pick the other model in Settings |
| Timed out after 180 seconds | Try a shorter video, or paste the transcript |
| Invalid JSON | Use **Retry once**; if it repeats, try another model or source |

---

## 2. For developers

### Run locally
No install is needed. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8080      # then open http://localhost:8080
```

### Code map (`assets/app.js`)

| Area | Functions |
|---|---|
| Setup | `models`, `sample`, storage keys |
| UI helpers | `element`, `textNode`, `clearErrors`, `restoreResult`, `setLoading`, `updateLoadingStatus` |
| Input | `selectTab`, `handleTabClick`, `handleTabKey`, `normalizeVideoUrl`, `validateInput`, `updateTextCount` |
| Gemini | `requestDigest`, `cancelRequest`, `apiFailure`, `offerRetry`, `retryDigest`, `pasteFallback` |
| Validation | `validDigest`, `nonEmpty` |
| Rendering | `renderDigest`, `showDemo` |
| Storage | `syncKey`, `syncModel`, `loadHistory`, `saveHistory`, `clearHistory`, `renderHistory`, `reopenHistory` |
| Export | `markdownText`, `resultMarkdown`, `copyResult`, `downloadResult` |

### Rules to keep
- Render model output only with `textContent` or DOM creation, never `innerHTML`.
- No inline `<script>`, `<style>`, `style=` or `on*=` attributes: the CSP forbids them.
- Any new network destination must be added to the CSP `connect-src` in `index.html`, deliberately.
- Keep storage access inside `try/catch`.
- Never hardcode a key.

### Changing the model list
Edit the `models` array at the top of `assets/app.js`. The first entry is the default. Stored values not in the list are ignored.

### Manual test checklist
- Empty URL and empty text show inline errors.
- `youtube.com.evil.com`, other schemes and bad IDs are rejected; `youtu.be` and `/shorts/` links are accepted.
- Text of 199, 200, 30,000 and 30,001 characters behaves at the boundaries.
- Wrong key, offline mode and a private video each show their message and the page recovers.
- Typing during a request does not cancel it; a failed request never leaves the Result area blank.
- Text containing `<script>` renders as plain text, in the page and in the exported Markdown.
- Reload keeps history; corrupted `tube-digest-history` shows an error and the page still loads.
- DevTools Network shows requests only to `generativelanguage.googleapis.com`.

---

## 3. Deployment

### GitHub Pages
1. Push to GitHub on `main`.
2. **Settings → Pages → Source: GitHub Actions**.
3. The workflow `.github/workflows/pages.yml` publishes `index.html` and `assets/` only.

### Other static hosts
Upload `index.html` and `assets/`. Use relative paths only; the app works from a sub-path.

### Hardening on your own domain
If your host can set headers, mirror the meta CSP as an HTTP header and add `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff` and a `Referrer-Policy`.
