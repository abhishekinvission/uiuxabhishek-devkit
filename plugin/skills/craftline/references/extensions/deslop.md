# Deslop: make a machine-made UI look designed

**Use for:** a screen that "looks AI-generated", generic, vibecoded or machine-made, when the user wants it to look intentionally designed. Part of the Design `refine` capability; owner `ui-designer`. **Never change product behaviour:** routes, data, logic, validation and flows stay as they are. Honour the project's `PRODUCT.md`, `DESIGN.md` or design system first; this pass works inside them.

## 1. Audit first
List every tell with its location (`path:line`, component or screen region). Categories:
- **Decorative colour effects:** gradients, glows, blurred blobs or glass layers that carry no meaning; gradient text; the same accent on everything.
- **Typography tells:** one weight everywhere or too many; everything centered; all-caps labels with wide tracking used as decoration; headings that don't step down in a clear scale.
- **Icon misuse:** emoji used as icons; an icon on every heading or bullet; mixed icon sets, sizes or stroke widths; icons that repeat the label.
- **Off-grid spacing:** values that don't belong to the spacing scale; uneven gaps between equal items; every section with identical padding regardless of content.
- **Hype copy:** "supercharge", "unlock", "seamless", "revolutionize", stacked superlatives, exclamation marks, claims with no specifics.
- **Fake-looking data:** placeholder names, round or repeated numbers, identical avatars, too-perfect charts, lorem ipsum, logos of companies that aren't customers.
- **Everything emphasised:** badges, shadows, cards and borders on every block; several primary buttons; nothing stands out because everything does.

## 2. Judge how much to change
Pick one and say why: **full pass** (tells across most categories), **targeted fixes** (a few categories), or **already good** (at most three refinements; then stop).

## 3. Write a direction, then STOP for approval
- What the product is and who uses it, in one sentence.
- **Three character words**, concrete and specific to this product (for example "ledger-precise, calm, warm"). Not "clean", "modern", "sleek" or "minimal".
- **The one area that gets rich colour;** everything else stays quiet.
- **One signature detail** the screen will be remembered by.

Show the audit and the direction and wait for the user's approval before changing anything.

## 4. Fix in this order
Finish each pass across the **whole screen** before starting the next:
spacing → colour → icons → copy → type → layout → details → visuals → motion

- **Spacing:** snap to the project's scale; group related items tighter than unrelated ones.
- **Colour:** neutral base, the rich colour only in the chosen area, semantic colours only for meaning.
- **Icons:** one set, one size and stroke; remove decorative ones; replace emoji with real icons or nothing.
- **Copy:** specific, plain claims; real verbs; no hype words. Copy changes stay within the product's facts (ask for missing facts).
- **Type:** a clear scale, two or three weights, left-aligned body text.
- **Layout:** keep every section and its order; adjust widths, alignment and rhythm only.
- **Details, visuals, motion:** the signature detail, honest data and imagery, and motion only where it explains something (Craftline's `animate` guidance).

## 5. Re-render and compare
Render the screen again (same viewport and data) and go through the audit list: each tell fixed, kept on purpose (say why), or still open. Check contrast and keyboard focus didn't regress.
