# Vocabulary MCQ Portal

A static, browser-based vocabulary quiz app. It reads an Excel or CSV vocabulary list and generates multiple-choice questions. No backend, account, or database is required.

## Features
- Upload `.xlsx`, `.xls`, or `.csv` files.
- Automatically detects `Word`, `Meaning`, `Synonym`, and `Antonym` columns (case-insensitive; also accepts `Vocabulary`, `Term`, `Definition`, and plural synonym/antonym headers).
- Choose an inclusive Excel row range. Excel row numbers include the header row; for example, rows 2–51 select the first 50 data rows when row 1 is the header.
- Leave both row fields blank to use all vocabulary entries.
- Generate Word → Meaning, Word → Synonym, Word → Antonym, and Meaning → Word questions.
- Four shuffled choices, instant feedback, score, accuracy, and answer review.
- Data is processed in the browser and is not uploaded to a server.

## Run locally
Open `index.html` in a modern browser. Excel support uses the SheetJS browser library from jsDelivr, so an internet connection is needed to load that library. CSV parsing is built in.

## Publish on GitHub Pages
1. Create a new GitHub repository (for example, `vocab-mcq-portal`).
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will be shown in the Pages settings.

## Expected spreadsheet format
The first row should contain headers. Minimum required column: `Word`. For all question types, include `Meaning`, `Synonym`, and `Antonym` too. Other columns (S.No., Example, Pronunciation, Root word, etc.) are ignored.
