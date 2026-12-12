# Google Drive inventory — build specification

## Scope for phase 1
Read-only inventory of one owner-selected Drive folder. This phase does not download, rename, move, delete, share, or upload any file. It does not publish to YouTube.

## Required connection
- Connect the dedicated Google account using Google OAuth from the automation host's credential manager.
- Use the narrowest Drive read-only scope supported by the chosen integration.
- Keep client secrets, refresh tokens, and access tokens in the host's encrypted credential store only.
- Never put credentials in this repository, dashboard JavaScript, screenshots, or chat.
- Do not connect until the owner is at the device and can approve the Google consent screen.

## Inventory fields
| Field | Purpose |
|---|---|
| drive_file_id | Stable primary key for a Drive object |
| file_name | Original Drive filename |
| mime_type | Confirm actual file type |
| size_bytes | Storage size |
| modified_time | Drive last-modified timestamp |
| web_view_link | Link for owner review |
| inventory_status | DISCOVERED / DUPLICATE_REVIEW / ERROR |
| duplicate_of | Existing ledger row or Drive ID, if confirmed |
| notes | Human review notes |

## Processing rules
1. Require the owner to select the exact source folder; do not scan the whole account by default.
2. List files with pagination and retain Drive file IDs.
3. Include only supported video MIME types; do not trust filename extensions alone.
4. Treat identical Drive IDs as the same Drive object. Different IDs with the same filename are not automatically duplicates.
5. If a checksum is needed, calculate it only in a later, explicitly approved download/checksum stage.
6. Make inventory writes idempotent: upsert by drive_file_id, never append duplicate rows on retry.
7. Record API errors and retry transient failures with bounded backoff; do not retry permission or authentication failures indefinitely.

## Acceptance test
- One owner-selected test folder only.
- Inventory at most one manually selected video first.
- Confirm the Drive file remains unchanged.
- Confirm a retry updates the same ledger row.
- Confirm no upload or public action is possible in this phase.

## Blockers before execution
A persistent automation host and a Google Drive OAuth connection are not yet configured. The workflow is therefore a specification, not a running integration.
