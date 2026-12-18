# JYO TUNE

A responsive music discovery PWA prototype. It combines publicly accessible search results from Apple's iTunes Search API and Audius API.

## Run locally

Serve this directory over HTTPS or localhost (for example, `npx serve .`). No API keys are required for the initial public search integrations.

## Current capabilities
- Combined iTunes and Audius search
- Track artwork, title, artist and source labels
- iTunes preview playback and Audius stream playback where available
- Mini-player, seek and pause controls
- Installable PWA shell and basic static asset caching

## Important limitations
- This does not contain every song from YouTube Music, JioSaavn, Spotify or other commercial catalogues.
- Public search APIs do not grant rights to full-length commercial playback.
- Browser audio may continue in the background on some devices, but reliable Android lock-screen controls and background playback require a native Android MediaSession/foreground media service and sources that permit it.
- Search results and streams depend on each provider's API availability, terms, region and catalogue.

## Next phase
Add a native Android wrapper/player with MediaSession, notification controls and compliant provider integrations. Do not proxy, scrape or rehost commercial music without permission.
