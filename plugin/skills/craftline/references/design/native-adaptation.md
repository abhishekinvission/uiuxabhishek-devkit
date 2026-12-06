# Native adaptation: from one design to real native screens

**Use for:** adapting layouts to native apps on iOS and Android, built with SwiftUI, UIKit, Jetpack Compose, React Native, Expo or Flutter: phones, tablets, foldables and both orientations. Part of the Design `responsive` capability (native segment); owner `ui-designer`. In `audit` report only; in `plan` propose; in `implement` edit in-scope screens and styles; never commit. The project's theme and component library come first. Load with [responsive.md](responsive.md) when the same product also ships on the web.

## Outcomes
- Screens that use each platform's navigation and layout habits instead of a shrunken web page.
- Layouts that respond to window size, orientation, split view and fold posture.
- Text that grows with the system setting without hiding key content.
- A short note of where the design deliberately looks the same on both platforms and where it follows each one.

## Checks
- **Navigation pattern by size.** Phones: a tab bar (iOS) or bottom navigation bar (Android) for three to five top destinations. Tablets and large windows: a sidebar or navigation rail. Never a web-style hamburger as the only primary navigation on a phone.
- **Size classes, not device names.** Base decisions on compact, medium and expanded widths (on Android, under 600 dp, 600 to 840 dp, 840 dp and up). On a foldable, keep content away from the hinge.
- **Safe areas and insets.** Content clears the status bar, notch or camera cut-out, home indicator and gesture bar. Draw backgrounds edge to edge, but pad interactive content inside the insets.
- **Orientation.** Support portrait and landscape unless the product truly cannot (a camera viewfinder, a game). Keep form state across rotation.
- **Text scaling.** Use platform text styles or scalable units (`sp` on Android, Dynamic Type on iOS, `allowFontScaling` kept on in React Native, text scaling honoured in Flutter). At the largest accessibility sizes, switch rows to stacks rather than truncating.
- **Targets** of at least 44 by 44 pt on iOS and 48 by 48 dp on Android, even when the visible icon is smaller (rule 5).
- **Platform input.** Edge-swipe back on iOS and system or predictive back on Android keep working; the keyboard never covers the focused field; tablets support hardware keyboards and pointers.
- **Spacing** on the 8-point grid in points or dp (rule 1); no pixel values copied from a web mock without conversion.
- **States and feedback** on every control: pressed, disabled, loading, error (rule 6); touch feedback appears within about 100 ms.
- **Reduced motion** and the system dark mode are honoured (rule 9, rule 3 in both themes).

## Questions
1. Which devices and smallest screen must be supported, and are tablets in scope?
2. One shared design across platforms, or each platform's own conventions?
3. Which framework and minimum OS versions?

## Inputs and outputs
- **In:** the screens, the theme or token source, the navigation setup.
- **Out:** changed screens and styles, and a device checklist (phone portrait, phone landscape, tablet, large text, dark mode) with each item checked or not verifiable.

## Hand-offs
- iOS detail: [ios.md](ios.md). Android detail: [android.md](android.md).
- Project and code structure in React Native, Expo or Flutter: `cross-platform-native` (frontend-engineer).
- Gesture, spring and sheet physics: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).
- Native accessibility audit: [audit-native.md](audit-native.md).

## Worked example
**A web dashboard ported to Expo.** The first build kept the web top bar with a menu icon and four-column cards. Fix: a bottom tab bar with four destinations on phones, a navigation rail at medium width and up, cards in one column under 600 dp and two above. The account switcher moved from a hover menu into the profile tab. At the largest text size the card value and label stack vertically instead of being cut off.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
