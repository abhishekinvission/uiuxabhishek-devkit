# Native audit: extra checks for iOS and Android apps

**Use for:** accessibility and UI audits of native apps built with SwiftUI, UIKit, Jetpack Compose, React Native, Expo or Flutter. Part of the Design `design-audit` capability (native segment); owner `design-auditor`. **Read-only in every mode:** findings only, no edits. Load with [audit.md](audit.md), which holds the findings format, severities and general checks; this file adds what is specific to native apps.

## Outcomes
- Native findings in the shared format (severity, `path:line` or screen region, what, why, fix), merged into the same list as the general audit.
- A note of which platforms, OS versions and devices were covered, and which settings could not be tested without a device or simulator.

## Checks
- **Screen readers (VoiceOver, TalkBack).**
  - Every control has a label, the right trait or role, and its state (selected, expanded, disabled).
  - Related items in a row are grouped so one swipe reads them as one item.
  - Decorative images are hidden from the reader.
  - Reading order matches the visual order.
  - Swipe-only actions (swipe to delete, long press) also exist as custom actions or a visible button.
- **Text size.** The largest accessibility text sizes leave key content readable, not truncated or overlapping. Bold Text and Increase Contrast settings are honoured. Look for fixed-height containers and hard-coded font sizes.
- **Targets.** At least 44 by 44 pt on iOS and 48 by 48 dp on Android, measured on the hit area, not the icon (rule 5). Small adjacent targets count as a finding even when each meets the size.
- **Contrast and colour.** AA in light and dark appearance (rule 3); colour never the only signal for status or errors (rule 7).
- **Motion and transparency.** Reduce Motion (or Remove Animations) replaces movement with fades or instant changes (rule 9); Reduce Transparency gives solid backgrounds where text sits on blur.
- **Layout.**
  - Safe areas and system insets are respected.
  - Both orientations work unless locked for a stated reason.
  - The keyboard never hides the focused field.
  - Tablet and split-view widths are not stretched phone layouts.
- **Input.** A hardware keyboard can reach and operate controls on tablets; focus is visible; switch control and full keyboard access can complete the key flow at a basic level.
- **Platform conventions.**
  - Back behaviour follows the platform (edge swipe on iOS, system and predictive back on Android).
  - Navigation uses the platform pattern.
  - System sheets, alerts and pickers are used where they fit.
  - Permission prompts appear in context with a reason, not all at first launch.
- **States** (rule 6): loading, empty, error and offline exist for every data screen; pressed feedback on every control.

## Questions
1. Which platforms and minimum OS versions are in scope?
2. Is a device, simulator or emulator build available, or only code?

## Inputs and outputs
- **In:** source code, a build, screen recordings or screenshots.
- **Out:** findings merged into the [audit.md](audit.md) report, plus the device and settings coverage. Without a running build, mark screen-reader and text-size checks as "inferred from code".

## Hand-offs
- Fixes that bring a screen back in line with its platform's conventions go to ui-designer, working from [ios.md](ios.md) or [android.md](android.md).
- Cross-platform code fixes: `cross-platform-native` (frontend-engineer).
- Gesture feel issues: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).

## Worked example
> **Major** · `app/screens/Inbox.tsx:57` · Delete is available only by swiping a row. VoiceOver and TalkBack users, and anyone with limited dexterity, cannot reach it. Fix: add an accessibility action named "Delete" on each row and a delete option in the row's menu.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
