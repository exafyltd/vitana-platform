<!-- plan:begin -->
## Goal
For partner key `lifespin` only, hold reports in a private store and release one approved version to the matched account.
Intake is silent and writes nothing to shared health tables. Release is the only point that notifies.

## Starting point (verified)
- origin/main = ae8548b8, which contains f8b0d187. The branch is cut from main; no dependency on f8b0d187.
- `ingestPartnerResult` (services/gateway/src/services/partner-health/ingestion.ts:105) writes `lab_reports` (:209),
  `biomarker_results` (:244-248) and notifies (:270). Its callers are the DoctorBox connector
  (services/gateway/src/connectors/health/doctorbox.ts:174) and the staff upload route
  (services/gateway/src/routes/admin-partner-health.ts:437). Neither is changed by this plan.
- Consent: `data_sharing_consents` with `checkDataSharingConsent` / `revokeDataSharingConsent`
  (services/gateway/src/services/partner-health/consent.ts:27-62). Reused, not duplicated.
- AP-0603 consent stub: services/gateway/src/services/automation-handlers/health-wellness.ts:32-35.

## Routing (answers finding F3)
- Lifespin reports are NOT partner orders. No `partner_registry` row and no `partner_health_test_orders` row is created.
- Entry point: a new staff-only route `POST /api/v1/admin/lifespin/intake`. Its guard is a NEW file-local copy of the
  logic in admin-partner-health.ts:81, which is not exported. The existing file is not edited (round-2 note).
  that calls `intakeLifespinReport()` in `services/gateway/src/services/lifespin-release/intake.ts`.
- The existing DoctorBox connector and the admin partner-health upload route are not modified, so the existing path
  is not forked. A CI check asserts that no file other than the new route calls `intakeLifespinReport`.

## Design
1. Intake: `intakeLifespinReport()` writes one `lifespin_report_drafts` row (status `intake_held`, tenant_id set) and
   stores the PDF bytes through a private storage adapter. It writes no row to partner_health_results, lab_reports,
   biomarker_results, partner_health_result_inbox, and emits no OASIS event and no notification.
2. Match and check (staff): `lifespin_report_checks` records the second-person confirmation of match AND version.
   The four-eyes rule (checker_id <> reviewer_id) is enforced in the application function `releaseVersion()`,
   which reads both rows, not by a cross-table SQL constraint (finding F7). T9 tests this at the application layer.
3. Clinical approval: `lifespin_report_versions` status `pending_review` -> `approved` with approver_id, approved_at,
   expires_at. Approving a new version marks the previous approved version `superseded` in the same transaction.
4. Consent and permission: reuse `data_sharing_consents` with resource_type `lifespin_report`, scope `release`
   (finding F1). Required changes, both in this PR (finding F8):
   - code: widen `DataSharingResourceType` (consent.ts:17) to add `'lifespin_report'`, `DataSharingScope` (consent.ts:18)
     to add `'release'`, and `DataSharingGrantedVia` (consent.ts:19) to add `'study_onboarding'` (the only new grant value; round-2 R2-F1);
   - migration: ALTER the `granted_via` CHECK constraint (migration 20260914090000_vtid_03885_partner_health_test_integration.sql:183)
     to include `'study_onboarding'`. The ALTER lives in a NEW migration file. The applied migration 20260914090000 is NOT edited
     (CI round-1 R1-F2). The constraint name is verified from the applied schema before the DROP is written, not assumed.
   Grant path (responds to CI round-1 R1-F1; PROPOSED, owner to confirm): the consent row is created by
   `grantDataSharingConsent` (consent.ts:52) at the member's study-permission step, the toggle "Ergebnisse privat in MAXINA
   ansehen" in the registration flow, with granted_via `study_onboarding` (a new value). The grant is a member action,
   resource_id is the fixed string `lifespin` (per-member blanket consent; round-2 R2-F2, PROPOSED, owner to confirm; the same
   value is used by the grant path and every check path, enforced by a named constant in consent code),
   not a staff action, and it is recorded before any intake. Revocation is the member's withdrawal.
   `withdrawPermission()` is a thin wrapper around `revokeDataSharingConsent`.
   `checkDataSharingConsent` is the only permission check used on every read.
5. Explicit release: `releaseVersion(tenantId, versionId)` in one transaction:
   - requires an approved, unexpired version, a passed check with a different checker, and an active consent;
   - inserts `lifespin_releases` with unique(version_id); a retry is a no-op and sends nothing;
   - sends ONE notification whose title and body come from the i18n catalog via `tt('notif.lifespin_report_released.title'
     / '.body', locale)`. Intent: a neutral message that a new update is available. It names no report, test or value
     (finding F2). Catalog wording is decided by the catalog, not this plan;
   - emits ONLY `lifespin.report.released` with this contract (CI round-1 R1-F4): vtid = the plan's VTID (filled after
     allocation); type `lifespin.report.released`; source `lifespin-release`; status `success`; message
     "Lifespin report version released."; payload `{tenant_id, report_id, version_id, user_id}`; actor_id = the releasing
     staff identity. The payload carries no report content and no test or partner names.
