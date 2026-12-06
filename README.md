# Customer Feedback Analyst

An n8n workflow that runs on a schedule, reads customer feedback from Google Sheets, analyzes it with an AI agent, and emails a summary.

## What it does
- Runs automatically on a schedule (Schedule Trigger)
- AI agent reads customer feedback rows from Google Sheets
- Identifies key themes, sentiment, and recurring issues
- Emails the summary via Gmail

## How it works
Schedule Trigger → AI Agent (OpenAI) → Google Sheets (read feedback) → Gmail (send summary)

The agent decides when to call each tool: it fetches the feedback from Sheets first, analyzes it, then sends the summary through Gmail.

## Tech stack
- n8n (workflow orchestration)
- OpenAI Chat Model (LLM)
- Google Sheets (feedback source)
- Gmail (summary delivery)

## Setup
1. Import `workflow.json` into n8n (Workflows → Import from file).
2. Add your own credentials for OpenAI, Google Sheets, and Gmail.
3. In the Google Sheets node, select your feedback sheet.
4. In the Gmail node, set the recipient email.
5. Set the schedule (e.g. daily or weekly) and activate the workflow.

## Example output
<img width="1604" height="835" alt="image" src="https://github.com/user-attachments/assets/3ea1a2c2-ed8e-4a9f-b2d2-dce74f9f2a7a" />
