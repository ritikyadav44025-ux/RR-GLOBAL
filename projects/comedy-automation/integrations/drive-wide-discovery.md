# Drive-wide video discovery — implementation plan

## User library layout
The owner reports that the approximately 2,000 comedy videos are spread across multiple locations in Google Drive, not in one known folder. Do not require the owner to reorganize or move files.

## Discovery scope
After the owner connects Google OAuth, ask them to choose the intended scope:
- My Drive only (recommended first scan), or
- My Drive plus any Shared Drives they explicitly select.

Do not silently scan unrelated shared drives or other accounts. Drive API access is limited to items the connected account can access.

## Recursive inventory
1. Start at the My Drive root.
2. Enumerate folders and files using Drive API pagination.
3. Traverse folders recursively while tracking visited folder IDs to avoid loops/repeated traversal.
4. Collect only supported video MIME types; include shortcuts only after resolving the target and checking permissions.
5. For every video, record file ID, name, MIME type, size, modified time, parent folder IDs, and web view link.
6. Handle trashed files separately and exclude them by default.
7. Use a persistent ledger with drive_file_id as the idempotent primary key. Repeated scans update existing records instead of creating duplicates.
8. Record scan timestamp, page/token failures, inaccessible folders, and partial-scan status. Never report a complete count if any pages/folders failed.
9. Distinguish duplicates from separate files: identical names are not proof. Drive IDs identify objects; optional checksums require a later approved download stage.

## Safe first test
- User selects My Drive scope.
- Scan a small, explicitly selected sample or a single folder first to validate permissions and pagination.
- Do not download or modify files.
- Show the sample inventory for user confirmation before a full scan.

## Privacy and security
- Use read-only Drive OAuth scope.
- Keep tokens only in encrypted n8n/host credentials.
- Never commit credentials, OAuth tokens, or private file listings to GitHub.
- Do not make Drive files public or change sharing permissions.

## Current blocker
No Drive OAuth connection or persistent automation host is configured yet. This document is an implementation plan, not a running scanner.
