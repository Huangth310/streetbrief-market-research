# Security Policy

## Report a vulnerability

Please do not publish credentials or exploitable details in a public issue.
Use GitHub private vulnerability reporting for this repository.

If private reporting is unavailable, contact the repository owner through the
contact information on their GitHub profile.

## Credential handling

- Keep API keys in local environment files or deployment secrets.
- Never expose `AMAP_WEB_SERVICE_KEY`, `LLM_API_KEY`, or `SEARCH_API_KEY` in a
  `VITE_` variable.
- Never commit `.env.local`.
- Revoke and replace any credential that appears in a screenshot, recording,
  log, issue, or commit.

## Supported version

Security fixes are applied to the latest commit on `main`.
