# First Pour AI

Warm, plain-English reviews of new AI YouTube tutorials—plus a weekly two-host Saturday morning audio recap.

- **Live Website:** https://firstpour-ai.github.io/
- **Podcast RSS Feed:** https://firstpour-ai.github.io/podcast.xml

## Cloud Automation (`.github/workflows/first-pour-sync.yml`)

- **Twice-daily video sync (`~7:30 AM PT` & `~2:00 PM PT`):** Fetches full-length uploads across `channels.json`, scores and summarizes new videos in plain English via Gemini Flash, and rebuilds outputs.
- **Tuesday outside discovery (`~6:00 AM PT`):** Runs `discover_weekly.py` to surface top-scoring guides from outside the main creator roster.
- **Saturday two-host podcast (`~5:00 AM PT`):** Runs `generate_podcast.py` to script, synthesize, and encode `audio/YYYY-MM-DD.mp3` + update `podcast.xml`.
- **Required Repository Secrets:** `YOUTUBE_API_KEY` and `GEMINI_API_KEY`.

## Local Commands

```bash
python daily_update.py --dry-run
python daily_update.py --skip-transcripts
python discover_weekly.py
python generate_podcast.py --days 7
python build_outputs.py
```
