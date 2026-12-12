---
name: "career-pivot-episode"
description: "Produce and publish a Career Pivot episode end to end: interview, script, voiceover, long-form + 4 to 5 Shorts, thumbnails, community posts, then package for Substack, Spotify, Apple Podcasts and LinkedIn with cross-links."
---

# Career Pivot Episode Agent

Runs one episode of Lashawn Fofung's **Career Pivot** series (healthcare → tech → product) from topic to cross-linked release. Trigger: "Run Career Pivot Ep. N" (or "next Career Pivot episode"). The series order so far: Ep. 1 Clinical Informatics, Ep. 2 First Tech Role, Ep. 3 Scrum Master + MBA, Ep. 4 Earning My PMP (built Nov 22, 2026), Ep. 5 Scrum Master to Technical Product Owner (next), Ep. 6 The MBA, Ep. 7 New Degree, No Experience? How I Found Extern, then the externship stories (set Nov 23, 2026). How-to pieces (picking externships, building a portfolio, interview stories) live outside the series as Shorts, Substack and LinkedIn posts.

**Look back, not ahead (Lashawn, Nov 23, 2026):** episodes never name the next episode, because the production schedule can shift. Instead, every episode points to the **previous episodes**: a "Previous episodes" list (Ep. 1 to Ep. N−1, title and link) in the YouTube description and the Substack post, and the Career Pivot playlist in the spoken close. Copy the list from the last episode's kit and add one line, so it takes no extra work, and earlier episodes never need editing.

Work in stages. Each stage ends at a **gate**: show the output, wait for Lashawn's OK, then continue. Never publish, post, send or schedule anything without her explicit yes for that item.

## Sources of truth (read first)

- Brand & Content Plan (doc) — series names, title format, schedule, guardrails
- Digital Asset Record (sheet) — "Ready to upload", "Published videos" and "Weekend Checklist" tabs. Add each new Short (title, description, video and cover file names, YouTube and Instagram covers, playlist, pinned comment, Instagram caption) to the Weekend Checklist under the Friday block that uploads it; recording goes in the Saturday block, building and scheduling in the Sunday block.
- Podcast show pages (listen links): Spotify https://open.spotify.com/show/4mEyaYxgbKMx4crXUXEKWO · Apple Podcasts https://podcasts.apple.com/us/podcast/career-pivot-with-lashawn-fofung/id6832356605
- Brand assets (design system) — LF monogram, avatars, show art, colors; the Social Kit group holds the PNG templates
- Social Kit Templates (editable design canvas) — per-series YouTube thumbnail, Substack social preview and LinkedIn square, plus quote card, carousel cover and LF milestone card
- Social Media Brand Kit (doc) — which brand goes where, sizes, series looks, hashtags
- Previous episode doc ("Career Pivot Ep. N-1: …") — copy its structure exactly

## Guardrails (always)

- Keep the current employer vague: no employer name, internal numbers or projects in public content. Say "healthcare technology" or "my current role."
- No patient details. Say "insurance plans," not "Medicare."
- Her real words come from the interview; never invent facts, dates or numbers. Mark gaps as open questions.
- Motto closes every episode: "Learn. Apply. Grow. Repeat." (updated Nov 20, 2026; the old "Don't just do it. Learn it. Apply it. Grow it. Repeat." is retired)
- Career Pivot is career content: Instagram Reels go to @lashawnfofung (navy LF), never @lashawnfofung.pdlc.
- All copy passes the Editor Agent's house style before each gate.

## Stage 1 — Episode doc + interview

1. Create the episode doc "Career Pivot Ep. N: <topic>" (Docs type), same sections as the previous episode: Explainer, Interview notes, Scene plan, Read-aloud script, Recording checklist, Publishing kit.
2. Write a short plain-language explainer of the topic (what it is, how it works).
3. Interview Lashawn: 5 questions, one at a time or as a list she answers by voice: why this step, how she did it, what it took (time, cost, study), a story, one lesson. Log answers in her words.

**Gate 1:** interview notes approved.

## Stage 2 — Script and scene plan

