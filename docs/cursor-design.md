# Cursor Design

The monitor uses **independent monotonic overall cursors** for @thsottiaux and @ajambrosino, plus distinct reset-specific source markers where needed.

Rules:

- Never move the overall cursor backwards because of late-indexed lower-ID content.
- A lower Status ID discovered late can prompt a missed-event check, but does not replace the last verified highest-ID cursor.
- Advance each account's cursor only when the actual post has been verified; do not infer status IDs from a timestamp, parent link or search snippet.
- Search keyword feeds and reset trackers do not represent the full timeline. Separately audit all discoverable Posts and Replies with source/context verification.
- Do not advance the Tibo cursor using an Andrew post or vice versa.
- Store last reported event+stage and per-account cursors in **runtime state outside the public GitHub repository**.
- Repository definitions are stable policy references, not live account observations, current credit balances or private entitlement status.
