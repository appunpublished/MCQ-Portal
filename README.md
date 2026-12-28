# Vocabulary Learning & MCQ Portal

## Master Excel format

Keep the master workbook in the repository root with the exact filename **`vocabulary.xlsx`**. The first worksheet must use these columns in this order:

| S.No. | Word | Meaning | Synonym | Antonym | Example | Pronunciation | Root word |
|---|---|---|---|---|---|---|---|

`Word` is required. The other columns are read and displayed in the daily lesson. Header matching is case-insensitive. Extra columns are ignored.

## Permanent source and updates

1. Add `vocabulary.xlsx` to the same GitHub repository as `index.html`.
2. The app fetches this file automatically when the page loads.
3. When you update the vocabulary, replace `vocabulary.xlsx` in GitHub and commit the change.
4. Refresh the portal to load the updated list.

The separate upload option remains available for temporary practice in the current browser session. It does not change the GitHub master file.

## Daily learning

- Daily lesson selects 20 words from the master list and rotates through the list by date.
- Each word displays meaning, synonym, antonym, example, pronunciation, and root word.
- Browser speech synthesis reads the word aloud; the Pronunciation column displays the phonetic guide from Excel.
- After word 20, the MCQ test uses only those 20 words.

At least 20 vocabulary entries are needed for daily learning. For meaningful four-option questions, populate the relevant meaning, synonym, and antonym fields.

## GitHub Pages

Upload `index.html`, `README.md`, and `vocabulary.xlsx` to the repository root. Then go to **Settings → Pages → Deploy from a branch → main → /(root)**.

The app runs in the browser without a backend. Excel parsing uses SheetJS from jsDelivr, so an internet connection is required.
