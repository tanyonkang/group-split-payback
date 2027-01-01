# Group Split & Payback

A single-file (`index.html`) group expense splitter and payback calculator built with zero backend dependencies. Add participants, log multi-currency expenses with live FX rates and manual overrides, simplify debts into the fewest transfers, and share a WhatsApp-ready summary or PNG card.

**Live Demo:** https://komorebi-split-payback.netlify.app/

## Features

- **Minimum-Transfer Settlement**: Aggregates net balances and computes the fewest transfers needed to settle up, with rounding transparency.
- **Real Multi-Currency & Live FX**: Converts expenses into a chosen settlement currency (default `MYR`) using live rates with caching, fallback support, `Refresh FX`, and explicit per-expense custom rate overrides.
- **Flexible Splitting & Filtering**: Supports partial-member splits, automatic keyword-based category icons, and click-to-filter member avatars.
- **WhatsApp-Ready Sharing**: One-click **Copy Summary** and **Save Image** PNG export.
- **Bilingual UI (`EN / 中文`)**: Instant interface switching while preserving user-entered trip, member, and expense names.
- **Offline Trip History**: Persists multiple trips and FX cache in `localStorage`, with demo data on first visit plus `New empty trip`, `Reset demo`, and `Clear all`.

## Tech Stack

- Pure HTML, CSS, and vanilla JavaScript in a single `index.html`
- `localStorage` for persistence and trip history
- Public FX endpoints with fallback and cache-busting refresh

## Deployment

Hosted as a static single-file app via Netlify (`https://komorebi-split-payback.netlify.app/`), connected to the `main` branch of this repository for automatic updates.

Designed by Komorebi Studio
