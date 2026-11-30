# Sparring round 2 — in_progress

Session: `35bb319b-1661-4cff-949f-eec4ae54d4c2` · plan hash `ab39b0374e5469ba189d8531fb9b449525c3a4a4fb810fbdc7d5bc59b40c1381`

## Summary

Round 2 review. Verified key premises (ingestion lines, consent types, migration CHECK, guard logic, callers). All accepted findings from R1 appear addressed in the revised text. Two new findings identified, one of which is a blocker-level inconsistency in the consent type/constraint changes.

## Findings

### R2-F1 [blocker]

The plan's code-level type widening and DB CHECK constraint alteration are misaligned. The plan says: (a) code: add `'staff_release'` to `DataSharingGrantedVia`; (b) migration: ALTER the CHECK to include `'study_onboarding'`. But the grant path calls `grantDataSharingConsent` with `granted_via: 'study_onboarding'` — a value NOT listed in the TypeScript type widening. Meanwhile `'staff_release'` is added to the TypeScript type but NOT to the DB CHECK. The `grantDataSharingConsent` function (consent.ts:58) is typed `grantedVia: DataSharingGrantedVia`, so calling it with `'study_onboarding'` would be a compile error. And even if it compiled, writing `'staff_release'` to the DB would violate the CHECK constraint. Both the TS type and the DB CHECK must list the same set of valid values.

- `exafyltd/vitana-platform:services/gateway/src/services/partner-health/consent.ts:17` — export type DataSharingResourceType = 'partner_integration';
export type DataSharingScope = 'order_tracking' | 'result_ingestion';
export type DataSharingGrantedVia = 'checkout_flow' | 'settings_connected_apps' | 'portal_admin_backfill';
- `exafyltd/vitana-platform:services/gateway/src/services/partner-health/consent.ts:52` — export async function grantDataSharingConsent(
  sb: SupabaseClient,
  identity: ConsentIdentity,
  resourceType: DataSharingResourceType,
  resourceId: string,
  scope: DataSharingScope,
  grantedVia: DataSharingGrantedVia,
- `exafyltd/vitana-platform:supabase/migrations/20260914090000_vtid_03885_partner_health_test_integration.sql:183` — granted_via TEXT NOT NULL CHECK (granted_via IN ('checkout_flow', 'settings_connected_apps', 'portal_admin_backfill')),

Suggestion: Decide the full set of new `granted_via` values used by this feature and ensure both the TypeScript type AND the DB CHECK constraint include all of them. If the grant path uses `'study_onboarding'`, that value must be in `DataSharingGrantedVia`. If `'staff_release'` is not used by any described path, drop it (or describe the path that uses it). Both additions must appear in the new migration's CHECK constraint ALTER.

### R2-F2 [major]

The plan specifies `resource_type = 'lifespin_report'` and `scope = 'release'` for consent checks but never defines the `resource_id` value that will be passed to `grantDataSharingConsent` and `checkDataSharingConsent`. Both functions require a `resourceId: string` parameter (consent.ts:56), and the unique index `data_sharing_consents_uidx` on `(tenant_id, user_id, resource_type, resource_id, scope)` (migration line 187-188) means the value matters for both correctness and idempotency. Without specifying resource_id, implementors could choose different values in the grant vs check paths, breaking the consent gate.

- `exafyltd/vitana-platform:services/gateway/src/services/partner-health/consent.ts:52` — export async function grantDataSharingConsent(
  sb: SupabaseClient,
  identity: ConsentIdentity,
  resourceType: DataSharingResourceType,
  resourceId: string,
  scope: DataSharingScope,
  grantedVia: DataSharingGrantedVia,
- `exafyltd/vitana-platform:supabase/migrations/20260914090000_vtid_03885_partner_health_test_integration.sql:187` — CREATE UNIQUE INDEX IF NOT EXISTS data_sharing_consents_uidx
    ON public.data_sharing_consents (tenant_id, user_id, resource_type, resource_id, scope);

Suggestion: Specify the resource_id convention for lifespin consent. For example: resource_id = the lifespin_report_drafts.id (per-report consent) or a fixed sentinel like 'lifespin' (blanket consent for all lifespin reports). The choice affects whether consent is per-report or per-user-global, so it has design implications. State it explicitly and ensure both the grant path and every check path use the same value.

## Acknowledgements of earlier responses

- R1-F3: acknowledged — Rationale is sound: exporting the guard would edit the existing file, which is out of scope. Duplication is small, the guard logic is straightforward, and the follow-up to extract a shared module is explicitly tracked.

## Next

Planner: answer every finding above in `sparring/responses-2.md` as one ```json block
`[{"finding_id": "...", "disposition": "accepted|rejected|deferred", "rationale": "...", "deferred_to": "..."}]`,
update `plan.md` (the plan block), commit both and push. That push starts the next round.
