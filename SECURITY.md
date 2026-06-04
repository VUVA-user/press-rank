# Security Policy

## Reporting a vulnerability

If you find a security issue, please **do not open a public issue**. Instead,
use GitHub's [private vulnerability reporting](https://github.com/VUVAX/press-rank/security/advisories/new).
We aim to acknowledge reports within 5 business days.

## Handling credentials

PressRank never ships or requests secrets inside the repository.

- **`.env` is git-ignored.** Copy `templates/.env.example` to `.env` locally and
  fill in your own values. Confirm `.env` is ignored before committing:
  ```bash
  git check-ignore .env   # should print: .env
  ```
- **WordPress access** uses an [Application Password](https://wordpress.org/documentation/article/application-passwords/),
  never your account password. Revoke it any time from your WP profile.
- **Generated folders** (`research/`, `drafts/`, `rewrites/`) are git-ignored
  because they may contain client or unpublished content.
- The plugin will **never** print the contents of `.env` or credential files to
  the chat or to logs.

## Scope

PressRank produces text and metadata. It does not execute remote code. The only
network actions are optional, user-configured API calls (WordPress, DataForSEO,
Google APIs) made with credentials you supply locally.
