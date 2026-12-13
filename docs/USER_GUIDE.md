# StudyDeck user guide

## 1. Start a class and deck

Open `index.html` or the published GitHub Pages site. Use **New class folder** in the left sidebar for a subject such as Biology, then **New deck name** beneath that class for a topic such as Cell Biology. Select the deck to study or modify it. Use the theme selector in the top bar to switch between **Dark mode** (black with muted copper-red accents), **Light mode**, and **System theme**.

## 2. Add cards manually

Select **Add cards** and enter a front (prompt) and back (answer). You can attach an image or enter multiple structured pairs. The text importer recognizes formats such as:

```text
Mitosis: Division of a cell into two daughter cells.
What does ATP stand for? | Adenosine triphosphate
Photosynthesis :: The process of converting light energy into chemical energy.
```

The manual file importer accepts `.txt`, `.md`, and `.csv` for card pairs. Uploading an image in **Add cards** creates an image prompt to edit manually; to **read text from a picture**, use **Generate cards** instead.

## 3. Generate cards automatically

1. Open the desired deck and select **Generate cards**.
2. Paste notes or upload PDF, DOCX, TXT, MD, CSV, TSV, or readable PNG/JPG/WEBP images.
3. Check the extracted text. For best results, put one term and full definition in each paragraph or line.
4. Click the single **Generate flashcards** button. The app automatically recognizes definition sentences, structured pairs, and standalone vocabulary.
5. Review the cards. Full answers expand to fit; navigate the 12-card pages with Previous/Next. All complete source pairs are selected initially. Incomplete drafts are marked for review.
6. Edit and select any incomplete cards you want. **Save cards to deck** saves selected complete drafts across all pages. Unselected drafts remain available for further editing.

Example:

```text
The Bill of Rights is the first ten amendments to the U.S. Constitution.
Photosynthesis: Plants convert light energy into chemical energy.
Osmosis | Movement of water across a selectively permeable membrane.
Evaporation
```

The app keeps full definitions, dates, punctuation and complete case names. It recognizes CSV with a word/definition header, tab-separated pairs, and consecutive Q:/A: lines. Standalone words without answers remain incomplete unless you enable **Look up missing English definitions online**. That optional feature sends only the queried terms to dictionaryapi.dev. Review dictionary meanings against your own course notes.

Unrecognized paragraphs become review drafts with the original passage intact; add a suitable question rather than relying on invented information. This rule-based approach is best for definition lists, not arbitrary lecture transcripts.

Limits: 150 entries and 400,000 characters per batch, 12 files, 18 MB per file, and the first 16 pages of each PDF. The app reports over-limit batches instead of silently dropping text or cards. OCR and optional dictionary lookups require internet access. New uploads replace the unsaved source after confirmation; draft sets are kept separate for each deck until the page is closed or reloaded.

## 4. Flashcard study methods and keyboard controls

Choose **Flashcards**, then a study method before starting:

- **Basic sorting** (default for new preferences): classify each card once as Still learning or Know it. When the round ends, select Review still learning to practice difficult cards again.
- **Browse cards**: freely flip, navigate, shuffle, play cards automatically, and listen to either side. Browsing does not change your saved grades.
- **Spaced repetition**: flip first, then rate Repeat, Hard, Okay, or Easy. Repeat returns the card to the current queue and schedules it after about 10 minutes; Hard schedules another review after about 30 minutes. Okay advances the existing streak intervals; Easy advances the streak by two, with a minimum four-day interval. This is a simple heuristic, not Quizlet's proprietary algorithm or FSRS.

Study all, still-learning, or starred cards with your selected method. **Study due** always uses spaced repetition. Shuffle and choose either side first. Ratings can be undone within the active session (up to 100 recent actions).

| Key | Action |
| --- | --- |
| Up / Down arrow, Space or F | Flip the flashcard |
| Left / Right arrow (basic sorting) | Still learning / Know it |
| Shift + Left / Right arrow (basic sorting) | Navigate without grading |
| Left / Right arrow (browse or spaced) | Previous / next available card |
| 1 / 2 (basic sorting) | Still learning / Know it |
| 1 / 2 / 3 / 4 (spaced repetition) | Repeat / Hard / Okay / Easy |
| S | Star or unstar |
| A | Read current side aloud |
| R | Shuffle remaining cards |
| Z, U or Backspace | Undo last rating |
| X | Toggle fullscreen |
| Esc | Exit fullscreen without ending the study round |

