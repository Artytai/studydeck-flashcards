# Technical notes

## Architecture

StudyDeck is a single-page web app with HTML, CSS, and JavaScript in one file. `index.html` and `studydeck_auto_generate.html` are identical standalone entry points. There is no build pipeline, service worker, server, authentication, cloud database, or paid AI API.

Core functionality includes class/deck navigation and rename/delete, card editing, starred filters, reverse/shuffle review, scored practice tests, due scheduling, text/image import, browser storage, and JSON backup/restore. The single generator preserves source definitions and paginates draft review.

## Persistence

The app stores a versioned top-level state object containing `classes[]`, each with `decks[]`, each with `cards[]`. Cards have an ID, front, back, optional image data, and review metadata such as `seen`, `streak`, `misses`, `status`, `due`, `interval`, and optional `starred`. Older backups without starred fields remain compatible. Theme, shuffle, and reverse preferences are stored separately in localStorage.

Storage prefers IndexedDB (`StudyDeckDatabase` with the `state` object store) and falls back to localStorage when necessary. If both fail, the UI warns that saving is unavailable. This is **per-browser/per-origin persistence**, not synchronization.

Images attached to cards are resized/compressed before being stored. Large backups or too many attached images can still approach browser quota limits.

## Review algorithm

- Known streaks map to due intervals `[1, 3, 7, 14, 30, 60, 120]` days, capped at the last entry.
- Missed cards have their streak reset, are marked `learning`, are due after approximately 10 minutes, and are appended to the current active queue.
- Starting a due review selects cards with no due date or a due date in the past. Other modes select all, learning, or starred cards. Shuffle and reverse are session options. Practice tests use shuffled questions and unique distractors from other deck answers, normalized exact-text scoring for written answers, and do not change review metadata.

This is intentionally simple: there is no FSRS/SM-2 parameter estimation or performance analysis.

## Import and generation pipeline

1. File selection or drag/drop triggers a client-side extractor.
2. TXT/MD/CSV/TSV uses native file text reading.
3. DOCX uses Mammoth.js.
4. PDF uses PDF.js. The first 16 pages are read; pages with insufficient embedded text are rendered and passed through OCR.
5. Images use Tesseract.js OCR in English.
6. Extracted text is presented for revision, then a single parser detects explicit pairs, Q/A lines, and definitional sentences before punctuation in the definition. Paragraph boundaries preserve long definitions, case-name abbreviations, and dates. Standalone terms become incomplete vocabulary drafts, while unrecognized passages retain source text for manual question creation.
7. Draft review renders 12 cards per page with auto-growing fields. Selection and saving apply across pages, and draft state is isolated by deck. Exact normalized front/back duplicates are skipped. The generator rejects sources above 400,000 characters or 150 entries instead of silently truncating them.

On-demand scripts currently load from:

- PDF.js 3.11.174: https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/
- Tesseract.js 6: https://cdn.jsdelivr.net/npm/tesseract.js@6/dist/tesseract.min.js
- Mammoth 1.13.0: https://cdn.jsdelivr.net/npm/mammoth@1.13.0/mammoth.browser.min.js

The code is not bundled, so availability and behavior of those third-party CDNs is outside this repository's control. Live OCR/PDF/DOCX loading was not fully end-to-end verified in the initial version; test on intended browsers before depending on it for coursework.

## Bulk vocabulary generation

The single **Generate flashcards** pathway parses a list containing up to **150 entries**, whether definitions, structured pairs, or standalone terms. It preserves the entire supplied answer and recognizes one term per line, definition sentences, `term: definition`, `term | definition`, `term - definition`, TSV, and CSV with a header (or a CSV file). Exact normalized front/back pairs are deduplicated; different definitions of the same term may coexist.

Terms with supplied definitions become selected drafts immediately. Only when the user enables the opt-in lookup checkbox, missing English definitions for standalone terms are optionally fetched via:

```text
GET https://api.dictionaryapi.dev/api/v2/entries/en/{encoded_term}
```


Requests are made from the user's browser, at up to five concurrent requests with a 12-second timeout per term. Cancellation stops new requests after the current requests finish. There is no private API key or model in this path. Only the requested term is sent to the external dictionary endpoint; the app does not send whole source notes. If a lookup returns no entry, times out, is blocked, or is rate-limited, the card stays editable but **unselected** until the user supplies a valid answer.

Dictionary definitions may not match course-specific usage. The app displays the first available definition, including part of speech when provided, and relies on the user to review it. This path uses network access and is distinct from offline rule-based generation from supplied term/definition pairs.

## Security and privacy considerations

- User-entered flashcard content persists locally in the selected browser profile, unless the user exports it.
- Vocabulary terms searched in the online English dictionary are transmitted to dictionaryapi.dev; supplied definitions, whole notes, and decks are not intentionally sent in the lookup.
- The app does not intentionally send uploaded notes to a model/API, but third-party scripts and OCR language resources are downloaded over the network.
- GitHub Pages deployment publishes the **code**, not the user's locally stored cards or notes.
- Backups contain the user's study content and may include image data. Handle backup files accordingly.
- Like any site, browser storage can be cleared and is not a substitute for backups.

## Verification and limitations

The current revision passed a 100-entry real-world definition-list regression test, comparing all parsed term and answer strings with the supplied source, plus mixed-format, 150-entry, save, deck isolation, delete-folder/delete-deck, and theme checks in a simulated DOM. The original user notes were not committed. Visual browser testing, live OCR and external dictionary network behavior were not fully verified. The parser remains heuristic: arbitrary prose or wrapped OCR may require review and editing. Unsaved drafts are session-only; saved cards retain the existing IndexedDB schema.

## Suggested future improvements

- Replace the rule-based Q/A generator with an optional, opt-in AI provider, with clear handling of costs and content privacy.
- Add an in-app migration/export format validator and merge-import mode.
- Add automated tests for extraction, due scheduling, and restore behavior.
- Add optional cloud sync/account storage only with explicit user consent.
- Consider bundling and pinning dependencies, a CSP, and offline-first caching for a reproducible deployment.

## Maintaining the repository

When editing the application, update **both** `index.html` and `studydeck_auto_generate.html` or remove the duplicate standalone file as part of an intentional migration. The original file is preserved so that earlier shared links and downloads remain easy to identify.