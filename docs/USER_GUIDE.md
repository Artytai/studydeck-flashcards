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

## 4. Study and repeat

Use **Flashcards** for a deck and choose:

- **Study due cards** to focus on cards scheduled for review.
- **Study all** to review the complete deck regardless of due date.
- **Still learning only** to practice cards previously missed.
- **Starred** to focus on marked cards.

Enable shuffle or reverse direction before beginning a session. Star cards during study or from All cards. Use Space to flip and 1/2 to grade a revealed card when not typing.

Read the question, click to flip, and choose **Know it** or **Still learning**. Missed cards rejoin your active queue. Known cards stay in the deck and return on future days as scheduled.

## Practice tests

Choose **Test**, select multiple choice or written answer, and choose 10, 20, or all available questions. Review the score and retry missed questions. Written answers use normalized exact matching, with an option to mark an equivalent answer correct yourself. Test results do not change spaced-review history.

## 5. Manage a deck or class folder

Select the deck or class and open **⋯ Manage** next to the title. Use **Rename deck**, **Delete deck**, **Rename class folder**, or **Delete class folder**. To remove the initial Biology sample, select Biology Basics and choose Delete deck; to remove the entire sample class, choose Delete class folder. Deletion permanently removes the selected cards and review progress and requires confirmation. Export a backup if needed.

Open **All cards** to search, filter by status or star, edit, or delete individual cards. Generated cards are regular deck cards; they do not depend on the uploaded source file after saving.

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