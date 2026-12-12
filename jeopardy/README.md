# Jeopardy Board

A configurable, TV-style Jeopardy board built as a single static HTML page.

## Run locally

Open `index.html` in a browser.

## Deploy

This is a static site and can be hosted on GitHub Pages, Netlify, Vercel, S3, or any ordinary web server.

## Features

- Configurable categories, clues, answers, and values
- Browser-local game persistence
- JSON loading from a public URL
- JSON file download
- Used-clue tracking
- Per-tile reset button for restoring an answered clue
- Synthesized sound effects (tile whoosh, Daily Double fanfare, answer chime, Final Jeopardy think loop) with a mute button that is remembered in the browser
- 3D flip animation when a clue opens (skipped when the system asks for reduced motion)
- Board scales to fit the window, with the Final Jeopardy bar always visible
- Floating gear icon in the bottom-right corner opens the configuration screen
- Optional Final Jeopardy category, clue, and correct response
- Saved Final Jeopardy reveal progress

## JSON files

The configuration screen loads a compatible game from a public HTTP or HTTPS URL. If the app uses HTTPS, the JSON URL must also use HTTPS. The remote server must allow browser requests through Cross-Origin Resource Sharing, or CORS. A JSON file on the same GitHub Pages site works without a cross-origin request.

The app remembers the last URL. A page reload restores the saved game and progress without fetching the URL again. Select **Load from URL** to fetch a newer copy.

Select **Download JSON** to save the current game as `jeopardy-game.json`.

## Final Jeopardy

The configuration screen always shows the three Final Jeopardy fields. Leave all three fields empty if the game does not use Final Jeopardy.

When Final Jeopardy is configured, its start button appears below the board. The host reveals the category, the clue, and the correct response in separate steps. The app saves the current step in browser storage and in exported JSON.
