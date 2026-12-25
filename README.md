# cv-intake-zapier-automation
# CV Intake Automation (Google Forms → Google Sheets → Zapier → Gmail)

Automated client-intake prototype modeled on a career-services workflow (CV review / application support requests). Captures validated submissions via Google Forms, stores structured records in Google Sheets, and triggers automated email alerts via Zapier to Gmail.

## Workflow Overview
1. **Intake (Google Forms):** Collects structured client request fields (e.g., `[Full Name, Email, Service Requested, Priority, Target Role, Notes]`).
2. **Storage (Google Sheets):** Native form-to-sheet link appends each submission directly into `Form Responses 1` with a timestamp and zero task consumption.
3. **Trigger (Zapier → Google Sheets):** Watches for `New Spreadsheet Row` events.
4. **Action (Zapier → Gmail):** Sends a formatted email alert containing mapped submission details from the new row.

## Testing & Data Accuracy Checks
- Submitted dummy test entries covering `[standard submission, priority/option change, and a blank optional field]`.
- Verified column alignment inside Google Sheets (no shifted headers or missing timestamps).
- Confirmed successful execution in **Zap History** and verified mapped fields arrived accurately in the inbox (no broken placeholders or blank body text).

## Screenshots
- `screenshots/zap-history-success.png` — Successful Zap execution log *(personal details redacted)*
- `screenshots/sheet-and-email-alert.png` — Logged spreadsheet row alongside the delivered Gmail notification

## Troubleshooting Notes
- **Issue:** Step 2 (Gmail → Send Email) failed in Zap History reporting missing `"to", Cc, Bcc, From, and From Name` fields.
  - **Root cause:** No valid recipient email address reached the email action at runtime.
  - **Fix:** Explicitly configured the `To` recipient (static alert inbox for internal notifications, or required dynamic email field for applicant replies), selected the `From` mailbox, re-tested Step 2, confirmed delivery, and republished the Zap.
- **Keep sheet headers intact:** Renaming, deleting, or reordering columns in `Form Responses 1` after setup breaks Zapier's field mapping. If the form changes, refresh sample fields in Step 1 and re-map Step 2 before republishing.
- **Expected delay on free tier:** Scheduled polling runs on an interval rather than instantaneously; verify in **Zap History** before treating a delayed email as a failure.
