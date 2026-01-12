# Setup

Follow these steps to run the Upwork automation in n8n.

## Prerequisites
- n8n installed (desktop or self-hosted)
- Accounts and API access for Apify, Airtable, and OpenAI
- Airtable base/table already created for storing leads

## Steps
1) Copy docs/credentials.template.env to .env (or enter values directly in n8n credentials) and fill in your tokens/IDs.
2) In n8n, import workflow/upwork_automation.json.
3) Open the HTTP Request node and replace the Apify token and query parameters to match your needs.
4) Open the Analyse Job chain and set your OpenAI credential and preferred model.
5) Update the Airtable node with your base ID, table ID, and any field mapping adjustments.
6) Turn on the Schedule Trigger to run automatically; adjust the interval if desired.

## Tips
- Start with manual executions to verify data flows end-to-end before enabling the schedule.
- Keep proposal text and scoring rules aligned with your current goals.
