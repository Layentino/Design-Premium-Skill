# Verification and acceptance checklist

Verification is evidence-driven. Check only supported and available platforms, report failures and gaps. Do not execute commands that deploy, make purchases, publish user data, or modify unrelated project state.

## Baseline (before edits)

- Inspect existing working-tree changes and isolate intended edits.
- Record relevant source symbols and configured motion parameters.
- If available, capture a short local recording on a development device/emulator or safe preview; redact sensitive information. Record platform/OS, device/viewport, theme and reduced-motion setting.
- Identify existing failing tests so they are not incorrectly attributed to new changes.
- Agree with the user on proposed result and scope before implementation.

## Functional and visual matrix

| Area | Acceptance check |
| --- | --- |
| Easing | Enters naturally; exits correctly; final position and semantics match original |
| Stagger | Relevant visible items appear in order; delay is bounded; no repeated flashing during updates; no obscured content |
| Press | Feedback begins on press; releases/cancels correctly; action fires once; unchanged touch target |
| Duration | Configured/observed timings match the accepted spec; no artificial wait before useful input or state update |
| Origin | Opens from actual trigger; appropriate placement at corners; correct dismissal/focus; no clipping |
| Toggle/selection | Visual and accessible state match real values; rapid changes and failed async updates remain correct |
| Navigation | Back, swipe, interruption and route transitions preserve existing behavior |
| Data/rendering | Loading, empty, error, filtered, long and virtualized lists remain usable |
| Accessibility | Reduced Motion respected; focus/keyboard/screen reader semantics retained; feedback is not motion-only |
| Layout | Light/dark, narrow/wide, RTL, keyboard, orientation and safe areas as applicable |
| Performance | No obvious hitch, repeat render loop or leaked resources; measure with available profiler if meaningful |

## Evidence and tests

- Run project-provided lint/type-check, relevant unit/component/UI tests and safe development build where available. Check project scripts before executing them. Avoid installing or changing dependencies without approval.
- Test real interactions on available runtime. For touch: tap, rapid tap, press-and-hold, drag away/cancel, back/close mid-animation. For toggles: off/on/off and failed/async changes. For anchored overlays: edge alignment, scrolling, keyboard and orientation.
- Compare before/after at equivalent viewport, input and state. To verify timing from recordings, note frame rate, approximate measurement error and that configured duration differs from observed settle time. Do not claim exact frame rate or smoothness from screenshots alone.
- If no runtime is available, use source review and available static tests, clearly label runtime and on-device performance UNVERIFIED and provide steps for the user to test.
- On a reported defect, fix only within approved spec. A material change in behavior, dependency, scope or parameter requires a revised approval.
- Verify the diff contains only approved changes. Explain any intentional deviation. Preserve user edits and provide a targeted rollback plan.

## Acceptance

Ask about every implemented proposal individually (or numbered list with distinct choices). Accept, revise, or revert. If revision is requested, ask approval for the revised specification before editing. Record the decision and do not report accepted until the user confirms. For rejected results, roll back only the skill's affected changes on request and rerun the relevant checks.
