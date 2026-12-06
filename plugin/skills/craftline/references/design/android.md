# Android: screens that feel at home on phones, tablets and foldables

**Use for:** applying Android conventions in Jetpack Compose, Views, or a cross-platform framework targeting Android. Part of the Design `android` capability; owner `ui-designer`. In `audit` report only; in `plan` propose; in `implement` edit in-scope composables and styles; never commit. The project's theme and brand come first. A project may also follow the platform's own official design guidelines; this guide stays compatible with them, and the project's mapping wins as long as accessibility holds.

## Outcomes
- Navigation that adapts to window size, back behaviour that works with the system, and drawing that goes edge to edge cleanly.
- A theme expressed as colour roles, with light and dark variants and the brand mapped into them.
- Notes on any deliberate departure from platform habits and the reason for it.

## Checks
- **Navigation by window width.**
  - Compact (under 600 dp): a bottom navigation bar with three to five destinations.
  - Medium (600 to 840 dp): a navigation rail.
  - Expanded (840 dp and up): a rail or a permanent drawer.
  - Top app bar behaviour (scroll, collapse, actions) stays the same across screens.
- **Back.** System back and predictive back work everywhere; no custom back handling that fights the system. Back closes sheets and dialogs before leaving the screen.
- **Edge to edge.** Content draws behind the status and navigation bars, with window insets applied so controls clear them. The keyboard (IME) inset moves the focused field and the submit button into view.
- **Targets** of at least 48 by 48 dp, even when the icon is 24 dp (rule 5).
- **Text** in `sp` so font scale works up to 200 %. Layouts survive both the largest font size and display size settings. At most two typefaces and about six sizes, mapped to the type scale (rule 2).
- **Spacing** in dp on the 8-point grid, 4 for tight details (rule 1).
- **Colour roles.**
  - Components read primary, secondary, surface, error and outline roles, never raw hex.
  - Dynamic colour is used only if the product opts in, with the brand still recognisable.
  - Contrast reaches AA in light and dark (rule 3), and errors carry an icon or text, not only red (rule 7).
- **Touch feedback.** Every interactive element shows a ripple or state layer for pressed, focused and hovered. Disabled, loading and error states are designed too (rule 6). Elevation is used the same way everywhere.
- **TalkBack.**
  - Icon buttons have content descriptions; decorative images have none.
  - Each list row merges its parts into one focusable item.
  - Swipe gestures have custom actions.
  - Focus order makes sense with a keyboard or D-pad.
- **Permissions** are asked in context with a short reason, and the feature still works or explains itself when refused. Notification channels have clear, user-facing names.
- **Motion** follows the system animation scale and is removed when animations are off (rule 9).
- **Copy.** Buttons name the result (rule 10); snackbars offer Undo for reversible actions.

## Questions
1. What is the minimum API level?
2. Jetpack Compose, Views, or a cross-platform framework?
3. Is dynamic colour wanted, or a fixed brand palette?

## Inputs and outputs
- **In:** Compose, View or cross-platform screens and the theme source.
- **Out:** changed composables and styles, plus deviation notes. When an emulator is available, check compact and expanded widths, the largest font scale and dark theme; otherwise say what was not verified.

## Hand-offs
- React Native, Expo or Flutter structure: `cross-platform-native` (frontend-engineer).
- Play Store listing assets: `store-release`.
- Accessibility audit: [audit-native.md](audit-native.md). Layout across sizes: [native-adaptation.md](native-adaptation.md).
- Gesture physics when the user wants that feel: `fluid-motion` via [Apple Design](../apple-design/SOURCE_SKILL.md).

## Worked example
**Notes app on a foldable.** When unfolded, the phone layout simply stretched to 900 dp, with a bottom bar and one wide column. Changes: at expanded width a navigation rail replaces the bottom bar, and the list and the open note sit side by side as two panes, with neither crossing the hinge. Predictive back from the note returns to the list. Each note row merges title, date and pin state into one TalkBack item that reads "Pinned".

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
