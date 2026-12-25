# StudyDeck

A lightweight, local-first flashcard study app inspired by the core flashcard workflow in Quizlet. StudyDeck runs as a standalone HTML page without an account, server, build tools, or an API key. It organizes cards into class folders and decks, remembers which cards you know, and can make editable flashcard drafts from lecture notes, screenshots, and textbook pages.


## Features

- **Share sets:** copy a share link or download a portable set file. Recipients preview the cards and add their own independent copy without signing in. Only the deck title, questions, answers, and embedded pictures are included; personal progress and other decks stay private.
- **Class folders and decks:** create, rename, and delete subjects and sets using the Manage menu. Deletion requires confirmation.
- **Black theme:** true black background with muted copper highlights, plus light and system theme options. Your preference is saved in your browser.
- **Study tools:** browse, sort, or use four-rating spaced review; Learn, Test, and Match; keyboard navigation, undo, shuffle, audio, autoplay, starred cards, and reverse direction.
- **Flashcard reviews:** flip each card, then choose **Know it** or **Still learning**. Missed cards repeat within the current study session, and all cards retain their review history for future sessions.
- **Review scheduling:** known cards return after increasing day-based intervals; missed cards are due again sooner.
- **Automatic draft generation:** create up to **150 flashcards** in one batch from `.txt`, `.md`, `.csv`, `.tsv`, `.docx`, `.pdf`, images (screenshots or textbook photos), or pasted notes. One generator recognizes definition sentences, structured pairs, and standalone vocabulary terms. Supplied definitions are preserved; missing English meanings may be looked up only with the optional online lookup enabled. Preview and edit drafts before saving.
- **Manual editing and importing:** enter cards yourself, import structured question/answer text, edit or delete existing cards, and attach images to cards.
- **Local data and backups:** saved cards use IndexedDB where available, with a localStorage fallback. Export and restore a JSON backup.

## Flashcard study methods and keyboard controls

Choose **Flashcards**, then a study method before starting a review:

- **Basic sorting** (default): mark cards Still learning or Know it to sort through the deck in one pass. After the round, choose **Review still learning** to practice missed cards again.
- **Browse cards**: freely flip, go backward or forward, shuffle, play cards automatically, and listen to a side using browser text-to-speech. Browsing does not change your saved grades.
- **Spaced repetition**: rate Repeat, Hard, Okay, or Easy with live next-review interval previews on each button. Repeat returns the card to the current queue and schedules another review after about 10 minutes; Hard schedules it after about 30 minutes. Okay uses the existing streak intervals and Easy advances the streak by two with a minimum four-day interval. This is a simple scheduling heuristic, not Quizlet's proprietary algorithm or FSRS.

All study methods support all, due, learning, or starred cards, with shuffle and either side first. Use Options / end to choose another study method. Long answers expand instead of being clipped inside a fixed-height card. Ratings can be undone within the active session (up to 100 recent actions).

| Key | Action |
| --- | --- |
| Up / Down arrow, Space, or F | Flip the flashcard |
| Left / Right arrow (basic sorting) | Still learning / Know it |
| Shift + Left / Right arrow (basic sorting) | Previous / next card without grading |
| Left / Right arrow (browse or spaced) | Previous / next available card |
| 1 / 2 (basic sorting) | Still learning / Know it |
| 1 / 2 / 3 / 4 (spaced repetition) | Repeat / Hard / Okay / Easy |
| S | Star or unstar |
| A | Read current side aloud |
| R | Shuffle remaining cards |
| Z, U, or Backspace | Undo last rating |
| X | Toggle fullscreen |
| Esc | Exit fullscreen (or close open menu / card editor) |

Shortcuts do not intercept typing in forms or a modal. Space retains normal button activation when a different control is focused. Multiple-choice questions in Learn and Test also accept keys 1–4. **Learn** mixes multiple choice with written recall across the deck and lets you retry missed cards. **Match** selects up to six distinct text pairs for a timed matching round. Learn, Test, and Match do not change spaced-review history. Audio depends on browser speech synthesis support.

## Run locally

1. Download or clone this repository.
2. Open [`index.html`](index.html) in a recent browser. You can also open the standalone [`studydeck_auto_generate.html`](studydeck_auto_generate.html); both contain the same app.
3. Create a class folder, then a deck.
4. Use **Add cards** for manual entry or **Generate cards** to import notes and build drafts.
5. Review drafts, save the selected ones, and start studying.

No package installation, build step, or login is required.

> **Back up your cards.** Saved cards belong to the browser and site origin that created them. Opening the local file, another browser, or the GitHub Pages version can produce separate libraries. Export a JSON backup from the original location and restore it in the new one.

## Generate cards from files

1. Choose a deck and open **Generate cards**.
2. Paste notes or upload files. Check extracted text before generation. A new upload replaces the previous unsaved source and drafts only after confirmation.
3. Click **Generate flashcards**. A single parser recognizes term-definition sentences (including "is" and "are"), explicit separators, CSV/TSV pairs, and bare vocabulary terms.
4. If you have standalone English words with no definitions, optionally enable **Look up missing English definitions online** before generating. No dictionary requests are made by default.
5. Review the drafts. Complete both sides of any incomplete cards, select them, and save. Long answers expand, and review is paginated (12 cards per page). The Save button includes selected complete cards from all pages.

