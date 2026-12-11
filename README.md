# Lyrics Finder

Search song lyrics by artist + title, or browse artists A–Z. One self-contained `index.html` — no frameworks, no build step.

Based on [Lyrics-Finder](https://github.com/bocaletto-luca/Lyrics-Finder) by Bocaletto Luca (GPL-3.0, see LICENSE). Data: lyrics.ovh and MusicBrainz.

## Use on your phone
- **Easiest:** host the folder on GitHub Pages / Cloudflare Pages / Netlify, open the link, then *Add to Home Screen* (installs as an app, works as a PWA).
- Or open `index.html` directly from your file manager in Chrome/Safari (search and browse work; install/offline needs https hosting).

## What changed vs. the original
- Removed the untrusted third-party CORS proxy (MusicBrainz supports CORS directly).
- Fixed XSS: lyrics, artist and song names are rendered as text, never as HTML; no inline `onclick` string-building.
- Added a Content-Security-Policy limiting network access to lyrics.ovh and musicbrainz.org only.
- Removed Bootstrap/CDN dependency (no supply-chain risk, loads faster).
- Lyrics reader opens instantly with a loading state, supports the phone Back button, font size, copy.
- Timeouts, cancel of stale requests, MusicBrainz rate-limit queue, retry buttons, friendly errors.
- Fixed A–Z listing (original matched any word in a name, e.g. "The Beatles" under T) and added "load more" + filter.
- Responsive dark/light UI with safe-area support for notched phones.
