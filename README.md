# WatchlistPicker

Finds which films on a Letterboxd watchlist are streaming in Turkey — built with Next.js, TypeScript and The Movie Database (TMDB) API.

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs)
[![Live demo](https://img.shields.io/badge/demo-live-brightgreen)](https://watchlist-picker-lime.vercel.app)

## Overview

A Letterboxd watchlist shows which films you want to see, but not where you can watch them.
WatchlistPicker is a **full-stack Next.js** app: a **TypeScript** Representational State Transfer (**REST**) API route scrapes a user's public watchlist, enriches each film through the **TMDB API**, and streams progress to a **React** UI with **Server-Sent Events (SSE)**.
The result is a sortable, filterable table of the watchlist with streaming platforms for Turkey, and a button that picks a random film.

## Demo

Live: https://watchlist-picker-lime.vercel.app

![WatchlistPicker demo](docs/demo.png)

## Features

- **Extracts** film links from paginated watchlist pages with **cheerio** (web scraping, data extraction).
- **Integrates** the **TMDB API** for runtime, rating, popularity, genres, posters and streaming providers in Turkey.
- **Streams** live progress (current film, poster, percentage) to the browser via **SSE**, and stops work when the client disconnects.
- **Caches** each user's watchlist in **IndexedDB** for 7 days to skip repeat scraping.
- **Filters** by year, runtime, platform, genre, rating and popularity; searches, sorts and picks a random film.
- **Exports** the current list to an Excel (`.xlsx`) file.
- **Renders** a responsive **Material UI** interface with light and dark mode.

## Tech Stack

| Layer    | Technologies                                                          |
| -------- | --------------------------------------------------------------------- |
| Frontend | Next.js 15 (Pages Router), React 19, TypeScript, Material UI, Emotion |
| Backend  | Node.js, Next.js API routes (REST), Server-Sent Events                |
| Data     | Web scraping (axios, cheerio), TMDB API, IndexedDB (idb-keyval)       |
| Export   | SheetJS (xlsx), file-saver                                            |

## Architecture

```mermaid
flowchart LR
  UI[React UI] -- username --> Cache{"Cached in IndexedDB (under 7 days)?"}
  Cache -- yes --> Table[Watchlist table]
  Cache -- no --> API["GET /api/v1/progress/:username"]
  API -- scrape pages --> LB[Letterboxd watchlist]
  API -- film details + providers --> TMDB[TMDB API]
  API -- SSE progress + results --> Table
```

1. The API route collects film links from each watchlist page, then reads each film's TMDB ID.
2. For every film it requests details and Turkish watch providers from TMDB, waiting 1 second between requests.
3. It sends a `movie` event per film and a final `done` event with all results; the client caches them.

## Getting Started

**Prerequisites:** Node.js 18.18+ and npm, plus a TMDB API key ([themoviedb.org](https://www.themoviedb.org/settings/api)).

```bash
git clone https://github.com/yunuskrt/watchlist-picker.git
cd watchlist-picker
npm install
```

Copy the example file and fill in the values:

```bash
cp .env.example .env
```

| Variable                        | Purpose                                          |
| ------------------------------- | ------------------------------------------------ |
| `NEXT_PUBLIC_BASE_URL`          | Base URL of the Letterboxd website               |
| `NEXT_PUBLIC_MAX_PAGES`         | Maximum watchlist pages to scrape (default `10`) |
| `NEXT_PUBLIC_TMDB_API_BASE_URL` | Base URL of the TMDB API (v3)                    |
| `NEXT_PUBLIC_TMDB_API_KEY`      | Your TMDB API key                                |
| `NEXT_PUBLIC_IMAGE_BASE_URL`    | TMDB image base URL used for posters             |

Run:

```bash
npm run dev        # development server on http://localhost:3000
npm run build      # production build
npm start          # serve the production build
npm run lint       # lint with next lint
```

## Usage

Open the app, enter a Letterboxd username and select **Continue**. Or call the API directly:

```bash
curl -N http://localhost:3000/api/v1/progress/<username>
```

The response is an SSE stream of `movie` events (progress), then one `done` event with the film list, or an `error` event.

## Project Structure

```
components/   UI parts: table, filter drawer, app bars, movie card
context/      theme provider (light/dark mode)
pages/        Next.js pages and API route (api/v1/progress/[username].ts)
utils/        constants, types, helpers (sorting, caching, Excel export)
views/        screens: username form, loading progress, watchlist
public/       platform logos and icons
```

## Responsible Use

The scraper reads public pages only and waits 1 second between requests. Respect the source site's terms and robots.txt, and keep request volume low.

## Roadmap

- Add unit tests for helpers and the API route.
- Shorten load time for large watchlists (throttling adds at least 1 second per film today).
- Add logos and filter options for more providers TMDB returns (e.g. HBO Max).

## Author

Built by **Yunus Kerestecioglu** — [GitHub](https://github.com/yunuskrt)
