# Startup Pitch Arena

An n8n workflow where AI judges score startup pitches.

![Workflow in n8n after a successful test run](workflow.png)

## How it works
1. A team submits its pitch through a form.
2. Three AI agents (Investor, Tech Lead, Growth) score it and vote.
3. The result is Funded, Acquired or No Deal.
4. The pitch is added to a rankings table and page.
5. The result is shown on screen.

## Built with
n8n, Google Gemini, n8n Data Tables

## Setup
1. Import `Startup Pitch Arena.json` into n8n.
2. Add your Google Gemini API key to the 4 Gemini model nodes.
3. Save and activate the workflow.

The rankings page is at `/webhook/pitch-rankings`.
