# Security policy

## Reporting a vulnerability

Please do not publish vulnerability details, proof-of-concept exploits, credentials, or personal data in public issues or pull requests.

Use the affected repository's **Security → Report a vulnerability** option if private vulnerability reporting is enabled. If it is unavailable, open an issue requesting a private reporting channel without including any sensitive details.

Include the affected repository and version, a concise description, impact, and safe reproduction steps using test data in your private report. Avoid accessing third-party systems or real user data without permission.

## Supported versions

Check each project's release notes and security policy for supported versions. Experiments and examples are not production-ready unless explicitly documented otherwise.

## Secure development

- Never commit API keys, access tokens, passwords, private data, or production configuration.
- Use scoped permissions, separate test accounts, and environment variables.
- Require explicit human approval for actions involving external systems, sensitive data, or spending.
- Prefer pinned dependencies and review changes before merging.
- Test using synthetic or authorized data and document limitations.
- Rotate any accidentally exposed secret immediately; deleting a commit alone is not sufficient.

Repository-specific policies take precedence where they provide more precise reporting or support instructions.
