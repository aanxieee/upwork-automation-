# Upwork Automation (n8n)

This repo houses the n8n workflow and supporting docs for scoring Upwork jobs and logging them to Airtable.

## Structure
- workflow/: n8n export of the automation.
- docs/: setup instructions, credential template, and reporting placeholder.
- demo/: placeholder for a short demo recording.

## Quick start
1) Install n8n (self-hosted or desktop) and create accounts for Apify, Airtable, and OpenAI.
2) Duplicate docs/credentials.template.env into a real .env or n8n credentials and fill the values.
3) Import workflow/upwork_automation.json into n8n.
4) Update the HTTP request token, Airtable base/table IDs, and OpenAI model/credential names to match your environment.
5) Enable the schedule trigger inside n8n when you are ready to run on an interval.

## Notes
- docs/report.docx and demo/demo-video.mp4 are placeholders; replace with your generated report and demo recording.
- The workflow currently queries for "n8n" jobs and runs every 8 hours; adjust as needed.
