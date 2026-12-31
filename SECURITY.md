# Security Policy

## Security Model

This repository is a written mentorship guide. It has no application, no server,
no dependencies, and it collects no data. It is a personal guide, not an
official OWASP or Google policy.

## Scope

Reports are welcome for:

- **Exposed sensitive data**: credentials, tokens, or personal information
  that should not be public
- **Harmful links**: a link that is broken in a dangerous way, such as one that
  has been hijacked or now leads to malicious content

The following are **not** in scope:

- Vulnerabilities in OWASP Nest or other OWASP projects. Please report those to
  the project concerned
- GitHub infrastructure

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Report vulnerabilities privately using GitHub's built-in security advisory
feature:

1. Go to the **Security** tab of this repository
2. Click **"Report a vulnerability"**
3. Describe the issue, where it is, and its potential impact

I'll respond as soon as possible and work with you on a fix before any public
disclosure.

## Secrets

No passwords, API keys, tokens, or credentials may be committed to this
repository. GitHub secret scanning and push protection are enabled. If a secret
is ever committed, it must be rotated immediately, not just deleted.
