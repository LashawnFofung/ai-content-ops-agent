# My Voiceover Prompt

**Step 3 of 4 · My Saturday Workflow** · by Lashawn Fofung, MBA, PMP, CSM, CSPO

> No account needed. To copy a prompt, click the copy icon in the top-right corner of its box.

I record the voiceover myself from the approved script, one voice memo per part. Claude cleans up the audio and lines it up with the scenes, without changing my words.

## Before I Use These

- The script is approved.
- I say the part number at the start of each voice memo, so the files sort themselves.

## Prompt 1: The prompt I started with

I recorded on my iPhone, so the audio needed real cleanup. I asked Claude to act as my sound engineer.

```text
Act as a sound mixer and audio engineer.

1. Equalize my voiceover and remove background noise.
2. Trim long silences.
3. Sync my voice with the slides and the script.
4. Improve the sound quality so my voice sits well with the music.
```

## Prompt 2: A technical prompt for audio cleanup

I also asked for a reusable script, so every recording gets the same cleanup.

```text
Write a production-ready Python script that uses ffmpeg (and noisereduce or Pedalboard by Spotify, if needed) to turn raw .m4a iPhone Voice Memo files into broadcast-ready .wav masters (48 kHz, 24-bit).

Build an audio processing chain that runs these stages in this exact order:

1. Format conversion and high-pass: Convert .m4a (AAC) to uncompressed PCM, and apply a Butterworth high-pass filter at 85 Hz (highpass=f=85) to remove handling rumble and low-end mud.
2. Noise reduction: Apply non-stationary noise reduction tuned for speech, so the noise floor drops cleanly between phrases without clipping the ends of words.
3. Parametric EQ: Cut boxy room tone (-3.5 dB at 320 Hz, Q=1.8), soften nasal smartphone harshness (-2.5 dB at 2.8 kHz, Q=2.2), and add studio presence (+2 dB high shelf at 8.5 kHz).
4. De-esser and compression: Tame sibilance around 6.5 kHz, then apply a vocal compressor (acompressor: threshold -18 dB, ratio 3.5, attack 10 ms, release 80 ms, makeup 4 dB).
5. Loudness normalization: Apply two-pass EBU R128 loudness normalization (loudnorm) at I=-16 LUFS, TP=-1.5 dBTP, and LRA=7 LU.

Include command-line arguments for the input and output folders, and a flag that turns on a subtle room-plate reverb (5% wet mix), so dry vocals don't sound sterile.
```

## Prompt 3: My workflow version

This is the version I use now, every week. It builds on the prompt above and fits my repeatable Saturday workflow.

```text
I recorded the voiceover from the approved script for [Series] Ep. [N], one voice memo per part. I said the part number at the start of each one. Here are the files: [Attach files].

1. Check that every part in the recording checklist is here and named by part.
2. Clean up the audio: cut the spoken part number at the start, tighten long pauses, reduce background noise, and level the volume.
3. Match my recording to the script, so each scene lines up with what I say.

Do not change my words. If I said a number or a date differently from the script, ask me which one is right, and fix it on screen, not in my voice.
```

Replace the parts in [brackets] with your own details. Change any wording so it fits how you work.

## What I Check Before I Say Yes

- Every part is there, in order.
- It still sounds like my real voice.
- Any mismatch between my recording and the script came back to me as a question.

**Why it matters:** My real voice is what makes the content mine. Claude handles the cleanup so I only record once.

---

[1. Interview](01-interview.md) · [2. Script](02-script.md) · [3. Voiceover](03-voiceover.md) · [4. Build And Review](04-build-and-review.md)

[How I Implement AI With Claude](https://lashawnfofung.github.io/ai-content-ops-agent/) · [Start here](https://lashawnfofung.substack.com/p/start-here)

*Learn. Apply. Grow. Repeat.*
