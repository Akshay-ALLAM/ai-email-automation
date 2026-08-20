# Security Notes

This repository is sanitized for public GitHub sharing.

## Removed or Redacted

- Gmail OAuth credential IDs
- Google Gemini credential IDs
- Airtable token credential IDs
- Airtable base and table IDs
- Gmail label IDs
- n8n webhook IDs
- n8n instance ID
- Personal email addresses in screenshots
- Private inbox/account details in screenshots

## Before Publishing Future Updates

Run a secret scan before every push:

```bash
gitleaks detect --source . --redact --verbose
```

Do not commit:

- `.env` files
- exported credentials
- API keys
- OAuth tokens
- live webhook URLs
- private Airtable/Gmail IDs

If a real secret is committed, rotate or revoke it first, then clean the repository history.
