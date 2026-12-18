# Everspire Tower

The Command Center uses the owner's private Google Sheets database as the source of truth. Task creation writes a single row to `Tasks`; status changes update column F. Refresh on tab focus and every 30 seconds keeps ChatGPT's database edits visible. Dates, times and minutes remain blank for new tasks.

## One-time Google Cloud setup

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create or select a project. Note its numeric project number.
2. Enable the Google Sheets API and Google Picker API for that project.
3. Configure the Google Auth Platform consent screen. For a personal Google account, choose an External audience and add your own account as a test user while the app is in testing.
4. Create an OAuth client of type Web application. Add `https://patricko10.github.io` as an authorized JavaScript origin (no path or trailing slash). The frontend requires the client ID, not a client secret.
5. Create a browser API key. Restrict its website referrers to `https://patricko10.github.io/*` and restrict the key to Google Picker API.
6. Open [the Command Center](https://patricko10.github.io/Everspire-Tower/), expand One-time setup, and enter the Web client ID, project number and restricted browser API key. Click Save settings.
7. Connect Google, select the intended Google account, grant access, then use Choose database to select the existing spreadsheet named `Personal_HQ_database`.

The app requests only the `drive.file` scope; the Google Picker authorizes the selected file. Do not publish the spreadsheet, commit its contents or enter a client secret. By default access tokens are held in memory only. On a trusted personal device, opt into Keep me connected when I reload this tab to temporarily retain the short-lived token in sessionStorage; scripts on this site can access that token during its lifetime. Disconnect clears it. Expired tokens always require Google reconnection. No refresh token or private task data is stored in browser storage. Each browser needs its own settings and Google authorization. The application does not load the legacy public JSON task seed or import old browser-only tasks automatically. Previous browser-local task data is left untouched; add any missing legitimate tasks to the private sheet after checking for duplicates.

## Expected database structure

`Tasks!A:H`: ID, Action, Project, Quadrant, Minutes, Status, Date, Time. Quadrant is numeric 1–4. The dashboard requires this exact header and spreadsheet title. No edits are made to other tabs; no private data is written to GitHub. Task names are written as raw values, not formulas. The dashboard checks the database after writes.

## Verification

After connecting, confirm that existing sheet tasks appear in the four quadrants. Add a temporary Q2 task and verify its row in the Sheet, then change its completion status and verify column F. Finally refresh from another authorized browser. Do not claim synchronization is operational before the owner completes OAuth configuration and these live checks.
