# First Pour AI — Project Overview

## Live Site & Feed
- **Repository:** [firstpour-ai/firstpour-ai.github.io](https://github.com/firstpour-ai/firstpour-ai.github.io)
- **Live Website:** https://firstpour-ai.github.io/
- **Saturday Podcast RSS:** https://firstpour-ai.github.io/podcast.xml

## Cloud Automation (`.github/workflows/first-pour-sync.yml`)
- **Twice-Daily Video Sync (`~7:30 AM PT` & `~2:00 PM PT`):** `daily_update.py --skip-transcripts` pulls recent full-length uploads across `channels.json`, watches/scores new videos via Gemini Flash with automatic model-chain failover, and rebuilds outputs.
- **Tuesday Outside Discovery (`~6:00 AM PT`):** `discover_weekly.py` screens high-signal tutorials outside the main list into `data/discoveries.json`.
- **Saturday Two-Host Audio Recap (`~5:00 AM PT`):** `generate_podcast.py` drafts a conversational Maya & Sam script, synthesizes multi-speaker TTS audio, encodes `audio/YYYY-MM-DD.mp3` via `ffmpeg`, and updates `podcast.xml`.
- **Failure Alerts:** Automatically opens/updates a GitHub Issue if any scheduled workflow run fails.

## Required GitHub Actions Secrets
- `YOUTUBE_API_KEY` — YouTube Data API v3 key
- `GEMINI_API_KEY` — Gemini API key
