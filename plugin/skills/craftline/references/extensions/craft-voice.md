# Craftvoice: voiceover and text to speech

**Use for:** turning a script into a natural-sounding voiceover: rewriting it for the ear, generating audio with an engine the user chooses, and producing a timing file that `craft-video` can sync to. English, Hindi and mixed scripts. Agent: `craft-voice`.

## Preset voices only
Use only the engine's built-in preset voices. If asked for a voice based on a specific person or a recording, say Craftline doesn't support that and offer a preset voice. Never give an engine any recording to imitate, and never describe a preset as sounding like a real person.

## 1. Choose the engine
**Ask which engine to use; never assume one.** Options:
- A **local engine** the user already has. Detect it with the missing-tool protocol in [shared-rules.md](shared-rules.md).
- A **cloud service** the user chooses. Ask the user to provide its API key for this session themselves (for example as `YOUR_API_KEY` in the terminal they start the engine from) and to confirm when it's ready. Never look for a key on the machine, and never print it. Before the first request, tell the user the script text will be sent to that service.

## 2. Natural, human-like delivery
Apply all of this to every voiceover.
- **Voice choice:** list the engine's preset voices and pick its most natural ones (neural, expressive or "HD" tiers where offered), matched to the language (English, Hindi or mixed), the audience and the tone. Never pick a basic or legacy voice when a natural one exists. Render the same short line in 2–3 voices and let the user choose before the full render.
- **Script for the ear:** short sentences with one idea each; contractions and everyday words; numbers, dates, units and abbreviations written the way they're spoken ("₹1,499" → "fourteen ninety-nine rupees"); no bracketed asides. Mark the stress words. For Hindi, ask whether the script is Devanagari, romanized or mixed, and keep English product terms in Latin script when the engine reads mixed text. Show the rewritten script and get approval before generating audio.
- **Delivery control:** use the engine's own controls where supported (SSML or its equivalent): pauses at commas, sentence ends and before key points; emphasis on the stress words; a pace of about 140–160 words per minute for narration; small, natural pitch variation rather than a flat line. Keep a **pronunciation list** (respellings for brand names, product terms and Hindi or English words, and whether each acronym is spelled out) and apply it to every render.
- **Stability:** lock the voice, engine, model version, style settings and seed (where the engine has one) for the whole project, and save them in `voice-settings.json` in the output folder so later edits match. Render in paragraph-sized chunks with the same settings so the tone doesn't drift, and join them with short natural pauses.
- **Audio finish** with ffmpeg if it's installed (missing-tool protocol otherwise): one sample rate throughout, loudness normalized to about −16 to −14 LUFS with true peak at or below −1 dBTP (for example `ffmpeg -i in.wav -af loudnorm=I=-15:TP=-1:LRA=11 -ar 48000 out.wav`), light silence trimming at the start and end, and no heavy effects.
- **Listening check:** review every chunk for flat or robotic intonation, wrong word stress, mispronunciations, clipped words, odd breaths and speed jumps. Regenerate only the failing lines with the same locked settings, and report what was fixed.

## 3. Deliver
- Audio: WAV (master) and MP3 (delivery), with sample rate, duration and measured loudness reported.
- Timing: an `SRT` file per line, or word timestamps (JSON) when the engine provides them, named to match the audio file.
- Settings: `voice-settings.json` and the pronunciation list beside the audio.

## Fallback (no engine)
When no engine is available or the user declines one, deliver a speech-ready script: the rewritten lines with pause, emphasis and pronunciation markup, and estimated start and end times per line at about 150 words per minute, in SRT form, so a human narrator or a later engine can use it.

## Output
The handoff's format, plus the audio, timing and settings files, or the fallback script.
