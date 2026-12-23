# Motion patterns and decision rules

Use these starting values only when the project has no better established motion language. The first five pattern names and headline values are inspired by the referenced motion-design video; additional implementation choices here are recommendations, not measured facts or mandatory standards.

## M01 — Easing

**Goal:** make movement communicate acceleration, deceleration, and destination.

- Prefer an ease-out entrance for a transient overlay or content arriving at rest; an ease-in exit can fit departure, or an established standard curve can be more appropriate.
- Starting option for a web or equivalent cubic-bezier API: `cubic-bezier(0.16, 1, 0.3, 1)`. Do not copy CSS syntax into an incompatible platform. Do not enforce this curve over native system transitions.
- Candidate surfaces: sheet, dialog, toast, drawer, expandable section, navigation.
- Linear may be correct for constant progress, clocks, continuous rotation, a scrubber tied to a gesture, or a truly time-linear value. Do not change these solely because they are linear.
- Coordinate opacity, position and overlay visibility. Keep interaction enabled as appropriate to the actual state.

## M02 — Stagger

**Goal:** reveal a related group in an understandable order.

- Suggested delay: `min(index * 50ms, 200ms)` for the visible entrance batch. Keep the final item reachable; use a shorter interval, smaller batch, or no animation on long lists.
- Optionally combine fade-in with a small translate (start around 4–12 logical pixels) and 200–250 ms ease-out. Match the project's density and direction.
- Candidate surfaces: initial results, playlist, notification list, small card grid, onboarding steps.
- Use stable item keys and animate only a meaningful first reveal or genuinely new items. Do not remount keys to force animation. Avoid replaying on scroll, pagination, selection, theme change or unrelated renders. Virtualized lists should not animate every off-screen row.
- Skip stagger for frequent searches, fast streaming results, screen readers, critical alerts, or when it delays visibility. For live search, prioritize immediacy.

## M03 — Press feedback and spring

**Goal:** immediately acknowledge a deliberate touch.

- Start with visual content scale 1.00 → 0.96 on press, spring back to 1.00 on release/cancel. For press-in, 80–120 ms is a starting point; tune damping, overshoot and settle time on-device. A subtle, well-damped spring is preferable to exaggerated bounce.
- Keep the touch target and outer layout stable; apply transform to a visual wrapper if needed. Avoid nested press handlers accidentally firing parent/child actions.
- Consider smaller-scale range (0.98–1.00), tint, ripple, or existing native feedback if the component is small or already has effective feedback. Do not globally override platform-native interactions.
- States: idle, pressed, released, cancelled, disabled, loading, keyboard focus, selected. Release/cancel returns to idle without duplicate callbacks. Fire the business action only as originally intended, not again after animation.
- For switches, animate the thumb travel and track color in sync with the real boolean state (start 150–250 ms); preserve accessibility toggle semantics and disabled state. A stateful switch must reflect rejected/failed async updates correctly. A scale effect on the entire switch is optional and separately disclosed.
- Haptics and sound are independent features; obtain separate approval.

## M04 — Duration

**Goal:** make state changes feel responsive, not delayed.

| Motion | Candidate range |
| --- | --- |
| Press-in | 80–120 ms |
| Switch / selection feedback | 150–250 ms |
| Checkbox / radio | 150–200 ms |
| Tab / small overlay | 180–250 ms |
| Dialog | 200–300 ms |
| Sheet / route | 250–300 ms |
| Expand / collapse | 200–300 ms |
| Toast entrance/exit | 150–250 ms |

These are starting values. A spring has a settling time, not necessarily a fixed duration. Long distances or complex gesture-controlled transitions may need different timing. Keep progress/loading animations tied to actual states; toast visibility duration and media playback speed are not UI transition durations. Do not cut content-reading time or delay logic just to hit a value.

## M05 — Origin / anchored transitions

**Goal:** establish a clear relationship between action and result.

- Compute the actual trigger rectangle using the same coordinate space as the overlay. Anchor the pivot to the closest appropriate edge/corner. Use mild scale/opacity or a shared transition rather than requiring a dramatic zoom.
- Re-evaluate geometry on layout, scrolling, keyboard and orientation changes. Respect safe areas and screen edges; flip/shift popovers when necessary. Follow reading direction in RTL layouts.
- Candidate surfaces: three-dot menu, filter dropdown, popover, profile menu, FAB expansion. A shared-element mini-player transition is optional only where it suits the current architecture.
- Centered system dialogs, nonanchored alerts, and sheets with prescribed presentation geometry should not be contorted into anchored menus. Do not move a correctly positioned menu just to satisfy this effect.
- Return focus to the trigger on dismissal where appropriate. Keep overlay hit testing, outside-tap dismissal, back behavior, focus order and accessibility unchanged.

## Reduced motion, state and tokens

Reduce or eliminate nonessential scale/translation and stagger when the operating system or app preference requests it; keep state and feedback comprehensible (instant change or subtle opacity/tint if appropriate). Respect existing platform APIs and preferences. In all cases, accessibility state is authoritative, not the animation progress.

If no design tokens exist, propose named equivalents rather than hard-coding per screen. Example conceptual values, not a drop-in config:

```text
motion.pressScale = 0.96
motion.pressInMs = 100
motion.enterMs = 250
motion.exitMs = 200
motion.staggerStepMs = 50
motion.staggerMaxDelayMs = 200
motion.enterCurve = easeOut
motion.pressRecovery = dampedSpring
```

A token change can affect multiple surfaces: enumerate them, inspect existing behavior, and obtain approval for the actual scope.
