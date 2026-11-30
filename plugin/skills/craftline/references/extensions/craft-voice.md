# Craftvoice: voiceover and text to speech

**Use for:** turning a script into a voiceover: rewriting it for speech, generating audio with an engine the user chooses, and producing a timing file that `craft-video` can sync to. English and Hindi. Agent: `craft-voice`.

## 1. Rewrite for speech
- Short sentences, one idea each; the key word near the end of the sentence.
- Write numbers, dates, units and symbols the way they're spoken ("₹1,499" → "fourteen ninety-nine rupees", "v2.1" → "version two point one").
- **Pronunciation notes** for product names, acronyms and borrowed words: a plain respelling (for example "Craftline: KRAFT-line"), and whether an acronym is spelled out or said as a word.
- Mark pauses and emphasis: `[pause 0.4s]`, `*stressed word*`. Translate to the engine's markup (such as SSML) only if it supports it.
- **Hindi:** ask whether the script is Devanagari, romanized or mixed Hindi-English. Keep English product terms in Latin script when the engine reads mixed text; otherwise add a respelling.
- **Pace:** default about 150 words a minute in English and a little slower in Hindi; fit the script to the video's length before generating.

Show the rewritten script and get approval before generating audio.

## 2. Choose the engine
**Ask which engine to use; never assume one.** Options:
- A **local engine** the user already has. Detect it with the missing-tool protocol in [shared-rules.md](shared-rules.md).
- A **cloud service** the user configures, with their own key already set in the environment. Check that the variable is set without printing it (for example `test -n "$VAR"`). Before the first request, tell the user the script text will be sent to that service.

## 3. Generate and deliver
- Audio: WAV (master) and MP3 (delivery), with sample rate and duration reported. Listen-check what you can: duration against the estimate, silence at the start and end, clipping.
- Timing: an `SRT` file per line, or word timestamps (JSON) when the engine provides them. Name them to match the audio file.
- Keep each take's settings (engine, voice, speed, pitch) in a small notes file so it can be regenerated.

## Voice cloning
Clone a voice only with **explicit consent from the person whose voice it is**, given by that person for this use, and only from recordings they supplied. Without it, refuse and offer a stock voice. Never imitate a public figure or a person who hasn't consented, even "as a joke" or for a demo.

## Fallback (no engine)
When no engine is available or the user declines one, deliver a speech-ready script: the rewritten lines with pause, emphasis and pronunciation markup, and estimated start and end times per line from the pace above, in SRT form, so a human narrator or a later engine can use it.

## Output
The handoff's format, plus the audio and timing files with durations, or the fallback script.
