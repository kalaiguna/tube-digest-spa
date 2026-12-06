# tube-digest-spa — Specification

---

## 1. Purpose

A static, dependency-free single-page app that turns a public YouTube link or pasted text into a structured digest (TL;DR, five takeaways, concept map) using the Google Gemini API directly from the browser, with a user-supplied API key.

Non-goals: downloading transcripts, transcribing audio, private videos, accounts, a backend, email or chat delivery (see the sibling [tube-digest](https://github.com/kalaiguna/tube-digest) pipeline for those).

---

## 2. System overview

```mermaid
flowchart TD
    U([User]) --> IN[Input: YouTube URL or pasted text]
    IN --> V{Validate locally}
    V -->|invalid| ERR[Inline error]
    V -->|valid| REQ[POST generateContent<br/>x-goog-api-key header]
    REQ --> G[(Gemini API)]
    G --> P[Parse + validate JSON shape]
    P -->|invalid| RT[Retry once]
    P -->|valid| R[Render with textContent]
    R --> H[(localStorage history)]
    R --> X[Copy / Download .md]
    U --> D[Try demo: offline sample]
    D --> R
```

---

## 3. Components

| File | Responsibility |
|---|---|
| `index.html` | One page with three areas: Input (tabs + Settings), Result, History |
| `assets/styles.css` | Layout, focus styles, concept tree, responsive rules |
| `assets/app.js` | URL/text validation, Gemini request, response validation, rendering, history, export |
| `assets/favicon.svg` | Icon (kept as a file so the CSP can stay `img-src 'self'`) |

---

## 4. Behaviour

### Input
- **YouTube URL tab:** accepts `youtube.com/watch?v=`, `m.youtube.com`, `youtu.be/` and `/shorts/` links with an 11-character ID over `http` or `https`. Credentials, ports, lookalike hosts and extra `v` parameters are rejected. Valid links are normalised to `https://www.youtube.com/watch?v=<id>`.
- **Paste text tab:** 200 to 30,000 characters after trimming, with a live counter (announced to screen readers only after typing pauses).
- Errors appear next to the field with `aria-invalid`; there are no `alert()` dialogs.

### Request
- `POST https://generativelanguage.googleapis.com/v1beta/models/<model>:generateContent`
- Headers: `Content-Type: application/json`, `x-goog-api-key: <key>`. `credentials: "omit"`, `redirect: "error"`.
- For a link: a `file_data` part with the normalised URL and `mediaResolution: MEDIA_RESOLUTION_LOW`. For text: a `text` part.
- `responseMimeType: application/json` plus a system instruction that restricts the model to the provided source, treats source text as data, forbids verbatim copying and fixes the output shape.
- 180 s deadline with an elapsed-seconds status. Only a new submit, a tab switch or the deadline cancels a request; typing, opening Settings or using history does not.

### Data contract

```json
{
  "title": "string",
  "tldr": "string (one paragraph)",
  "takeaways": ["exactly 5 non-empty strings"],
  "concepts": [{ "name": "string", "details": ["one or more strings"] }]
}
```

Any extra or missing key, wrong count or empty string fails validation and the result is never rendered.

The prompt (not the validator) shapes the concept map so it stays easy to scan: 4 to 6 concepts, names of 2 to 5 words, and 2 or 3 plain-language details of about 6 to 14 words each. Length is deliberately not enforced in code, so a slightly long fragment never causes a rejected result or a retry.

### Failure handling

| Condition | Message / action |
|---|---|
| No key | Inline error; Settings opens |
| 401 or invalid key | Authentication failed |
| 429 or quota | Rate limit / quota reached |
| 500, 503 | Temporarily unavailable; one retry offered |
| 400 on a link (not a key error) | Video may be private, too long or unsupported; switch to Paste text |
| Blocked response | Could not produce a digest; try another source |
| Invalid JSON or shape | One retry, then a clear message |
| Network error | Network failure message |
| Timeout | Timed out after 180 seconds |

A failed or cancelled request restores the previous result, or the empty state. The Result area is never left blank.

### Persistence
- **History:** the last 10 *real* digests in `localStorage` (`tube-digest-history`). Demo samples and source inputs are never stored. Stored data is re-validated on load; corrupted data produces a message and is not rendered.
- **Settings:** `tube-digest-gemini-key` and `tube-digest-model`.
- All storage access is wrapped in `try/catch`; the page works with storage blocked.

### Export
One Markdown representation is used for Copy and Download. Markdown syntax is escaped where it changes meaning; filenames are slugged to `tube-digest-<slug>.md`.

---

## 5. Security model

| Concern | Control |
|---|---|
| HTML injection from model output | Everything is rendered with `textContent` / DOM creation; no `innerHTML` |
| Script injection | CSP `script-src 'self'` and `style-src 'self'`; no inline script, style or handlers |
| Data exfiltration | CSP `connect-src` allows only `generativelanguage.googleapis.com`; `default-src 'none'` |
| Key leakage via URL, referrer or logs | Key sent only in a header; `Referrer-Policy: no-referrer` via meta; key is never logged |
| Prompt injection from the source | System instruction treats source text as data; output must pass strict shape validation |
| Shared origin on `github.io` | **Residual risk:** `localStorage` is shared across all pages on the same origin. Documented in the README; mitigation is a restricted key or a dedicated domain |

Limits of the meta CSP: GitHub Pages cannot set HTTP headers, so directives that only work as headers (such as `frame-ancestors`) are not available.

---

## 6. Constraints

- Vanilla JavaScript, no build step, no external scripts, fonts or CDNs.
- Must work when `index.html` is opened from disk and when served from a sub-path (all asset paths are relative).
- Accessibility: labelled controls, keyboard-operable tabs (arrow, Home, End), visible focus, polite status announcements, 44 px minimum targets.
