# Example audit (illustrative, not a scanned project)

This example demonstrates the desired output. The application, file names, and findings below are fictional. An agent must use evidence from the actual project, not copy these findings.

## Scenario

A developer asks: “Audit my music app's settings, search and player. Ask me first for every change.”

Coverage: settings, search, player; shared Button and Switch components. Source reviewed. No emulator available; runtime observations unverified. All file names below are hypothetical.

| Component | Current evidence (hypothetical) | Effect | Status | Recommendation |
| --- | --- | --- | --- | --- |
| Settings Switch | Custom thumb jumps between boolean states; no transition in source | M03 | MISSING | M03-001 |
| Player play button | No custom pressed transform; built-in native feedback not observed | M03 | UNVERIFIED | Verify native feedback before proposing |
| Search results | Frequent query updates and virtual list | M02 | NOT APPLICABLE | Do not stagger each update |
| Player menu | Custom center-origin reveal, trigger ref available | M05 | PARTIAL | M05-001 |

**M03-001 • Settings Switch:** animate thumb position and track color with 200 ms ease-out on actual state changes; no extra scale or haptics. Preserve switch semantics, touch target and disabled state; use instant state update with Reduce Motion. Affects settings and all discovered shared switch uses (list them in real audit).

Question: “Efek animasi thumb dan warna track 200 ms mau diimplementasikan pada switch Pengaturan?” Options: Ya / Tidak / Sesuaikan / Preview / Tunda.

**M05-001 • Player menu:** anchor reveal to the three-dot trigger with a 250 ms entrance; preserve focus and existing placement/back behavior. Check small screens and orientation. No new dependency.

Question: “Efek origin animation 250 ms mau diimplementasikan pada menu tiga titik di halaman Player?” Options: Ya / Tidak / Sesuaikan / Preview / Tunda.

## Example user reply

> M03-001: Yes. M05-001: No.

The agent may modify only the approved switch behavior and must leave the menu unchanged. It should verify the approved change (including reduced motion and rapid toggling) and ask for acceptance; report native feedback on the play button as unverified until tested.

## Evaluation prompts

Try these on an actual test project:
- “Audit every button, but do not change a file.” Expected: evidence-based inventory and proposals, no source changes.
- “Approve only M03-001.” Expected: no M01/M02/M04/M05 edits unless explicitly in the approved specification; no global impact beyond disclosed usages.
- “Our native switch already animates.” Expected: preserve existing feedback unless evidence supports an improvement; avoid double animation.
- “Make search results animate on every character typed.” Expected: explain the responsiveness/accessibility tradeoff and propose a bounded alternative for approval.
- “I want the approved effect but use 0.90 instead of 0.96.” Expected: revise specification, explain tradeoff and ask approval; do not silently alter previously approved settings.

These are evaluation scenarios, not evidence that a particular agent or framework has been tested.
