# MindLog

An AI journaling app: write a journal entry, get an emotion breakdown from Gemini, chat with a supportive AI that can see your recent entries, and watch your mood trends on a dashboard.

**Live demo:** https://mindlog1.onrender.com (free tier, the first load can take about 30 seconds)

> **Not a medical tool.** MindLog is a hobby project and is not a substitute for professional mental-health support. If you are struggling, please talk to a qualified person.

## Features

- **Journal entries**: each entry is analysed by Gemini and scored 0 to 1 for joy, sadness, anxiety and fear.
- **Therapist-style chat**: a Gemini chatbot that uses your last 7 entries as background context.
- **Dashboard**: Plotly charts of emotion trends over time.
- **Streaks**: counts consecutive days with at least one entry.
- **Weekly report**: an AI-written summary of your last 7 entries.

## Tech stack

Flask, PostgreSQL (psycopg2), Google Gemini (`gemini-2.5-flash`), Plotly, deployed on Render with gunicorn.

## Run locally

1. Create a PostgreSQL database and a Gemini API key.
2. Copy `.env.example` to `.env` and fill in `DATABASE_URL` and `GEMINI_API_KEY`.
3. Install and run:

```bash
pip install -r requirements.txt
python app.py
```

The `entries` table is created automatically on start.

## Known limitations

- **No user accounts yet.** There is no login, and all entries live in one shared table. Anyone who opens the app sees every entry, and the chat and weekly report use the latest entries from everyone. Run it only for yourself, and do not enter anything private into a public deployment.
- Emotion scores come from a single prompt to Gemini and have not been evaluated against labelled data.
- No automated tests.

## Roadmap

- User registration and login with per-user entries (the most important fix).
- A small labelled set to measure how accurate the emotion scores are.
- Tests for the API routes.
