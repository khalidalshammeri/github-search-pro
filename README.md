# GitHub Pro Search · باحث GitHub المحترف

A single-file GitHub search tool, Arabic (RTL) and English (LTR), that runs entirely in the browser.

**Live:** https://khalidalshammeri.github.io/github-search-pro/

## What it does

- Searches repositories, code, issues & pull requests, and users through the GitHub REST API
- **Top 10** newly created repositories — since yesterday, this week, or this month
- **Warning flags** read off the API (account name ending in a year, no language on a tiny repo, stars spiking with almost no forks, download wording with no code) and a **Check with Claude** button that copies a read-only audit prompt for the repo
- A popularity ring, favorites, repo comparison, a Ctrl+K command palette, and a light/dark theme

The popularity ring measures reach and activity. It is not a safety score.

## Running it

Open `index.html`. There is no build step and no dependency beyond Google Fonts.

## Your token

Signing in with a personal access token raises the rate limit from 10 to 30 searches a minute. The token is kept in your own browser's `localStorage` and is sent only to `api.github.com`. There is no server in this project.
