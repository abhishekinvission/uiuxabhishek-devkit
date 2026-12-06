# Color: palettes, contrast and dark mode

**Use for:** building or fixing a palette, failing contrast, colour used inconsistently, or adding and repairing dark mode. Design `color` capability; owner `ui-designer`. **Mode caps the change:** `audit` lists findings with measured ratios, `plan` proposes roles and tokens, `implement` edits the token source and swaps raw values in in-scope components. Nothing here commits or pushes. Fixed brand colours and the project's tokens come first; this guide maps them into roles and holds the accessibility floor.

## Outcomes
- A palette expressed as **roles**: background, surface, text primary, text secondary, border, accent, focus, success, warning, danger, info.
- Three tiers: raw scales (for example `blue-50` to `blue-900`) → semantic roles (`text-secondary`, `surface-raised`) → components, which read semantic tokens only.
- Every text and UI pair passes contrast in every theme the product ships.

## Checks
- **Text contrast (rule 3).** Body text at least 4.5:1 against its background; large text (24 px and up, or about 18.7 px bold) at least 3:1. Measure the actual pair, including text on tinted surfaces, images and hover backgrounds.
- **Non-text contrast (rule 3).** Input borders, focus rings, icons that carry meaning and chart marks reach 3:1 against what sits next to them. Disabled controls are exempt but must still look like controls.
- **Never alone (rule 7).** Errors, status, required fields, selection and chart series also carry an icon, text, pattern or shape. A red border with no message fails; a red border plus an icon and "Enter a date after today" passes.
- **Accent has one job.** Use the accent for actions, selection and focus, not decoration. Semantic colours mean only their meaning: green is not a brand flourish if it also means success.
- **Neutrals do the work.** Most of the interface is neutral; saturated colour covers small areas unless the brand clearly wants more.
- **Enough steps.** Each scale has about 9 to 12 steps, so hover, pressed, subtle background and border variants come from the scale rather than new hex values.
- **Colour-vision safety.** Check states and series with deuteranopia, protanopia and tritanopia simulation; keep a clear lightness difference between paired states, not only a hue difference. Red/green pairs need a second cue.
- **No raw values.** Components contain no hex, RGB or HSL literals; everything references a semantic token.
- **Domain meaning.** Respect conventions the users hold (in some markets red means gains, not losses) and the product's own established meanings.

## Dark mode
Dark mode is designed, not inverted.
- Surfaces are dark greys (roughly 8 to 15 % lightness), not pure black; pure black with white text causes glare and smearing on some screens.
- Show elevation with lighter surfaces rather than shadows, which barely show on dark backgrounds.
- Lighten or desaturate saturated accents so they keep contrast without vibrating; a brand blue that passes on white often needs a lighter step on dark.
- Off-white text (not pure white) for long reading; recheck secondary text, which is where dark themes usually fail.
- Review images, illustrations, logos, shadows and charts: some need a dark variant or a backing surface.
- Follow the OS setting (`prefers-color-scheme`, or the platform's appearance) by default, with a user override if the product offers one. Check that the theme applies before first paint, so there's no light flash.
- If the product supports high-contrast or forced-colours modes, confirm borders and focus remain visible there.

## Questions
- Which brand colours are fixed?
- Is dark mode (or a high-contrast mode) in scope?
- Do colours carry special meaning in this domain or in target markets?

## Inputs and outputs
- **In:** existing tokens, brand colours, the screens, any theme files.
- **Out:** token changes, component edits replacing raw values with tokens, and a role table listing each pair with its measured ratio:

| Role pair | Light | Dark | Passes |
| --- | --- | --- | --- |
| `text-primary` on `background` | 15.8:1 | 14.2:1 | yes |
| `text-secondary` on `surface` | 5.1:1 | 4.7:1 | yes |
| `accent` on `background` (button fill) | 4.9:1 | 4.6:1 | yes |
| `border` on `surface` (input edge) | 3.2:1 | 3.1:1 | yes |

(Illustrative ratios; report only what you actually measured.)

## Hand-offs
- Documenting the palette and tokens → [design-system.md](design-system.md).
- Chart palettes and data colour → `reports` (frontend-engineer).
- Too much colour overall → [refine.md](refine.md) (quieter).
- Spacing or type used to fake emphasis with colour → [layout.md](layout.md).

## Worked example

**Status badges.** Before: "Active", "Paused" and "Failed" are green, amber and red dots with no text in the table; amber on white measures 2.1:1. After: each badge shows the word plus a distinct icon (check, pause, warning), text uses the darker 700 step of each scale on a 50-step tint for at least 4.5:1, and dark mode uses the 300 steps on a dark surface. The three states are readable in greyscale.

Rules: apply the ten design rules in [quality-floor.md](quality-floor.md); they win over this guide.
