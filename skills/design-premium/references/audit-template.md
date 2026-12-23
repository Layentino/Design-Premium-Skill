# UI motion audit and approval template

Use the following structure for audits. Do not fabricate paths, measured values, device data or findings. Respond in the user's preferred language. Use a compact table when many similar components exist; keep approval IDs distinct.

## Coverage

- Project / framework and versions:
- Scope requested:
- Revisions/base observed (if available):
- Screens/routes inspected:
- Shared components inspected:
- States/platforms/themes inspected:
- Runtime evidence available (device, OS, recording or preview):
- Source-only areas:
- Excluded or unreachable areas and reason:

## Inventory and findings

| Component ID | Screen/route and component | Source path/symbol | Current behavior and evidence | Effect ID | Status | Proposal ID |
| --- | --- | --- | --- | --- | --- | --- |
| C-001 | Actual discovered surface | Actual path:line/symbol | Source / runtime / unknown | M01–M05 | Status | If actionable |

Statuses:
- MATCH: evidence supports intended effect; no change necessary.
- PARTIAL: a relevant effect exists but has a concrete shortcoming.
- MISSING: evidence shows a relevant effect is absent.
- INCONSISTENT: analogous surfaces have a meaningful inconsistency.
- NOT APPLICABLE: effect does not serve the component; explain why.
- UNVERIFIED: insufficient evidence for a conclusion, such as a native component with runtime unavailable.

Do not classify lack of explicit animation in a native widget as MISSING without checking built-in behavior. Report static and runtime evidence separately. Prefer component/effect pair counts over invented global percentages.

## Individual proposal card

- **ID:** M03-001
- **Effect:** press scale / spring recovery
- **Component and screen:** actual component, route and state
- **File and symbol:** exact location
- **Known shared usages:** all identified screens; list remaining uncertainty
- **Evidence and current behavior:** source excerpt/line or observed preview; mark measurements vs estimates
- **Proposed behavior:** trigger, initial/pressed/final appearance, duration/curve/spring, interruption
- **Accessibility:** reduced-motion behavior, focus/semantics and unchanged hit area
- **Implementation:** existing primitive or dependency; any extra dependency needs separate approval
- **Trade-offs:** UX/performance risks; items intentionally unaffected
- **Validation plan:** reproducible acceptance checks
- **Decision:** PENDING

Question: “Implement [specific effect] on [actual component and location] with these exact parameters?”

Indonesian: “Efek [nama efek] mau diimplementasikan di [komponen/halaman] dengan parameter [parameter]?”

Options:
1. APPROVE / Ya, implementasikan.
2. REJECT / Tidak, pertahankan.
3. ADJUST / Sesuaikan parameter (describe the change).
4. PREVIEW / Tampilkan preview terlebih dahulu (agree on the preview scope).
5. DEFER / Tunda.

## Approval and acceptance ledger

| ID | Approved specification / scope | Decision | Implementation | Acceptance | Evidence |
| --- | --- | --- | --- | --- | --- |
| M03-001 | Exact revision of proposal | PENDING | NOT STARTED | NOT REQUESTED | None |

Decision values: PENDING, APPROVED, REJECTED, NEEDS ADJUSTMENT, PREVIEW REQUESTED, DEFERRED.
Implementation values: NOT STARTED, IMPLEMENTED, FAILED, REVERTED.
Acceptance values: NOT REQUESTED, AWAITING ACCEPTANCE, ACCEPTED, REVISION REQUESTED, REVERT REQUESTED.

Approval is permission to implement an exact proposal, not proof it worked. Report status accurately. If approved scope expands or a dependency or materially different parameter is discovered, return to PENDING for the revised portion and ask again. A previously rejected item stays untouched unless explicitly reconsidered.

## After-implementation card

- ID, screen/component, changed files.
- Before behavior and after behavior.
- Actual parameters used (distinguish measured from configured).
- Validation performed and results, including unverified cases.
- Before/after evidence if available.
- Rollback scope, if requested.
- Ask: “Is this result acceptable, should it be adjusted, or reverted?”

Indonesian: “Efek [efek] di [komponen] sudah diterapkan. Apakah sudah sesuai, perlu disesuaikan, atau dikembalikan?”

## Final report

List coverage and limitations; each finding count; approved/declined/deferred/pending proposal IDs; implemented and accepted IDs separately; files changed; tokens; actual tests, evidence, failures and any remaining risks. If there were no approvals, explicitly note that no project source was modified.
