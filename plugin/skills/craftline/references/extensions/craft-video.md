# CraftVideo: product and UI promo videos

**Use for:** short product or UI videos drawn in code: real screens captured from the user's product, cut into a storyboard, built as a Remotion composition, timed to music, captioned and rendered to MP4. Agent: `craft-video`.

## Flow
1. **Brief.** Audience, the one message, length (default 15–30 s), formats, music, voiceover (from `craft-voice`) or captions only, and the call to action. Ask what's missing; stop for approval of the brief.
2. **Capture.** Use Playwright only on the URLs or local builds the user gives for this promo: stay on those pages, with no other domains and no general browsing. Fixed viewport per format, device scale 2, reduced motion off, seeded demo data. Sign in only with a test account the user provides for this; never a personal browser profile. Save stills and short clips with the URL and time in the asset log.
3. **Shot list and storyboard.** One line per shot: type, screen, duration, on-screen text, motion. Stop for approval.
4. **Build** a Remotion composition in its own folder (for example `video/`), one component per shot, shared tokens for type and colour taken from the product's design system.
5. **Cut to music.** Place cuts on beats: beat times from the user, or from a beat-detection tool if one is present (missing-tool protocol in [shared-rules.md](shared-rules.md)); otherwise cut on the bar at the track's tempo.
6. **Captions** from the script or the voiceover's timing file (SRT or word timestamps).
7. **Render** MP4 (H.264, AAC) with the project's Remotion render command, one file per format.
8. **Frame QA**, then deliver.

## Shot types
- **Establish:** the whole screen, still, so the viewer knows where they are.
- **Focus:** a slow push into one region that matters.
- **Action:** a real interaction played out (click, type, drag) with a visible pointer or touch mark.
- **Change:** the same view before and after one action.
- **Reveal:** a number, chart or result arriving.
- **Proof:** a quote, metric or logo row, held long enough to read.
- **Close:** product name, one line and the call to action.

Motion quality: [animate.md](../design/animate.md) for what moves and when, the `fluid-motion` guidance ([SOURCE_SKILL.md](../apple-design/SOURCE_SKILL.md)) for springs and interruptible motion. Every move must lead the eye to the message.

## Formats
| Format | Size | Use |
| --- | --- | --- |
| 16:9 | 1920 × 1080 | site, YouTube, decks |
| 9:16 | 1080 × 1920 | vertical short-video feeds, stories |
| 1:1 | 1080 × 1080 | feeds |

Keep text inside the title-safe area (about 90% of the frame). In 9:16, keep text and key UI out of roughly the top 15% and bottom 20%, where platform controls sit.

## Frame QA
Check a frame from every shot in every format: text legible at phone size (captions at least about 4% of frame height), safe areas respected, contrast at least 4.5:1 for text, no clipped or overlapping text, correct aspect ratio and duration, audio in sync, no blank or black frames. Fix and re-render before delivery.

## Assets
Only music, fonts, images and footage the user owns or that are properly licensed for this use. Keep `video/ASSETS.md`: each asset, its source URL or owner, its licence, and where it's used. No licence: don't use it; ask.

## Deliver
The Remotion project folder, each MP4 with its size and duration, `ASSETS.md`, and the frame-QA results.