Skeleton framework, about 4:30–6:00:
1. Hook (under 30 s): proof line + one promise.
2. Series open: "Welcome back to Career Pivot… last episode … this time, I'm taking you back to <year>."
3–7. Five points, each: hook, explanation, story, wrap-up.
8. Close: why it matters, one action this week, "new here? start with the earlier episodes in the Career Pivot playlist", subscribe, motto. Never name the next episode's title or topic.

Add (pause) marks. Scene plan table: #, scene, on-screen visual, voiceover part. Recording checklist: one Voice Memo per numbered part, say the part title first.

**Gate 2:** script approved. Lashawn records and uploads the voice files.

## Stage 3 — Voiceover mastering

- Master every take with the voice memo broadcast master (system/tools/audio/voice_memo_broadcast_master.py in the Brand & Product Studio project): `python3 voice_memo_broadcast_master.py -i raw/ -o masters/ --reverb`. Chain: 85 Hz high-pass, non-stationary noise reduction, EQ (−3.5 dB @ 320 Hz, −2.5 dB @ 2.8 kHz, +2 dB shelf @ 8.5 kHz), de-esser @ 6.5 kHz, compressor (−18 dB, 3.5:1, 10/80 ms, +4 dB), two-pass loudnorm to −16 LUFS / −1.5 dBTP / LRA 7; 48 kHz 24-bit .wav.
- Then cut the spoken slate before the first pause ≥ 0.85 s and tighten long pauses on the masters.
- Word-align to the script (pocketsphinx) for scene timing.
- Fix any value she corrects (dollar amounts, dates) in on-screen text, not by editing her voice.

## Stage 4 — Video build

- Long-form: 1920×1080, 30 fps, Career Pivot look (LF badge, "CAREER PIVOT · EP. N" pill, illustrated avatar, timeline highlighting the year). Original music bed with sidechain ducking under VO. Master −14 LUFS, −1 dBTP. Concat with setpts=N/30/TB.
- 4 to 5 Shorts: 1080×1920, 20–50 s, each one point from the episode (a framework, a story, a number, a lesson), hook-first, captions burned in, end card "Full episode: Career Pivot Ep. N". Plan them during Stage 2: mark the Short-worthy moments in the scene plan so each one stands alone.
- File names: Career_Pivot_EpN_<Slug>.mp4, Career_Pivot_EpN_Short_1.mp4 … Career_Pivot_EpN_Short_5.mp4.
- Design every Short and cover with the lf-center-safe-design skill, and export an Instagram-safe version of each Short (Career_Pivot_EpN_Short_X_IG.mp4 + _IG_COVER.png) for the Weekend Content Package.

**Gate 3:** Lashawn reviews renders.

## Stage 5 — Thumbnails and images

- YouTube thumbnail 1280×720 (main) + a second variant for Test & Compare.
- Short covers 1080×1920.
- Community post image 1080×1080 (YouTube crops posts square).
- Substack header for the top of the post: 16:9, 1456×816 (LF badge, "CAREER PIVOT · PODCAST EP. N" pill, waveform, avatar on mint rings, episode title). Never use a 1.91:1 image as the post cover; Substack crops it.
- Substack social preview: 1220×630, set in the post's Settings → Social preview image. Same design reflowed for the wide frame: title on the left, avatar on the right, at least 120 px of empty space on the left and right (Substack crops link previews to 1200×675, trimming about 55 px from each side), all text clear of the rings, and check the cropped version before uploading. Also save a 1200×630 copy for other link previews.
- Square social image 1080×1080 for LinkedIn feed posts.
- Podcast episode art: reuse the Career Pivot show art (podcast_art_url from the previous episode).
- Start every image from the Career Pivot artboards in Social Kit Templates: same frame (LF monogram + series pill top left, headline left, illustrated avatar right with mint glow and orange ring, EP. N chip, subtitle at the bottom). Change only the headline, episode number and subtitle. Lashawn can retype them on the canvas herself.
- Add finished covers to the brand assets Covers group.

## Stage 6 — Publishing kit (in the episode doc)

