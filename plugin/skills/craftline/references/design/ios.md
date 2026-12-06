# iOS: screens that feel at home on iPhone and iPad

**Use for:** applying iOS conventions in SwiftUI, UIKit, or a cross-platform framework targeting iOS. Part of the Design `ios` capability; owner `ui-designer`. In `audit` report only; in `plan` propose; in `implement` edit in-scope views and styles; never commit. The project's theme and brand come first; a project may also follow the platform's own official design guidelines, and where those and this guide differ, the project's choice stands as long as accessibility holds.

## Outcomes
- Navigation, controls and sheets that behave the way iOS users expect.
- Full support for Dynamic Type, dark appearance, Increase Contrast, Reduce Motion and Reduce Transparency.
- Notes on any deliberate departure from platform habits and the reason for it.

## Checks
- **Navigation.**
  - A tab bar holds three to five top-level destinations and stays visible on top-level screens.
  - Navigation stacks show back on the leading edge, and the edge-swipe back gesture still works (watch for custom back buttons that break it).
  - Focused tasks open as modal sheets, using partial-height detents where a quick task does not need the full screen.
  - No hamburger menu as primary navigation on iPhone.
- **Dynamic Type.** Use the system text styles (body, headline, caption and so on) or the project's styles mapped to them. At accessibility sizes, switch horizontal rows into vertical stacks; never fix the height of a text container.
- **Type and scale.** At most two typefaces, usually the system font plus an optional brand face for headings (rule 2).
- **Spacing** in points on the 8-point grid, 4 for tight details (rule 1).
- **Targets** of at least 44 by 44 pt for every tappable element, extending the hit area beyond small icons (rule 5).
- **Safe areas.** Content clears the status bar, camera cut-out or notch and the home indicator. Backgrounds may run edge to edge.
- **Icons and colour.**
  - Symbols are sized and weighted to match the text beside them, from one icon set.
  - Colours come from system colours or semantic project colours that adapt to light, dark and increased contrast.
  - Contrast reaches AA in both appearances (rule 3).
- **Standard controls.**
  - A switch applies a setting at once; an action that needs confirming uses a button.
  - Use pickers for choices, context menus for secondary actions, and swipe actions with a visible or accessible alternative.
  - Destructive actions use the destructive style and ask for confirmation when they cannot be undone (rule 10: "Delete 3 photos", not "OK").
- **States** on every control: pressed, disabled, loading, and error where relevant (rule 6). Status is never shown by colour alone (rule 7).
- **Haptics** confirm success or selection sparingly and are never the only feedback.
- **iPad.**
  - A sidebar or split view replaces the tab bar where it helps.
  - Pointer hover and keyboard shortcuts work for common actions.
  - Layouts handle multitasking widths.
- **Accessibility.** VoiceOver labels, traits and grouping; Reduce Motion swaps slides and zooms for fades (rule 9); Reduce Transparency gives solid backgrounds.

## Questions
1. What is the minimum iOS version? It decides which components exist.
2. SwiftUI, UIKit, or a cross-platform framework?
3. Platform style, or one shared brand style across iOS and Android?

## Inputs and outputs
- **In:** Swift, SwiftUI, UIKit or cross-platform screens and the theme source.
- **Out:** changed views and styles, plus deviation notes. When a simulator is available, check the default and the largest accessibility text sizes and both appearances; otherwise say what was not verified.

## Hand-offs
- Gesture, spring and sheet physics, and materials: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).
- React Native, Expo or Flutter structure: `cross-platform-native` (frontend-engineer).
- App Store screenshots and metadata: `store-release`.
- Accessibility audit: [audit-native.md](audit-native.md). Layout across sizes: [native-adaptation.md](native-adaptation.md).

## Worked example
**Settings screen ported from Android.** It used a floating action button, custom checkboxes and a hamburger menu. Changes: the tab bar replaces the menu; the checkboxes become switches because each setting applies at once; "Add account" moves to a top-bar button. Every row grows with Dynamic Type, and at accessibility sizes the value moves below its label. "Sign out" uses the destructive style and confirms with "Sign out of this iPhone".

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