Examples:

```text
Photosynthesis is the process by which plants convert light energy into chemical energy.
A long legal case name (1990) is a decision with a complete description, including dates, punctuation, and multiple clauses.
Osmosis: Movement of water across a selectively permeable membrane.
Mitosis | Division of a cell into two daughter cells.
Evaporation
```

Definitions from your source are preserved without a fixed answer-length cutoff. Unrecognized passages are retained as incomplete review drafts rather than silently discarded; headings and exact duplicate pairs are skipped. There is a 150-entry batch limit. Split larger sources instead of losing entries to truncation.

The parser is deliberately conservative. It is not a language model and does not verify facts or guarantee correct parsing of arbitrary prose, charts, or OCR output.

| File type | Extraction path |
| --- | --- |
| TXT / Markdown / CSV / TSV | Browser text reader |
| DOCX | Mammoth.js text extraction |
| PDF with selectable text | PDF.js text extraction |
| Scanned PDF / PNG / JPG / WEBP images | Tesseract.js OCR |

The generation step is **rule-based, not a hosted AI model**. Standalone vocabulary terms can optionally request dictionary definitions from [dictionaryapi.dev](https://dictionaryapi.dev/) over HTTPS. Not every term has an entry, especially technical vocabulary, phrases, and proper nouns. Output quality varies; always proofread meanings, extracted text, questions, and answers.

To keep memory use manageable, the importer limits files to **12 per batch**, **18 MB each**, and **the first 16 pages per PDF**. The unified generator accepts at most 150 entries and 400,000 characters per batch. Oversized text or entry counts are rejected with a message; the PDF page limit is reported separately.

PDF/DOCX/OCR features load their libraries on demand from external CDNs and may require internet access on first use. The current app does not intentionally upload your notes or flashcards to an AI service. Vocabulary lookups send **only the terms being looked up** to dictionaryapi.dev. CDN requests still contact third-party hosts to fetch library code and OCR language resources.

## Review behavior

- **Know it:** increases the review streak and schedules the card after 1, 3, 7, 14, 30, 60, or 120 days, depending on streak.
- **Still learning:** resets the streak, schedules a new due time about 10 minutes later, and puts the same card back into the current study session queue.
- **Study modes:** due cards, all cards, still-learning cards, or starred cards. Shuffle and reverse options are available. Practice tests are scored independently of spaced-review history.

This is a simple spaced-review heuristic, not a validated memory-learning algorithm.

## Share flashcard sets

1. Select a deck and click **Share set** next to its title.
2. Choose **Copy link** (or the device's Share option when available). Send the link to a friend.
3. The recipient opens the link on StudyDeck, previews the set, chooses a class folder, and clicks **Save copy & study**. Alternatively, use **Import set** to paste a share link.
4. For large or image-heavy decks, choose **Download set file** instead. Send the `.studydeck.json` file; the recipient opens StudyDeck, clicks **Import set**, and chooses the file.

Sharing creates an independent snapshot. Existing decks are not overwritten; matching names get a numbered suffix. The recipient starts with fresh review progress. There is no shared live editing or account-based synchronization. Set files support up to 5,000 cards and 25 MiB of content; link length is capped at about 32,000 characters, and messaging apps may impose lower limits.

**Privacy:** a share link contains the deck content in its URL fragment, not a server-stored ID. Links and files are not encrypted or revocable. Anyone who receives a copy can read or forward it. The website does not upload the shared set to GitHub or a sharing database.

## Deploy on GitHub Pages

The site is static. With the files committed to your repository:

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select the default branch (usually `main`) and **/(root)**, then save.
4. Open the GitHub Pages URL shown in the Pages settings once publishing completes.

GitHub Pages hosts the app itself. It does **not** store or sync the cards saved in each visitor's browser.

## Documentation

- [User guide](docs/USER_GUIDE.md): using decks, imports, reviews, and backups.
- [Technical notes](docs/TECHNICAL_NOTES.md): structure, dependencies, data model, and limitations.

## Privacy, reliability, and limitations

- Browser data may be lost when clearing site data, using private browsing, encountering storage limits, or switching devices. Export backups regularly.
- PDF/image text extraction is imperfect, particularly for diagrams, dense tables, handwriting, small fonts, or blurry photos.
- No account, cloud sync, multi-user access, or server-side storage is included.
- Automatic drafts and third-party dictionary definitions may be incomplete or misleading; verify them against your course materials before studying.
- The app is an early standalone version. PDF, DOCX, and OCR integration paths were tested with simulated readers, but live third-party library loading was not fully verified.
- This repository does not declare a software license; add one if you want to grant reuse or contribution rights.

## Project files

```text
index.html                          GitHub Pages entry point
studydeck_auto_generate.html       Identical standalone app file
docs/USER_GUIDE.md                 End-user instructions
docs/TECHNICAL_NOTES.md            Implementation and limitations
```

---

coded by chatgpt 6-astra