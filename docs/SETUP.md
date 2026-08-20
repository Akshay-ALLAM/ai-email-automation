# Setup

This repository contains a public-safe version of the workflow. It is meant for portfolio review and rebuild/import guidance.

## Requirements

- n8n account or self-hosted n8n
- Gmail OAuth credential
- Google Gemini credential
- Airtable personal access token
- Airtable base with a table named `Email Leads & Tasks`

## Import

1. Import `workflow.json` into n8n.
2. Open each credentialed node and connect your private credentials.
3. Replace `YOUR_AIRTABLE_BASE_ID` and `YOUR_AIRTABLE_TABLE_ID`.
4. Replace `YOUR_GMAIL_REVIEW_LABEL_ID` with your real Gmail label ID.
5. Test with safe sample emails before using real inbox messages.

## Airtable Fields

Recommended fields:

- Subject
- Name
- Email
- Category
- Priority
- Summary
- Needs Reply
- Needs Task
- Recommended Action
- Thread ID
- Message ID
- Received At
- Status

Recommended category options:

- Sales
- Support
- Billing
- Internal
- Partnership
- Recruitment
- Legal
- Spam
- Other

Recommended priority options:

- Critical
- High
- Medium
- Low

## Note

This project is a portfolio automation demo. The public workflow intentionally uses placeholders and redacted screenshots.
