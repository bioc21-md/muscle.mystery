# Muscle Mystery: Adam’s case file

Interactive Grade 7–8 learning website about Duchenne muscular dystrophy, prepared for BIOC21.

**Live website:** https://bioc21-md.github.io/muscle.mystery/

## Run or edit

Open `index.html` directly, or serve this directory with any static web server. There is no install or build step. Keep the folder structure intact:

- `index.html` — page shell
- `style.css` — visual design and responsive layout
- `script.js` — activities, progression and one-player audio controller
- `assets/audio/` — 63 local Adam narration MP3s, `catalog.js`, `manifest.json` and `transcripts.md`

The published site uses plain HTML, CSS and vanilla JavaScript. It has no backend, remote fonts, CDN dependencies, login, cookies, browser speech service or runtime AI calls. Progress lives only in memory and resets on refresh. Sources and teacher notes are available in the site.

## Narration

The prerecorded fictional dialogue was generated with Fish Audio S3 Pro (`s3-pro-free`). Its visible text matches the narration, with pause, replay, sound-off and silent fallback. Source voice recordings, API credentials and generation helpers are excluded from this repository. Do not put credentials into frontend code.

Changing spoken text also requires a matching new local MP3 and catalog entry; there is no live text-to-speech fallback.

## Publish

GitHub Pages serves `main` from the repository root at the existing URL. Upload audio dependencies first, then the HTML/CSS/JavaScript together. Keep `index.html` in the root; do not upload a ZIP as the website or nest the site in another folder. Check the Pages workflow under Actions and then test the live site.

## Verification for the S3 update

The complete activity path, pause/resume/replay, narration interruption, automatic scene progression, missing/blocked audio, direct-file operation and narrow layouts were checked. All 63 clips received automated transcript and waveform checks; all MP3s decoded successfully. The group approved the introduction preview’s voice and pace. This does not claim that all clips received human listening review or that target-age learning outcomes were validated.

Previous releases remain available through Git history. The pre-S3 deployment is commit `713d217592d07182b66149fb3a285dc1f30c79a9`.
