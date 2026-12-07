# Automated Transaction Processing Workflow (n8n)

An n8n workflow that automatically extracts transaction details from Gmail notifications and records them in Google Sheets, organized by month.

## Features

- **Automatic Extraction** – Retrieves transaction emails from Gmail.
- **Data Processing** – Extracts and cleans transaction amounts, merchants, dates, and times.
- **Monthly Organization** – Dynamically groups transactions into monthly Google Sheets tabs (e.g., `July 2025`).
- **Auto Sheet Creation** – Creates a new tab if it doesn't already exist.
- **Duplicate Prevention** – Fetches emails after the latest processed transaction date.
- **Automatic Opening** – Opens the Google Sheet in your default browser after processing.

## Setup

1. Import `automated-transaction-processing.json` into your n8n instance.
2. Configure your credentials:
   - Gmail OAuth2
   - Google Sheets OAuth2
3. Replace the placeholder Google Sheet IDs with your own.
4. Update the Gmail sender filter to match your transaction notification emails.
5. Run manually or configure a schedule.

## Workflow Overview

1. **Manual Trigger** – Starts the workflow.
2. **Gmail** – Retrieves transaction notification emails.
3. **Code Nodes** – Extracts, sanitizes, and organizes transaction data.
4. **Google Sheets** – Finds or creates monthly tabs and records transactions.
5. **Execute Command** – Opens the Google Sheet after processing.

## Notes

- Default currency: USD (customizable in the Code nodes).
- Timezone handling is configured for portability.
- Ensure your Google and Gmail credentials have the required permissions.
- All credentials, IDs, and example values are placeholders.

## Requirements

- n8n
- Gmail account
- Google account with Google Sheets access
- Configured OAuth2 credentials

---

**Disclaimer:** This workflow is provided as a template. Review and test it with sample data before processing real transactions.
