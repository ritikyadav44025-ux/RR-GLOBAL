# Comedy Channel Automation (Foundation)

This folder contains the isolated foundation for a new US-focused comedy YouTube channel automation project. It is intentionally kept on the `feature/comedy-automation-foundation` branch; do not merge into `main` without the owner's approval.

## Goals
- Process the owner's existing Google Drive comedy-video library (reported as about 2,000 videos).
- Start with one scheduled upload per day, with a human review gate before publishing.
- Generate draft titles, descriptions, tags and hashtags; never invent claims about a video's contents.
- Detect duplicate files using Drive file IDs and content checksums where available.
- Keep a publication ledger so retries do not upload the same video twice.
- Provide a mobile-friendly status dashboard and weekly performance report.

## Free-first architecture
1. **Control / dashboard:** lightweight mobile-first web UI. A static dashboard can be hosted on a free static site tier; it must not hold OAuth tokens in browser code.
2. **Workflow engine:** n8n Community Edition, self-hosted only after a suitable free host is verified. Free hosts may sleep, have storage limits, or prohibit persistent workloads; do not promise 24/7 execution until tested.
3. **Video source:** Google Drive API using a dedicated Google account connection, read-only access initially.
4. **Metadata:** AI provider selected later after checking current free-tier limits. Keep a manual-edit/review step.
5. **Publishing:** YouTube Data API OAuth for the new channel. Begin with private/unlisted test uploads. Public scheduling only after explicit approval.
6. **State:** SQLite for a small single-instance prototype; PostgreSQL if the chosen host provides persistent storage. Backups are required before production.
7. **Notifications:** Telegram or email can be added after owner chooses a destination.

## Safety and approval rules
- Never request or store Google passwords, one-time codes, client secrets, refresh tokens, or API keys in chat or source control.
- Store secrets only in the hosting provider's encrypted environment variables or n8n credentials.
- Never enable paid cloud resources, paid APIs, or a paid n8n plan without explicit approval.
- Never publish publicly, delete Drive files, or modify the existing RR-GLOBAL main branch without explicit approval.
- Respect YouTube policies, copyright ownership, reused-content rules, and API quotas. The owner must confirm they have rights to upload each video.
- Keep the first run to one manually selected test video.

## Implementation phases
- [ ] Foundation and mobile dashboard specification.
- [ ] Create a separate repository for the comedy project (preferred before production; this folder is only a temporary isolated branch in RR-GLOBAL).
- [ ] Choose and verify a genuinely free hosting option with persistent storage.
- [ ] Build Drive inventory and duplicate detection in read-only mode.
- [ ] Add metadata drafts and human review.
- [ ] Add private/unlisted YouTube test upload.
- [ ] Add schedule, retry protection, and weekly analytics after testing.

## Current status
Planning foundation only. No Google Drive, YouTube, hosting, or n8n account is connected yet. No videos have been uploaded and no paid services have been enabled.
