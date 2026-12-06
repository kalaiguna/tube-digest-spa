# tube-digest-spa — Backlog & Roadmap

---

## Milestone map

| Version | Theme | Status |
|---|---|---|
| v1.0.0 | Public SPA: URL or text to digest, history, export, Pages deploy | ✅ Done |
| v1.1.0 | Safer key handling — "Remember key" checkbox, off by default; session-only otherwise | Candidate |
| v1.2.0 | Automated tests — Playwright smoke suite covering the manual checklist | Candidate |
| v1.3.0 | Code structure — split `app.js` into small modules (validation, gemini, storage, export) | Candidate |
| v1.4.0 | Model list — fetch available models from the API instead of a hard-coded list | Candidate |
| v1.5.0 | Detail level — optional "Detailed" mode that adds a Deep dive section | Candidate |
| v2.0.0 | Language and length options — output language, short or long digest | Future |
| v2.1.0 | Import/export history as a file | Future |
| v2.2.0 | Installable PWA with offline demo | Future |

---

## Known limitations

- Only public videos work with the link option; Gemini decides what it can fetch.
- The browser cannot read video duration, so there is no pre-send warning for very long videos; the 180 s timeout and a clear error are used instead.
- Video requests send a `file_data` part with `mime_type: "video/mp4"` for YouTube URLs. This worked in testing (December 2026); re-check it against the current Gemini API documentation if video requests start failing.
- `localStorage` is shared per origin; on `github.io` this includes other pages under the same account (see README).
- Model names change over time; the list is a constant in `assets/app.js`.
- There is no automated test suite yet.

---

## Candidate details

### v1.1.0 — Safer key handling
Store the key in `sessionStorage` by default and offer "Remember on this device" to opt in to `localStorage`. Add a **Clear key** button. Update the privacy text accordingly.

### v1.2.0 — Automated tests
Playwright against a local static server. Mock `fetch` for Gemini responses and cover: URL and text boundaries, each failure message, retry-once, in-flight request not cancelled by typing, Result area never blank, history corruption, Markdown escaping, and CSP violations (fail on any console CSP error).

### v1.3.0 — Modules
Classic scripts do not allow `import` from `file://`, so either keep a single file or introduce a tiny build step. Decide before splitting; the no-build-step property is a feature.

### v1.5.0 — Detail level (Quick / Detailed)
A Settings option, default **Quick** (today's TL;DR, 5 takeaways, concept map). **Detailed** adds an optional **Deep dive**: a few short paragraphs covering the main arguments, evidence and caveats, as in the Telegram [tube-digest](https://github.com/kalaiguna/tube-digest) pipeline.

Design notes:
- Keep it optional, not always-on: it adds tokens and latency, and video requests are already slow.
- Add `deepDive` as an *optional* field. `validDigest()` currently requires the exact keys `title, tldr, takeaways, concepts`, so the validator must accept both shapes, or digests already saved in history would be rejected as invalid after the upgrade.
- Update the system instruction (only ask for the field in Detailed mode), the Markdown export, the Demo sample, `docs/spec.md` and the CHANGELOG.
- Do not add a separate "Summary" section: it would duplicate the TL;DR and takeaways.

---

## Related

- [tube-digest](https://github.com/kalaiguna/tube-digest) — the Telegram and email pipeline version.
