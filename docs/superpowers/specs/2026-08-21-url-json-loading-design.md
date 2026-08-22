# URL-based JSON loading design

## Goal

Let the host load a Jeopardy game from a public JSON URL. Keep the app static and dependency-free. Replace the text-based import and export controls with URL loading and file download controls.

## Chosen approach

Use the browser `fetch()` API to load the JSON file. This approach works with GitHub Pages and does not require a backend.

The other approaches add work that this app does not need:

- A GitHub-specific loader would limit the app to one hosting service.
- A proxy service could load servers that block browser requests, but it would add hosting and maintenance.

## Configuration controls

Replace the **Game JSON** text area with a single-line **Game JSON URL** field. The field accepts an absolute `http` or `https` URL.

The configuration screen has these actions:

- **Load from URL** fetches and loads the JSON file.
- **Download JSON** saves the current game as `jeopardy-game.json`.
- **Reset all game progress** keeps its current behavior.

Store the last URL in a separate browser-storage key. The URL is not part of the game JSON.

## Load behavior

When the host selects **Load from URL**, the app uses this sequence:

1. Validate the URL.
2. Show a loading status.
3. Fetch the URL without using a cached response.
4. Parse the response as JSON.
5. Normalize and validate the game with the existing import rules.
6. Save the game and render the board.

The app replaces the current game only after all steps succeed. A failed load does not change the current game or its saved progress.

A page reload restores the saved game and progress. It does not fetch the URL again. The host selects **Load from URL** to get a newer copy.

## Browser limits and errors

The remote server must allow browsers to read the file from the app's site. This browser rule is called Cross-Origin Resource Sharing, or CORS. A JSON file on the same GitHub Pages site works without a cross-origin request.

The app shows a clear status for these errors:

- The URL is missing or invalid.
- The server rejects the request or returns an error status.
- The browser blocks the request.
- The response is not valid JSON.
- The JSON does not match the Jeopardy game structure.

When the hosted app uses HTTPS, the JSON URL must also use HTTPS.

## Download behavior

**Download JSON** validates the configuration fields before it creates the file. The downloaded JSON keeps the existing game structure, used-clue state, and Final Jeopardy stage.

The data model does not change. Existing saved games and compatible JSON files continue to work.

## Accessibility and layout

The URL field has a visible label. All actions remain keyboard-accessible. On a narrow screen, the field and buttons fit the existing one-column configuration layout.

## Verification

Test these flows in a browser and check the browser console:

- Load the published Luciana game from its GitHub Pages URL.
- Reject a missing URL, an invalid URL, a missing file, invalid JSON, and an incompatible game structure.
- Keep the current game and progress after each failed load.
- Remember the last URL after a page reload without fetching it again.
- Download the current game and load the downloaded data from a hosted URL.
- Use clue selection, response reveal, tile reset, Final Jeopardy, configuration, full reset, and saved-game reload.
- Use the controls with a keyboard and on a narrow screen.
