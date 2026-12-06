# Customer Feedback Analyst

An n8n workflow that takes customer feedback, analyzes it with an LLM, and emails a summary.

![Workflow](workflow.png)

## What it does
- Takes in customer feedback (add your source: form, sheet, webhook)
- LLM analyzes themes and sentiment
- Emails a summary (Gmail)

## How it works
Trigger → Feedback input → LLM analysis → Summary → Email

## Tech stack
- n8n
- LLM (add the model you used)
- Gmail

## Setup
1. Import `workflow.json` into n8n.
2. Add your own credentials for the LLM and Gmail nodes.
3. Activate the workflow and run it.