Click **Fullscreen** or press X during a study round to hide the surrounding app. The app requests native browser fullscreen when supported, otherwise it fills the browser viewport. Arrow keys are consumed instead of scrolling the webpage, including held-down arrows. Escape returns to the normal page without resetting the current card, queue or grades. Use **Options / end** to end the round. Long cards can still be scrolled with a mouse or touch.

Shortcuts do not intercept typing in forms or a sharing modal. In spaced repetition, pressing a rating shortcut before revealing the other side flips the card rather than recording a rating.

**Learn** offers mixed practice, multiple choice, Write and Spell (audio), with retry of missed cards. **Test** offers mixed, multiple-choice, written and true/false questions. Both support starred-only practice and choosing the answer side. Press 1–4 to select an answer and Enter to submit a written response (Shift+Enter inserts a line break). **Match** selects up to six distinct text pairs for a timed round. These three modes do not change spaced-review history. Audio depends on browser speech synthesis support; written answers use normalized text comparison with a manual equivalent-answer override, not AI grading. True/false distractors are generated from other deck answers and may be ambiguous if your cards share equivalent meanings.

## 5. Manage a deck or class folder

Select the deck or class and open **⋯ Manage** next to the title. Use **Rename deck**, **Delete deck**, **Rename class folder**, or **Delete class folder**. To remove the initial Biology sample, select Biology Basics and choose Delete deck; to remove the entire sample class, choose Delete class folder. Deletion permanently removes the selected cards and review progress and requires confirmation. Export a backup if needed.

Open **All cards** to search, filter by status or star, sort by question A–Z/Z–A, due date, most missed, or newest insertion, and edit or delete individual cards. Sorting the view does not permanently rearrange the deck. Generated cards are regular deck cards; they do not depend on the uploaded source file after saving.

## Share a set with classmates

Select a deck, then click **Share set** beside **Manage**. Click **Copy link** and send it to a classmate. They can open it in a current browser, preview the first cards, select a folder (or create the Shared sets folder), and click **Save copy & study**.

Only the deck title, fronts, backs, and embedded pictures are shared. Stars, review history, class names, and other decks are excluded. The recipient can edit and study their copy without changing your original. If the recipient already has a deck with the same title, StudyDeck gives the imported copy a numbered name.

If a link is too long, cannot be opened in a particular browser, or is truncated by a messaging app, select **Download set file**. Send the `.studydeck.json` file. The recipient opens StudyDeck, selects **Import set** in the top bar, then **Choose set file**. They can also paste a link through Import set rather than navigating to it.

Share links and files can be forwarded by anyone who has them. They are snapshots, not private invitations or synchronized decks, and cannot be revoked after distribution. Do not include information you do not want recipients to retain. No sign-in is required.

**Import set** adds a single deck to your library. **Restore**, by contrast, replaces your entire library from a full backup; do not use Restore for a shared set file.

## 6. Export, restore, and change devices

Use **Export** to download a JSON backup of your classes, decks, and review history. Use **Restore** to load a backup, but be aware that restore **replaces the current library** rather than merging it. Export the current library before restoring another backup.

A downloaded HTML file, a GitHub Pages deployment, and different browsers generally use separate storage. To migrate, export from the old location, open the new location, then restore.

## 7. Troubleshooting

- **Nothing saved after refreshing:** browser storage may be disabled; export frequently and try a normal browser window.
- **Image has no text:** use a clear, uncropped image with high contrast and readable text.
- **PDF or DOCX import fails:** confirm internet access for on-demand libraries; try a TXT version of the notes.
- **OCR takes a while:** scanned pages must be rendered and read as images; use fewer or smaller pages.
- **Generated card is incorrect:** edit the draft or remove it before saving. This app does not check factual correctness.
- **No drafts appear:** try clear definitions, complete factual sentences, or `question | answer` pairs.