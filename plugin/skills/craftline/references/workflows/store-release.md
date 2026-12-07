# App Store and Google Play release

**Use for:** preparing a mobile app release for Apple's App Store (including TestFlight) or Google Play, in any stack: native iOS or Android, Expo or React Native, Flutter. The agent prepares everything in the repository and gives the user the remaining manual steps. The agent never signs in to a store console.

## Gate
Submitting to a store is a publish operation: it needs a request that names it ("submit build 42 to the Play Store"). Preparing a build, the listing and the notes doesn't. Uploading to a testing track (TestFlight, internal testing) also needs the user's request naming it. An upload or submission runs only in `deliver`, with explicit authorization naming the build and the track, through the user's own signed-in tool, like package publishing in [git-recovery-and-release.md](git-recovery-and-release.md); without that, the agent stops at the Hand-off and the user submits.

## Who does what
Editing agents change files: `frontend-engineer` (or `task-implementer` outside the frontend stack) updates version and build numbers, config and the changelog; `ui-designer` prepares screenshots and listing visuals; `ux-designer` the listing text. `delivery-agent` never edits files: it commits, runs the build, and uploads or submits only as the gate allows. Inline, the head does each part in that order. Merges, tags and pushes keep the gates in [git-workflow.md](git-workflow.md) §2, and the secret scan runs before any commit.

## Versioning
- Two numbers move together: the user-facing version name (for example 2.4.0) and the build number (iOS build, Android version code), which must increase with every upload.
- Find where the project sets them (the native project files, the Expo or Flutter config) and change them there, together with the changelog, in one commit when a commit is authorized.

## Signing
- Signing keys, keystores, certificates and provisioning profiles stay with the user. They are never committed, copied into the repository or printed. Check `.gitignore` covers them, and run the [secret scan](git-workflow.md#secret-scan).
- The agent never types or stores their passwords. When a build needs them, the user enters them in their own signing tool, CI secret settings or prompt; the agent never sees them.

## Build
Build with the project's own stack and scripts, following the official documentation for it (Apple's Xcode archiving guide, Android's app bundle signing guide, Expo's build service, Flutter's deployment guides). Don't paste build or upload commands from memory; read the project's scripts and the current official docs, and report exactly what ran.

## Store listing
- **Screenshots:** the sizes and counts each store currently requires, checked against its official documentation at release time. Real app screens, no misleading content.
- **Text:** name, subtitle or short description, full description, keywords where supported, and release notes.
- **Privacy:** the privacy policy URL, Apple's privacy details and Google Play's data safety answers, matching what the app actually collects and shares.
- **Review notes:** how to reach each feature, and test accounts the user provides for the review; never invent or reuse real customer accounts.

## Rollout
- Start with a testing track (TestFlight, internal or closed testing), then a phased or staged rollout where the store supports it.
- Say how to pause or halt the rollout, and how to ship a fix if the release has a problem.

## Hand-off
Return: the version and build numbers, what was built and where the artefact is, the listing texts and screenshot list, the privacy answers to confirm, the review notes, and the remaining manual steps in each store console for the user to do.
