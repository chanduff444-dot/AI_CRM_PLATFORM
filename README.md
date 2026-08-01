# chandu_sales_crm_Automation

AI CRM Automation Platform

Summary

This repository contains the CREZAM Sales Automation project: an n8n-based automation that captures leads, normalizes and enriches data, stores leads in Google Sheets, and synchronizes them with Odoo CRM. It includes inbound/outbound automation, activity scheduling, and AI-driven workflow routing.

Contents

- `CREZAM SALES AUTOMATION (3).json` — n8n workflow export
- `images/` — place screenshots or architecture diagrams here

Features

- Lead capture (multi-step form)
- Webhook reception and processing
- Google Sheets lead storage
- Odoo CRM synchronization (leads, opportunities, contacts)
- Activity automation and follow-ups
- AI-assisted routing and messaging

Status

Most core workflow components are implemented. AI memory and customer intelligence modules are in progress.

Technical stack

- n8n
- Google Sheets API
- Odoo CRM
- Gmail
- Webhooks
- HTML/CSS/JavaScript

How to use

1. Add any images to the `images/` folder.
2. Import `CREZAM SALES AUTOMATION (3).json` into n8n to restore the workflow.
3. Configure n8n credentials for Google Sheets, Gmail and Odoo.

Initialize a Git repo locally and push to GitHub:

```bash
cd "c:/Users/chandrajit/Desktop/CRM"
# initialize and commit
git init
git add .
git commit -m "Initial commit: chandu_sales_crm_Automation"
# add remote (replace URL with your GitHub repo)
git remote add origin <YOUR_REPO_URL>
git branch -M main
git push -u origin main
```

If you share the repository URL, I can add the remote and push for you.

License

Specify a license if you'd like (e.g., MIT). If you want, I can add a `LICENSE` file.
