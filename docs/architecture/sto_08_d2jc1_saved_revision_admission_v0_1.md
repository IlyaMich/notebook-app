# STO-08 D2J-C1: saved-revision admission, not activation

Base: D2J-B squash `36a2e77cfe49240592544bc273a18335d63915c3`. Issue #31 stays open.

- Future UI must explicitly request a confirmed saved note revision through `prepareNewForSavedRevision`. Legacy internal preparation remains available for existing diagnostic callers; it is not a UI contract.
- Reject negative expected revisions before admission. Compare the exact expected revision inside `ExportSourceSnapshotReader.captureInTransaction`, under the existing lease and owning hold-admission Room transaction. A mismatch returns `SAVED_REVISION_MISMATCH` before operation, hold, source binding or private stage creation. Do not retry with a newer revision automatically.
- Existing note eligibility, canonical validation, resource limits, immutable source binding, asset pinning and journal behavior remain in force. No schema or migration change. A matching revision is necessary, not a complete export or an ownership certificate. Metadata-only changes need their own policy review where relevant; the note revision is a document-content boundary.
- Four isolated Room coordinator tests cover matching revision with an image, stale revision, future revision and negative input. The rejected cases assert empty operation/hold/binding/attempt/readback tables and no stage or archive directory in the synthetic fixture. Existing 11 tests remain.
- One production-navigation regression using injected repositories waits for the real editor's saved state, then asserts the history action/dialog are absent and the isolated database has no export operation. This verifies visible isolation behavior, not an exhaustive production database access audit.

Before UI activation: require saved state, no pending commands, matching rendered/committed revision, no conflicting gesture/preview work, explicit user consent, one-shot lifecycle correlation, reviewed production quotas and a policy for retained pins/private files after cancellation, process death and failure. Do not use history-reader bounds as writer limits. A precheck outside the Room transaction cannot replace the transactional revision guard.

No new production caller, picker, URI reuse, provider write, automatic retry, release, deletion, VERIFIED or GC. No new indefinite holds in production. Runtime target: 15 coordinator + 4 navigation + 8 history reader + 6 dialog tests = 33 per API (26/37); exact-head CI and compile receipts before merge.
