# Framework implementation guide

First inspect framework, dependency versions, native conventions, existing tokens, and app architecture. Select only the relevant section. These are approaches, not version-pinned or universally executable snippets. Check the official documentation for the installed version before choosing exact APIs. Use existing dependencies; ask before adding any. No interface redesign is implied.

## Flutter

- Curves, implicit animations (such as AnimatedOpacity, AnimatedScale or AnimatedContainer), or existing AnimationController-based transitions can express easing and state changes. Use explicit controllers for overlapping or interruptible sequences when necessary; dispose owned controllers.
- For buttons, consider existing Material/InkWell feedback first. If custom scale is approved, respond to down/up/cancel (and keyboard/semantic activation), retaining the original onTap and stable target.
- Stagger a small visible group with stable keys and intervals/controllers; avoid per-row controllers in huge scrolling lists.
- Native dialogs, routes, menus and sheets already have useful motion. Preserve their semantics, accessibility and gesture behavior. In custom overlays, calculate the anchor in the correct overlay coordinate system, and update when layout changes.
- Respect MediaQuery accessibility settings and the application's own motion preference; remove nonessential motion, not functionality.

## React Native / Expo

- Inspect Pressable and existing Animated/Reanimated usage. Derive pressed and released visuals without duplicating onPress; account for cancel, rapid input and disabled/loading state.
- Use platform-appropriate timing/easing and supported native-driven transform/opacity or existing worklet-based animation. Do not drive unsupported layout properties through a native-only path.
- Use stable list keys and virtualization; plan entrance for visible/new data, not each render.
- For measured anchors, respect native view coordinates, safe areas, keyboard and screen size. Prefer existing navigation and overlay library conventions.
- Follow system Reduce Motion through the project's accessibility integration and respect component semantics.

## iOS — SwiftUI / UIKit

- SwiftUI: use explicit state-driven animations, transitions or a reusable ButtonStyle where appropriate. Scope animations to the changed value to avoid unintentionally animating the entire hierarchy. Spring recovery should feel controlled.
- UIKit: use standard controls, transition coordinators or property animators where needed. Preserve UIControl events, interruptibility, completion handling and native dismissal behavior.
- Prefer native popover/sheet presentation and native navigation. Shared transitions for compact/expanded views require stable identity and careful state handling.
- Respect Reduce Motion (SwiftUI environment / UIKit accessibility APIs). Preserve VoiceOver focus and accessibility traits.

## Android — Jetpack Compose / Views

- Compose: use state-driven transitions, AnimatedVisibility or suitable animate-as-state/spring primitives. Preserve interaction sources, semantics and ripple unless an explicitly approved equivalent is provided.
- Views: reuse StateListAnimator or property animation/transition patterns where suitable; cancel old animators during recycling or detachment. Keep click handling independent of visual animation.
- Use stable keys for lazy lists and animate only meaningful changes. Respect native menus, dialog/sheet behavior and back navigation.
- Follow system animation scale/accessibility preferences and existing reduced-motion support. Ensure the final state still updates when animation is disabled.

## Web / PWA — CSS, React, Vue, Svelte, other

- Prefer existing CSS transition/animation or established motion library; animate transform and opacity for simple cases without promising GPU acceleration. Use explicit property lists, not transition: all.
- For standard buttons, keep semantic button elements and use :active or controlled pointer state as appropriate. Keep keyboard focus visible and avoid hover-only feedback on touch devices.
- Use CSS custom properties or framework tokens for durations, easing and scale. Handle transition cancellation and state interruption without relying solely on transitionend.
- In a portal-based popover, derive transform-origin from the computed anchor/placement. Preserve outside-click, focus return, Escape dismissal and viewport collision handling.
- Use prefers-reduced-motion (plus any app preference) to reduce nonessential scale, position and stagger. Avoid initial invisible content when scripting is unavailable.
- Ensure virtualized lists and reactive rendering do not restart entrance animations.

## Universal implementation review

- Prefer original app styling; do not copy external UI assets or recreate a proprietary interface.
- Coordinate visual state with real functional state; never present false success.
- Distinguish pointer, keyboard and assistive activation. Keep gesture-native controls (sliders, scrubbers, scrolling, continuous dragging) directly mapped to gestures instead of inserting artificial lag.
- Avoid global change to theme, sound, haptics or all animations without separate scope and approval.
- Check the [verification checklist](verification.md) for relevant edge cases.
