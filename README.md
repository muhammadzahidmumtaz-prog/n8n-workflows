# n8n Workflows — Backup

Backup JSON exports of Janu's n8n Cloud workflows, exported 21 November 2026 from https://devilzdad.app.n8n.cloud.

## Why this repo exists

The n8n Cloud trial ends on 1 December 2026. After that the cloud instance is deleted, so these JSON files are the safe copy of every workflow. Keep them here so any workflow can be restored on any n8n (Cloud, self-hosted, or another hosted instance).

## What's in here

One JSON file per workflow, named after the workflow in lowercase with hyphens (for example `email-tracker.json`, `morning-news-digest.json`, `receipt-expense-tracker.json`).

## How to restore a workflow

1. Open any n8n (Cloud, local, or hosted).
2. Go to **Workflows** → click the **...** menu (or **New** → **Import from File**).
3. Choose **Import from File** and pick the workflow's `.json` file from this repo.
4. The workflow appears with all its nodes. Save it.

## Important: credentials are NOT in these files

n8n strips credential values when a workflow is exported. After importing a workflow you must reconnect its accounts on the new n8n before it will run:

- **Google Gemini** (AI model) — reconnect the Gemini API credential.
- **Google Sheets / Google Drive / Gmail** — reconnect the Google account.
- **WhatsApp** — reconnect the WhatsApp Cloud API credential.
- Any other node credentials the workflow uses.

The workflow structure, prompts, and settings are all in the JSON. Only the secret values need reconnecting.

## Notes

- Exported 21 November 2026 from n8n Cloud (`devilzdad.app.n8n.cloud`), signed in as munna14111978@gmail.com.
- These are backups only. Nothing here was modified from the exported files.