6. Read path: `getReleasedVersionForUser(tenantId, userId, reportId)`. Every query filters on tenant_id in application
   code, in addition to RLS (finding F6). It returns the current released version only if the user is the matched
   account, the release is the latest for the report, the version is approved and unexpired, and consent is active.
7. Original file: `GET /api/v1/lifespin/reports/:id/original` runs the same read check and returns a signed URL.
   TTL from `LIFESPIN_ORIGINAL_LINK_TTL_SECONDS` (default 300 as a proposal; the code today uses 3600; flagged open).
8. Isolation: draft and released findings are never written to lab_reports, biomarker_results, partner_health_results,
   Vitana Index tables, memory or automations.

## Migration (requires human approval before apply; written in the PR, not applied)
`supabase/migrations/<ts>_vtid_<n>_lifespin_release_gate.sql` (prefix filled after VTID): tables `lifespin_report_drafts`,
`lifespin_report_checks`, `lifespin_report_versions`, `lifespin_releases`. RLS enabled, deny-by-default, service-role
writes, tenant_id on every row, snake_case. No new permission table. Partner registry unchanged.
DATABASE_SCHEMA.md updated in the same PR.

## Tests (gateway Jest, new `fake-lifespin-platform.ts` following services/gateway/test/support-pipeline/fake-platform.ts;
this harness must be built, it does not exist yet (finding F4))
T1 intake private and silent: row counts in lab_reports, biomarker_results, partner_health_results and
   partner_health_result_inbox are asserted unchanged after intake (CI round-1 R1-F5); no notification; no OASIS event.
T2 only the matched account sees the current released version.
T3 a wrong account sees nothing.
T4 release retry sends no second notification (one lifespin_releases row, one notification).
T5 correction supersedes the prior version; the old version is not readable after the new release.
T6 withdrawal blocks subsequent reads, including the original-file route.
T7 negative: `health_test.result_ready` and `health_test.result_quarantined` are never emitted for lifespin.
T8 negative readers, enumerated: get_lab_results (health-depth-tools.ts:573), tool_log_biomarker (health-depth-tools.ts ~409),
   partner-health-test-tools.ts, /api/v1/patient/health-results, health index computation, AP-0601 through AP-0608 handlers
   (health-wellness.ts, health-wellness-repository.ts). Each returns nothing for lifespin drafts or releases (finding F5).
   Plus a structural test: a grep-based check that no existing reader references the lifespin_* tables.
T9 four-eyes: approver cannot be the checker (application layer, positive and negative).
T10 expired version is not readable.

## Acceptance
T1–T10 pass in gateway CI. No production change. Migration not applied.

## Risks
- The new fake harness may not reproduce RLS; a SQL test under supabase/tests is added if CI supports it, otherwise flagged.
- Notification delivery is simulated in tests (no push provider).
- The storage adapter is in-memory in CI; the real private bucket is a configuration step after approval.

## Open (not decided here)
Electronic signing of approval, optional questionnaire, original-link lifetime (5 vs 60 min), earlier-version visibility,
chat-history retention after withdrawal, the neutral-notification mandatory status.
<!-- plan:end -->


## Planner responses (round 1, outside the plan markers)
- F1 [major] ACCEPTED: reuse data_sharing_consents (resource_type lifespin_report, scope release). lifespin_permissions removed.
- F2 [major] ACCEPTED: notification text via tt() catalog keys; the plan states intent only.
- F3 [major] ACCEPTED: routing specified. Staff-only route POST /api/v1/admin/lifespin/intake; no partner_registry or order rows; existing callers at doctorbox.ts:174 and admin-partner-health.ts:437 are untouched.
- F4 [minor] ACCEPTED: new fake-lifespin-platform.ts to be built; the plan says so.
- F5 [minor] ACCEPTED: T8 enumerates tool_log_biomarker and AP-0601..0608; structural grep test added.
- F6 [minor] ACCEPTED: tenant_id filter in application code on every read.
- F7 [minor] ACCEPTED: four-eyes enforced in releaseVersion(); T9 tests it at the application layer.
- Q1 (why not data_sharing_consents): answered by F1 acceptance; no separate permission table.
- Q2 (entry point): the staff-only route above.
- Q3 (checker vs reviewer across tables): application-level in releaseVersion(); no cross-table trigger.

## Planner responses (round 2, outside the plan markers)
- F8 [major] ACCEPTED: TypeScript widening of DataSharingResourceType, DataSharingScope and DataSharingGrantedVia, and an ALTER of the granted_via CHECK in the same migration. Grant value `'study_onboarding'`; `'staff_release'` was dropped (round-2 R2-F1).
- Round-2 note on requirePartnerHealthAccess: not exported. The new route gets its own guard with the same logic; admin-partner-health.ts stays untouched.
