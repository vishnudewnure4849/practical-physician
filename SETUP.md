# Practical Physician V1.0

Independent progressive web app. Initial content is one educational plantar fasciitis topic; other indexed topics are clearly marked pending.

## One-time deployment
1. Create a new GitHub repository named practical-physician. Upload the contents of this ZIP (not the enclosing folder) to its root. Enable Pages from main/root under Settings > Pages.
2. Create a dedicated Google Sheet named Practical_Physician_Library, with a tab named Library. Paste the header line from library-header.csv into row 1 (split text to columns using comma if required). Keep this educational sheet separate from all identifiable patient data and private records.
3. In Google Sheets, File > Share > Publish to web, select only the Library tab, CSV format. Publishing makes that educational content public. Enable automatic republication if available. Copy the published CSV URL. Do not use the private editing link. If you prefer not to publish, do not connect the public CSV feed.
4. Open the deployed site, select Setup, paste the CSV URL, Save and refresh. Check refresh succeeds. On iPhone Safari, Share > Add to Home Screen. Open online once before relying on offline mode.

## Project instructions to append
Use the 20 existing department names exactly as listed in data.js. After I say SAVE TOPIC, use the connected Google Drive/Sheets tools to update Practical_Physician_Library, Library tab, with the complete corrected educational discussion. Never add patient identifiers or private notes. Verify the exact sheet ID, read headers and existing topic ID before writing. Use stable IDs (two-digit department number, hyphen, lowercase topic slug with non-alphanumeric runs replaced by hyphens; e.g. 09-plantar-fasciitis). Upsert instead of appending duplicates. Each of the 13 clinical sections goes into its own cell, with separate points on separate lines. Include distinguishing history for each differential; do not provide treatment for differential diagnoses unless requested. Preserve evidence, dosing precautions and references; use status Reviewed only after checking the content and sources; otherwise Draft. Read back the written row and confirm success or report failure. Do not claim a save without verifying. Do not update the website code for content-only changes. App refresh loads Reviewed rows only. Do not overwrite other entries.

## Routine
Discuss a topic in its department chat, then SAVE TOPIC. Open the app online; it refreshes on launch or when you tap Refresh. Publication can take time. Offline, previously synced content and bookmarks stay on the same device/browser. No repeated ZIP uploads needed for content-only changes. New app features may require a new code release.

## Limits
GitHub and Sheets deployment have not been performed. Public CSV connectivity, iOS installation and offline behavior must be tested on the hosted site. No patient data should ever be stored in this public library. Topic names are a starter index, not a complete medical curriculum. Educational reference only; clinical decisions require current source and patient-specific verification.
