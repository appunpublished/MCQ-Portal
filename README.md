# StudyGrid — Google Drive Folder Edition

## What this build does
- Reads Excel workbooks from one predefined Google Drive folder.
- Automatically discovers `.xlsx`, `.xls`, and `.csv` files.
- Shows each workbook as a separate dataset tab.
- Provides learning, configurable columns/session size, basic MCQs, cell editing, row addition/deletion, Excel export.
- Saves edited workbooks only when **Save to Google Drive** is clicked.
- Does not use Google Picker, a Google Cloud API key, or an OAuth Client ID in the website.

## One-time owner setup
1. Create a Google Drive folder for StudyGrid datasets.
2. Copy the folder ID from its URL (`https://drive.google.com/drive/folders/FOLDER_ID`).
3. Open [Google Apps Script](https://script.google.com/) and create a project.
4. Paste `Code.gs` into the Apps Script editor.
5. Set `CONFIG.FOLDER_ID` and `CONFIG.OWNER_EMAIL` at the top of `Code.gs`.
6. In Apps Script **Services**, add the **Drive API** advanced service (v3).
7. In Project Settings, set the script timezone if desired.
8. Deploy → New deployment → Web app:
   - Execute as: **Me**
   - Who has access: **Only myself**
9. Authorize the requested Drive and Sheets permissions.
10. Copy the Web App URL ending in `/exec`.
11. Open StudyGrid, paste the URL, and click **Connect folder**.

## Important owner-access note
This deployment is intended for a single owner using the same Google account in the browser. Apps Script is configured to execute as the owner and the deployment is restricted to that owner. If Google returns a sign-in or access page instead of JSONP, confirm that the browser is signed into the same Google account and redeploy with **Only myself**.

## Saving behaviour
- Editing is local in the current browser session.
- Clicking **Save to Google Drive** sends the edited table to Apps Script.
- Apps Script creates a temporary Google Sheet, exports it as XLSX, and updates the original Drive file.
- The original file ID and folder location are retained.
- Keep a backup of important workbooks before the first test. The update replaces the original workbook contents with a single worksheet named from the data grid; other worksheets and advanced Excel formatting/formulas are not preserved by this V1 bridge.

## Uploads
New uploads are converted to a single-sheet Excel workbook and placed in the configured folder. The current V1 UI supports upload from the browser. If cross-origin Apps Script form posting is blocked by browser or deployment policy, use Drive directly to add the workbook and click **Refresh folder**.

## Files
- `index.html` — GitHub Pages frontend
- `Code.gs` — Google Apps Script folder bridge
- `README.md` — setup and limitations
