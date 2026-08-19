# AI Email Automation

Portfolio project showing how an email inbox can be connected to AI review, structured tracking, and follow-up actions.

This workflow reads Gmail messages from an `AI review` label, normalizes the email content, uses an AI agent to classify the message, and then routes the result into the right business action: draft a reply, create an Airtable record, create a task, or label the message for review.

---

## Problem

Busy inboxes often contain messages that need different actions: some need a reply, some need a task, some need tracking in a table, and some can be stored for later review. Doing this manually creates delay, missed follow-ups, and inconsistent records.

---

## Solution

The automation creates a simple AI-assisted email operations layer:

1. Pull messages from Gmail.
2. Normalize the email fields into a predictable format.
3. Ask an AI agent to classify the email and recommend the next action.
4. Parse the AI output into structured fields.
5. Route the message through a switch node.
6. Create a Gmail draft, Airtable record, task, or Gmail label based on the result.

---

## Workflow Overview

![n8n workflow overview](assets/workflow-overview.png)

---

## Architecture

```text
Gmail label: AI review
      |
      v
n8n manual/workflow trigger
      |
      v
Get many Gmail messages
      |
      v
Normalize email
      |
      v
AI Agent
Gemini model + memory + structured output parser
      |
      v
Switch by recommended action
      |
      |-- Reply needed -> Create Gmail draft
      |-- Store lead/task -> Create Airtable record
      |-- Task needed -> Create action/task record
      |-- Review later -> Add label to Gmail message
```

---

## Screenshots

### Gmail Draft Created

![Gmail draft response](assets/gmail-draft-response-redacted.png)

### Gmail AI Review Label

![Gmail AI review label](assets/gmail-ai-review-label-redacted.png)

### Airtable Output

![Airtable output](assets/airtable-output-redacted.png)

---

## Tech Stack

- n8n
- Gmail
- Google Gemini Chat Model
- AI Agent
- Structured Output Parser
- Airtable
- Conditional routing with Switch node

---

## Sample Data

Sample files are included to show the expected structure without exposing real inbox data.

- [Sample incoming email](sample-data/sample-email-input.json)
- [Sample AI output](sample-data/sample-ai-output.json)
- [Sample Airtable record](sample-data/sample-airtable-record.csv)

All sample names, emails, and message details are fabricated.

---

## Privacy & Security

This public repository is sanitized.

- Real Gmail addresses are redacted from screenshots.
- Private inbox/account details are blurred.
- Airtable name and email values are redacted.
- No API keys, OAuth tokens, cookies, or credentials are included.
- No live webhook URL is included.
- The workflow file is a public-safe outline, not a credentialed n8n export.

After importing or rebuilding the workflow, credentials should be configured privately inside n8n.

---

## What This Project Demonstrates

- Gmail-based inbox automation
- AI email classification and summarization
- Structured AI output parsing
- Conditional routing with business logic
- Draft reply generation
- Airtable record creation
- Task and follow-up workflow thinking
- Public documentation and credential hygiene

---

## Setup Notes

To rebuild this workflow, configure these inside n8n:

- Gmail OAuth credential
- Airtable credential
- Google Gemini credential
- Gmail label such as `AI review`
- Airtable base/table for email leads and tasks

The public files use sample data and redacted screenshots only.

---

## Author

Built by Akshay Allam as an AI automation portfolio project.
