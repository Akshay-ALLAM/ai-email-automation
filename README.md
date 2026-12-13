# AI Email Automation

An AI-powered inbox triage workflow built with **n8n, Gmail, Google Gemini, Structured Output Parser, Switch routing, and Airtable**.

The workflow reads Gmail messages, normalizes the email content, asks an AI agent to classify and summarize the message, then routes the result into the right business action: draft a reply, create a structured Airtable record, or label the message for follow-up.

> This is a portfolio automation demo. Screenshots and sample records are redacted or fabricated, and the workflow export is scrubbed for public GitHub use.

---

## Demo

Narrated walkthrough (AI voice): [English](demo/walkthrough-en.mp4) | [Français, voix IA](demo/walkthrough-fr.mp4)

![AI email automation demo](demo/email-automation-demo.gif)

The demo shows the n8n workflow executing from Gmail message intake through AI classification and action routing.

### Output Example

![Gmail draft response](screenshots/gmail-draft-response-redacted.png)

The output example shows the workflow creating a professional Gmail draft response for human review.

---

## Problem

Busy inboxes contain mixed messages: interview requests, customer issues, sales questions, billing messages, internal notes, and low-priority items. Handling everything manually creates delay, missed follow-ups, and inconsistent tracking.

---

## Solution

This automation creates a lightweight AI email operations layer:

1. Pull messages from Gmail.
2. Normalize the email fields into a predictable format.
3. Ask an AI agent to classify the email and recommend the next action.
4. Parse the AI output into structured JSON fields.
5. Route the message through a Switch node.
6. Create a Gmail draft, Airtable record, or Gmail label based on the result.

---

## Use Case

The workflow can support teams that receive important messages through a shared inbox and need a faster first review before a human responds.

Example use cases include recruitment follow-ups, customer support requests, sales inquiries, partnership messages, billing questions, and internal task reminders.

---

## Who This Works For

| Team | Why It Fits |
| --- | --- |
| Recruiters and hiring teams | Interview confirmations and candidate replies can be drafted and tracked quickly. |
| Customer support teams | Support emails can be summarized, prioritized, and routed before an agent reviews them. |
| Sales teams | New inquiries can be identified and stored in a structured follow-up table. |
| Small businesses | Owners can reduce manual inbox checking while keeping human approval before sending replies. |
| Operations teams | Messages that require action can become trackable records instead of staying buried in email. |

The workflow is useful when a team wants AI assistance for triage and drafting, but still wants control before any message is actually sent.

---

## Workflow Export

Full public-safe n8n export:

- [workflow.json](workflow.json)

The workflow file keeps the real node structure and routing logic, but private credential IDs, Airtable IDs, Gmail label IDs, webhook IDs, and instance IDs are replaced with `YOUR_*` placeholders.

---

## Workflow Overview

![Public-safe architecture diagram](screenshots/public-safe-architecture.svg)

```text
Manual Trigger
      |
      v
Get many Gmail messages
      |
      v
Normalize Email
      |
      v
AI Agent
Google Gemini + Structured Output Parser
      |
      v
Switch
      |
      |-- needs_reply = true -> Create Gmail draft
      |-- needs_task = true  -> Create Airtable record
      |-- fallback/review    -> Add label to Gmail message
```

---

## Evidence

### Gmail AI Review Label

![Gmail AI review label](screenshots/gmail-ai-review-label-redacted.png)

### Airtable Output

![Airtable output](screenshots/airtable-output-redacted.png)

### Static Workflow Canvas

![Static n8n workflow canvas](screenshots/workflow-overview.png)

---

## Workflow Logic

