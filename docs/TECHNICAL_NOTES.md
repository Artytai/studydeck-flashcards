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


Requests are made from the user's browser, at up to five concurrent requests with a 12-second timeout per term. Cancellation aborts active dictionary requests immediately or stops new file reads after the current read finishes. There is no private API key or model in this path. Only the requested term is sent to the external dictionary endpoint; the app does not send whole source notes. If a lookup returns no entry, times out, is blocked, or is rate-limited, the card stays editable but **unselected** until the user supplies a valid answer.

Dictionary definitions may not match course-specific usage. The app displays the first available definition, including part of speech when provided, and relies on the user to review it. This path uses network access and is distinct from offline rule-based generation from supplied term/definition pairs.

## Portable set sharing

Share set serializes only an allowlisted version-1 payload: `{format: "studydeck-set", version: 1, name, cards: [{front, back, image?}]}`. It omits internal IDs, class folders, other decks, star status, due dates, and review history.

For links, UTF-8 JSON is encoded as base64url in a URL fragment (`#studydeck=1.u.` for plain JSON or `#studydeck=1.g.` for gzip). Native CompressionStream/DecompressionStream is used when available, with an uncompressed-link fallback at creation time. No content is sent to a sharing backend. The fragment is decoded on the recipient's device after storage initialization and the user must confirm importing. The consumed fragment is removed from the address bar after import or dismissal.

Validation rejects unknown formats, missing fields, oversized content, and non-embedded or unsupported image types. Limits are 5,000 cards, 25 MiB of decoded JSON, and approximately 32,000 URL characters; decompression output is bounded. Longer links and image-heavy sets use the single-deck JSON file workflow. Standard full-library backups remain a separate format and use Restore.

Import creates fresh card/deck IDs, resets progress, and appends a new deck to an existing or newly created Shared sets folder. It assigns a numbered suffix on a title collision rather than overwriting a deck. All changes use the original persistence layer. Links/files are portable, unencrypted snapshots and not revocable or automatically updated.

Verification: JavaScript syntax, uncompressed share-link round trips (including Unicode and embedded image data), 150-card sets, oversized uncompressed link fallback, schema validation, fresh-progress imports, name collision handling, and original parser behavior were checked in a simulated browser environment. Native gzip, clipboard, Web Share, file chooser, and the live GitHub Pages interface have not been tested end to end.

## Security and privacy considerations

- User-entered flashcard content persists locally in the selected browser profile, unless the user exports it.
- Vocabulary terms searched in the online English dictionary are transmitted to dictionaryapi.dev; supplied definitions, whole notes, and decks are not intentionally sent in the lookup.
- The app does not intentionally send uploaded notes to a model/API, but third-party scripts and OCR language resources are downloaded over the network.
- GitHub Pages deployment publishes the **code**, not the user's locally stored cards or notes. Sharing explicitly creates a portable copy of the selected deck; anyone with the link or file can read and redistribute its contents.
- Backups contain the user's study content and may include image data. Handle backup files accordingly.
- Like any site, browser storage can be cleared and is not a substitute for backups.

## Study interaction revision

The flashcard session distinguishes free browsing, basic sorting, and four-rating spaced review. The session maintains a queue and a current index. Flipping updates only the existing card button's face; moving or rating updates the study content rather than rebuilding the entire library. Each rating stores a bounded undo snapshot and persists card metadata through the existing storage layer. Basic sorting appends missed cards; spaced review schedules missed cards for a later session. Browsing, practice tests, and matching never grade cards.

Delegated clicks reject disabled controls and rapid double-click rating events. Keyboard shortcuts work on focused flashcards and do not intercept editable fields, dialogs, modifier combinations, IME composition, or held-key repeat. Autoplay runs a single cancellable timer in browse mode, and is stopped on manual navigation or leaving the study view. Speech synthesis is optional and browser-dependent.

Regression checks exercised all 150 cards, focused-button keyboard navigation, flipping, protection of typing, direct grading, undo restoration, repeat scheduling, mixed Learn questions, Match completion, and the existing source-definition parser. Tests used simulated DOM/storage, not a live browser. The intermittent user-reported click issue was not reproduced in their actual browser, so the revision addresses identifiable causes rather than claiming every browser-specific bug is resolved. Browser audio, autoplay timing, real-device touch behavior, and live deployment still need end-to-end verification.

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