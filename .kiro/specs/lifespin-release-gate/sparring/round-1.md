# Sparring round 1 — in_progress

Session: `35bb319b-1661-4cff-949f-eec4ae54d4c2` · plan hash `8988c4ade64fafaad7fcd786094b00c7d85d817add04dd732d58c4ec029cae74`

## Summary

The plan's key premises about the existing codebase are well-verified and largely accurate. The consent type widening and DB constraint migration are correctly identified. I found one significant gap in the consent grant flow, an ambiguity in the migration approach, and a few other issues worth raising.

## Findings

### R1-F1 [major]

The plan describes using `checkDataSharingConsent` with resource_type `lifespin_report` / scope `release` as the permission gate, and adds `'staff_release'` to `DataSharingGrantedVia`. It describes `withdrawPermission()` as a wrapper around `revokeDataSharingConsent`. However, no consent GRANT path is described anywhere in the plan. Step 5 (release) requires 'an active consent', but the plan never specifies when, how, or by whom `grantDataSharingConsent` is called to create the consent row. Without a grant path, the release will always fail the consent check.

- `exafyltd/vitana-platform:services/gateway/src/services/partner-health/consent.ts:27` — export async function checkDataSharingConsent(...): Promise<boolean> { ... .is('revoked_at', null) ... return !!data; }
- `exafyltd/vitana-platform:services/gateway/src/services/partner-health/consent.ts:52` — export async function grantDataSharingConsent(...)

Suggestion: Add an explicit step or route that describes when and how consent is granted (e.g., is it staff-initiated before release? user-initiated via a settings screen? auto-granted at intake?). The plan must specify the entry point that calls `grantDataSharingConsent` with the new resource_type/scope/granted_via values.

### R1-F2 [major]

The plan says 'ALTER the granted_via CHECK constraint (migration 20260914090000_vtid_03885_partner_health_test_integration.sql:183) to include staff_release. Drop and re-add the constraint in the same migration file.' The phrase 'in the same migration file' is ambiguous — it could be read as editing the already-applied migration 20260914090000. Supabase tracks applied migrations by filename; editing an applied migration causes checksum drift and will not be re-applied. The constraint change MUST be in a NEW migration file, not by editing the existing one.

- `exafyltd/vitana-platform:supabase/migrations/20260914090000_vtid_03885_partner_health_test_integration.sql:183` — granted_via TEXT NOT NULL CHECK (granted_via IN ('checkout_flow', 'settings_connected_apps', 'portal_admin_backfill')),

Suggestion: Clarify that the CHECK constraint alteration (DROP CONSTRAINT + ADD CONSTRAINT with the expanded value list) is in the NEW lifespin migration file, not an edit to the existing 20260914090000 migration. Name the constraint explicitly (e.g. `data_sharing_consents_granted_via_check`) so the DROP is deterministic.

### R1-F3 [minor]

The plan proposes a 'NEW file-local copy of the logic in admin-partner-health.ts:81' (the requirePartnerHealthAccess middleware) because it is not exported. Duplicating auth guard logic creates a maintenance risk — if the original guard is updated (e.g., to fix VTID-05042-style cross-tenant issues), the copy may not be updated.

- `exafyltd/vitana-platform:services/gateway/src/routes/admin-partner-health.ts:81` — async function requirePartnerHealthAccess(req: Request, res: Response, next: NextFunction) { ... if (identity.exafy_admin) { ... } const orgAccess = await resolveOrgHealthAccess(supabase, identity.user_id); ... }

Suggestion: Instead of copying the guard, either: (a) export `requirePartnerHealthAccess` from admin-partner-health.ts (or extract it into a shared middleware module), or (b) extract the core logic (exafy_admin check + resolveOrgHealthAccess) into a utility that both files import. The plan already notes 'The existing file is not edited (round-2 note)' — this should be revisited.

### R1-F4 [minor]

The plan says the release emits ONLY `lifespin.report.released` as an OASIS event, but does not specify the event's full payload schema (vtid, type, source, status, message, payload fields). The existing ingestion path's OASIS events have a well-defined structure (vtid, type, source, status, message, payload with order_id/result_id/partner_key, actor_id). The new event should have the same level of specification.

- `exafyltd/vitana-platform:services/gateway/src/services/partner-health/ingestion.ts:282` — await emitOasisEvent({ vtid: 'VTID-03885', type: 'health_test.result_ready', source: 'partner-health/ingestion', status: 'success', message: `Partner health result ready for order ${order.id}.`, payload: { order_id: order.id, result_id: resultId, partner_key, biomarker_count: biomarkerResultIds.length }, actor_id: order.user_id, });

Suggestion: Specify the OASIS event contract for `lifespin.report.released`: vtid, type, source, status, payload shape (e.g. tenant_id, report_id, version_id, user_id), and actor_id. Add a test assertion on the event payload shape.

### R1-F5 [minor]

Test T8 references 'get_lab_results (health-depth-tools.ts:573)' and 'tool_log_biomarker (health-depth-tools.ts ~409)'. The isolation guarantee depends on lifespin data never being written to `biomarker_results` or `lab_reports`. While T1 asserts 'no row in any shared table', T8 only asserts that existing readers return nothing for lifespin data. The invariant that lifespin intake never writes to shared tables should be directly and explicitly asserted.

- `exafyltd/vitana-platform:services/gateway/src/services/orb-tools/health-depth-tools.ts:573` — export async function tool_get_lab_results(args: OrbToolArgs, id: OrbToolIdentity, sb: SupabaseClient): Promise<OrbToolResult> { ... const { data, error } = await repo.fetchBiomarkerResults(sb, id.user_id, limit, query); ...
- `exafyltd/vitana-platform:services/gateway/src/services/orb-tools/health-depth-tools.ts:405` — const { data: labReport, error: labErr } = await repo.insertLabReport(sb, tenantId, id.user_id, todayIso()); ... const { error: bmErr } = await repo.insertBiomarkerResult(sb, { ... });

Suggestion: In T1, explicitly assert row counts in `lab_reports`, `biomarker_results`, `partner_health_results`, and `partner_health_result_inbox` are unchanged after lifespin intake. This makes the isolation invariant directly testable.

## Next

Planner: answer every finding above in `sparring/responses-1.md` as one ```json block
`[{"finding_id": "...", "disposition": "accepted|rejected|deferred", "rationale": "...", "deferred_to": "..."}]`,
update `plan.md` (the plan block), commit both and push. That push starts the next round.