| Step | Node | Purpose |
| --- | --- | --- |
| 1 | Manual Trigger | Starts the workflow for testing |
| 2 | Get many messages | Pulls Gmail messages for review |
| 3 | Normalize Email | Maps raw Gmail fields into clean workflow fields |
| 4 | AI Agent | Classifies category, priority, summary, reply need, task need, and action |
| 5 | Structured Output Parser | Forces AI output into reliable JSON fields |
| 6 | Switch | Routes based on `needs_reply` and `needs_task` |
| 7 | Create a draft | Creates a Gmail draft when a reply is needed |
| 8 | Create a record | Stores the structured result in Airtable |
| 9 | Add label to message | Marks Gmail messages for review/follow-up |

---

## Important Design Decision

The workflow creates a Gmail draft instead of automatically sending the email.

This keeps a human review step in the process, which is safer for recruitment, customer communication, billing questions, and any sensitive business message.

---

## Example Request

```json
{
  "from": "sample.sender@example.com",
  "subject": "Interview schedule confirmation",
  "body": "Tomorrow you have an interview at 10:00 AM. Please confirm your availability."
}
```

## Example AI Output

```json
{
  "category": "Recruitment",
  "priority": "Medium",
  "summary": "The sender is asking to confirm availability for an interview scheduled at 10:00 AM.",
  "needs_reply": true,
  "needs_task": true,
  "recommended_action": "Create a reply draft and track the interview follow-up.",
  "reply_text": "Hello, thank you for reaching out. I confirm that 10:00 AM works well for me."
}
```

---

## Sample Data

Sample files are included to show the expected structure without exposing real inbox data.

- [Sample incoming email](sample-data/sample-email-input.json)
- [Sample AI output](sample-data/sample-ai-output.json)
- [Sample Airtable record](sample-data/sample-airtable-record.csv)

All sample names, emails, and message details are fabricated.

---

## Tech Stack

| Area | Tool |
| --- | --- |
| Automation | n8n |
| Inbox | Gmail |
| AI model | Google Gemini Chat Model |
| AI logic | n8n AI Agent |
| Reliability | Structured Output Parser |
| Routing | Switch node |
| Database | Airtable |

---

## Repository Structure

```text
ai-email-automation/
|-- README.md
|-- LICENSE
|-- workflow.json
|-- demo/
|   `-- email-automation-demo.gif
|-- docs/
|   |-- SECURITY.md
|   `-- SETUP.md
|-- sample-data/
|   |-- sample-ai-output.json
|   |-- sample-airtable-record.csv
|   `-- sample-email-input.json
`-- screenshots/
    |-- airtable-output-redacted.png
    |-- gmail-ai-review-label-redacted.png
    |-- gmail-draft-response-redacted.png
    |-- public-safe-architecture.svg
    `-- workflow-overview.png
```

---

## Privacy & Security

This public repository is sanitized.

- Real Gmail addresses are redacted from screenshots.
- Private inbox/account details are blurred.
- Airtable name and email values are redacted.
- No API keys, OAuth tokens, cookies, or credentials are included.
- No live webhook URL is included.
- The workflow export is scrubbed with `YOUR_*` placeholders for private IDs and credentials.

After importing or rebuilding the workflow, credentials should be configured privately inside n8n.

See [SECURITY.md](docs/SECURITY.md) for the public-safety checklist.

---

## Setup

To rebuild or import this workflow, configure these inside n8n:

- Gmail OAuth credential
- Airtable credential
- Google Gemini credential
- Gmail label such as `AI review`
- Airtable base/table for email leads and tasks

Full setup notes are available in [SETUP.md](docs/SETUP.md).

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

## Limitations

- This is a portfolio demo, not a complete production inbox system.
- The public export uses placeholders and must be connected to private credentials in n8n.
- The sample data is fabricated.
- The workflow drafts replies for review instead of sending them automatically.
- It does not include escalation approval, audit logging, or production monitoring.

---

## Future Improvements

- Add SLA rules for urgent or critical emails.
- Add calendar task creation for interview or meeting requests.
- Add human approval status before final reply sending.
- Add multilingual email reply drafting.
- Add dashboard reporting for category and priority trends.

---

## Author

Built by Akshay Allam as an AI automation portfolio project.

## License

MIT License.
