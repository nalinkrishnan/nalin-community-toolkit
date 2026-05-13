# Security Policy

This is a public repository. All content is visible to everyone.

## Rules for contributors

1. **Never commit secrets.** No API keys, tokens, passwords, credentials, or .env files. The .gitignore blocks common patterns, but don't rely on it alone.
2. **No internal URLs.** No references to internal dashboards, staging environments, or private endpoints.
3. **No customer data.** No real customer names, email addresses, deal sizes, or company-specific details in examples. Use obviously fake placeholders if examples are needed.
4. **No internal architecture.** Skills should describe what they do, not expose internal system design, webhook URLs, or infrastructure details.
5. **Review before pushing.** Every commit to this repo should be checked for accidental secret or data exposure.

## Reporting

If you find a secret or sensitive data that was accidentally committed, contact the repo owner immediately.