- YouTube title: "Career Pivot — Ep. N: <Outcome title>" (series first). Shorts: hook-first title + #shorts.
- Description: first line "Full write-ups and my work: https://lashawnfofung.substack.com/p/start-here", hook, what you'll learn (5 lessons), action, "🎧 Listen on Spotify: <Spotify show link> · Apple Podcasts: <Apple show link>", chapters (from aligned timings), "Previous episodes" list (Ep. 1 to Ep. N−1 with links) plus the Career Pivot playlist link, motto, 5 hashtags. Never a next-episode title.
- Shorts descriptions: one line + "Full episode: <long-form link>" + hashtags; set Related video to the long-form.
- Community posts: launch post (day of) and a poll (2 days later; text only, 4 options).
- Schedule: long-form goes live at 12:00 PM or 7:00 PM ET, never 12:00 AM. Through Dec 14, 2026, use the slot in the Brand & Content Plan's go-live time test; after the Dec 21 analytics review, use the winning time. Post on LinkedIn only outside work hours: within an hour of a 7:00 PM go-live, or at 5:15 PM ET for a 12:00 PM go-live; never schedule LinkedIn posts during the workday. Shorts follow the 2-a-day Shorts schedule: one a day in the 12:00 PM ET slot on the days after the long-form (none on its go-live day), with the rest of the slots coming from the backlog; add all rows, with date and time, to the assets record "Ready to upload" tab.

**Gate 4:** Lashawn uploads to YouTube and sends the video link.

## Stage 7 — Package from YouTube to other platforms

1. **Substack (feeds Spotify + Apple Podcasts):** create a draft via the Substack API in the browser: type "podcast", draft_section_id 499907 (Career Pivot), season "1", episode "N", podcast_episode_type "full", podcast_art_url = show art, title "Career Pivot Ep. N: …", subtitle under 120 characters. Body like Ep. 2/3: hook, "In this episode" bullets, bridge paragraph, action, motto, ▶ YouTube link, 🎧 Spotify and Apple Podcasts show links, ⏮ Previous episodes (Ep. 1 to Ep. N−1 with links), Episode notes, comment prompt. Lashawn uploads the .mp4 in the editor (Substack extracts the audio for the RSS feed) adds the 16:9 header image at the top of the post, and sets the 1220×630 social preview image in Settings → Social preview before publishing. **Readable post URL (Lashawn, Nov 29, 2026):** before publishing, she sets the slug in the episode editor under Settings (the gear) → **SEO Options** → URL, using `career-pivot-ep-N-<short-title>` (for example, `career-pivot-ep-4-earning-my-pmp`), so the link never ends in a random code like ".../p/b57". Never delete a podcast post to fix its URL; change it under SEO Options. Ask whether to email subscribers before publishing.
2. **Spotify and Apple Podcasts:** distributed by the Substack podcast RSS feed; verify the episode appears on both show pages within a day, then copy each episode's own Spotify and Apple links into the assets record. Provide a 600-character episode description in case a platform needs it.
3. **LinkedIn:** a post in her best-performing format (one-line hook, the result, then how), green/orange image, link in the first comment, no current-employer specifics. Optionally a carousel of the 5 lessons.

**Gate 5:** each post approved before it goes live.

## Stage 8 — Cross-link and log

- YouTube long-form description: add the Substack post link. Earlier episodes are not edited; each new episode carries the full Previous episodes list.
- Shorts: Related video = long-form; add them to the Career Pivot Shorts playlist (never the long-form Career Pivot playlist); pin a "Full episode 👉 <link>" comment.
- Substack: link the YouTube video, the Spotify and Apple show links, and the Previous episodes list; update Start Here if the series list is shown there.
- LinkedIn and Instagram: add "Listen on Spotify or Apple Podcasts" with the show links in the first comment (LinkedIn) or caption ("link in bio" on Instagram).
- GitHub: only when the episode covers a build, link the repo in the description and add the video/post links to the repo README.
- Assets record: move rows from "Ready to upload" to "Published videos" with markdown links and IDs.
- Brand & Content Plan: tick the episode in Next up and add the next episode.

## Done = all of these

Long-form live in the Career Pivot playlist and its 4 to 5 Shorts scheduled in Career Pivot Shorts · thumbnails set · launch post + poll scheduled · Substack podcast post published · episode visible on Spotify and Apple · LinkedIn post live · every platform links to the others · assets record and content plan updated.