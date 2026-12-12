# Drive inventory workflow — implementation plan

## Goal
Build a read-only first pass over the owner's Drive library. Do not download, rename, move, delete, or publish videos during inventory.

## Proposed sequence
1. Authenticate the dedicated Google account through OAuth in the chosen host/n8n credential store. Request the narrowest Drive read-only scope available.
2. List video files in a chosen Drive folder, following pagination.
3. Record file ID, name, MIME type, size, modified time, and web view link in a publication ledger.
4. Use Drive file ID as the primary duplicate key. Where practical, compute a content checksum only after an authorized download; never assume equal filenames mean equal content.
5. Mark records as `DISCOVERED`, `DUPLICATE_REVIEW`, `READY_FOR_METADATA`, or `ERROR`.
6. Generate title/description/tag drafts only after a human has previewed the video or supplied accurate content notes. Never infer a video's contents from its filename alone.
7. Require human approval before any YouTube upload. First test must be private or unlisted.
8. Store the returned YouTube video ID and status in the ledger so retries cannot create duplicate uploads.

## Initial test acceptance criteria
- Only one manually selected file is processed.
- No Drive file is modified.
- No public upload occurs.
- Errors are logged without exposing credentials.
- A retry of the same file does not create a second upload.

## Scheduling note
The intended target is 6:00 PM US Eastern time. Use the IANA zone `America/New_York`, not a fixed UTC offset, so daylight-saving transitions are handled. Convert to India time at display time; do not hard-code 4:30 AM year-round.

## Not yet configured
Drive OAuth, n8n, database, hosting, AI provider, YouTube OAuth, notifications, and scheduler.
