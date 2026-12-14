# MovieGuesser

[![Deploy](https://github.com/illanseghir0/movieguesser/actions/workflows/deploy.yml/badge.svg)](https://github.com/illanseghir0/movieguesser/actions/workflows/deploy.yml)

**Play it: [movieguesser.fr](https://movieguesser.fr)** (the game is in French).

A movie poster appears. Where does this film rank in Letterboxd's Top 500? Each player guesses the rank in secret, and the closest guess wins the round.

I love cinema, and I wanted to make a small, friendly game to play with friends around that passion. It is a personal project that I designed, built and deployed on my own in July 2026. It started as a single HTML page and grew into a Vue app with accounts, a competitive mode and online play.

## Game modes

- **Local duel**: two players on the same screen.
  - Each round shows a film. Each player types a rank in secret: an *Entracte* screen hides the other player's guess before handing over the device.
  - An animated reveal places both guesses and the true rank on a line from 1 to N.
  - Two scoring modes: a fixed number of rounds (1 point per round won), or a race to a target score (the winner of a round scores the gap between the two guesses).
  - Optional turn timer, alternating or random turn order, and end credits with stats.
- **Competition**: a solo challenge with rules set by me (ranking, number of rounds, timer), and a global leaderboard.
  - Each round is worth `ceil((list size - gap) / 10)` points, so short and long rankings are comparable.
  - One attempt per player and per challenge. Without an account you can play, but you are not ranked.
- **Online with friends**: a friend list, invitations and rooms, then a two-player duel played in real time.
  - Both guesses are made at the same time and stay secret.
  - The host's browser deals the films and announces the verdicts over a Supabase Realtime channel.

The rankings are real Letterboxd lists: the Top 500, the 250 films with the most fans, the top 250 by women directors, and a monthly report.

## How it is built

- **Front end**: Vue 3 (Composition API), TypeScript in strict mode, Pinia, vue-router and Vite. It is hosted on GitHub Pages with a custom domain.
- **Back end**: Supabase, an optional part.
  - Postgres holds the rankings, profiles, challenges, friends and rooms. Row-level security policies protect every table.
  - Every score is written through `security definer` functions that check bounds and rate limits. Clients never write a score directly.
  - Sign-in uses a one-time code sent by email, with no password. The emails go out from the site's own domain through Resend.
  - Without Supabase, the local duel still works. The Top 500 ships with the site, and the other rankings are fetched through public CORS proxies.
- **Data**:
  - `scripts/ingest_lists.py` (Python) scrapes the public Letterboxd lists. It also takes each film's poster and director from the film's page.
  - It stores each ranking as JSONB in Postgres.
  - A GitHub Actions job re-ran it every Monday, because the official lists change every week.
  - The app downloads a light catalogue at start-up, then only the ranking that is chosen. It keeps that ranking in a 24-hour cache.
- **Quality**:
  - 80 Vitest tests cover the game logic, the stores, the list parsing and the turn timer;
  - every push runs type checking, tests and the build before deploying;
  - [`docs/SECURITY.md`](docs/SECURITY.md) records a security audit of the database rules, probed as an anonymous user and as signed-in users (in French).
- **AI assistance**: I developed it with an AI coding assistant (Claude Code). [`CLAUDE.md`](CLAUDE.md) is its working brief (in French).

```
src/components/   one Vue component per screen (home, setup, play, reveal, end credits, profile, lobby…)
src/stores/       game loop, duel, competition, rooms, friends, profile, settings, rankings
src/lib/          Supabase client, turn timer, Letterboxd parsing, telemetry
supabase/*.sql    schema, security policies and functions, one file per feature
scripts/          ranking ingestion (Python)
tests/            Vitest
```

## Current status

The local duel works on [movieguesser.fr](https://movieguesser.fr). In December 2026, the Supabase project is offline. Until it is restored, sign-in, profiles, the competition and online play do not work, and the weekly ranking refresh is stopped.

## Run it locally

```bash
pnpm install
pnpm dev        # http://localhost:5173
pnpm typecheck
pnpm test
pnpm build      # -> dist/
```

Without a `.env.local` file, the app runs without accounts. To enable them:
1. create a Supabase project;
2. run the files in `supabase/` in its SQL editor;
3. copy `.env.example` to `.env.local` and fill in the project URL and its public (anon) key.

MovieGuesser is not affiliated with Letterboxd. Rankings and film data come from public Letterboxd pages.
