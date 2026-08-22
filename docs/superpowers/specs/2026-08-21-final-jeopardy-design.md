# Final Jeopardy design

## Goal

Add one optional Final Jeopardy clue to the existing static app. Keep the feature suitable for a one-time hosted game. Do not add contestants, scoring, wagers, a timer, or new dependencies.

## Chosen approach

Extend the existing clue overlay with a Final Jeopardy mode. This approach reuses the current clue and response UI and adds only the category-first stage.

The alternatives add more code without helping this game:

- A separate Final Jeopardy overlay would duplicate the existing overlay.
- An extra board tile would not give the category its own reveal stage.

## Game data

Add an optional `finalJeopardy` object to the game:

```json
{
  "category": "World Landmarks",
  "question": "This landmark was completed in Paris in 1889.",
  "answer": "What is the Eiffel Tower?",
  "stage": "category"
}
```

`stage` accepts `category`, `clue`, `response`, or `complete`. Browser storage and JSON export preserve the stage.

Existing saved games and JSON files can omit `finalJeopardy`. Three empty Final Jeopardy content fields also mean that no Final Jeopardy clue exists. The app rejects a configuration or JSON import that has only some content fields.

If the host changes any Final Jeopardy content, the stage returns to `category`. Changes to regular clues do not change the Final Jeopardy stage.

## Host flow

When Final Jeopardy is configured, a full-width section appears below the board. Its button has one of these labels:

- **Start Final Jeopardy** at the category stage.
- **Resume Final Jeopardy** at the clue or response stage.
- A complete status with **Reset Final Jeopardy** at the complete stage.

The host can start Final Jeopardy before all regular clues are used.

The overlay uses this sequence:

1. Show only the category and a **Reveal Clue** button.
2. Show the category, the clue, and a **Reveal Response** button.
3. Show the correct response.
4. When the host returns to the board from the response stage, mark Final Jeopardy complete.

**Back to Board** and Escape save the current stage. If the response is visible, these actions complete Final Jeopardy. A page reload opens the board and keeps a **Resume Final Jeopardy** button. The app does not open the overlay automatically.

## Configuration and reset behavior

The configuration screen always shows category, clue, and correct-response fields for Final Jeopardy. It does not have an enable checkbox.

**Reset Final Jeopardy** returns the stage to `category`. **Reset all game progress** resets both regular clues and Final Jeopardy. Neither action asks for confirmation.

The built-in default game includes one sample Final Jeopardy clue. Existing browser data stays unchanged.

## Error handling

The app keeps the current game when a JSON import is invalid. It shows a clear status message for an invalid game or partial Final Jeopardy content.

The configuration screen prevents the host from leaving it while only some Final Jeopardy fields have content. It shows the error near the Final Jeopardy editor.

## Accessibility and layout

All new controls use buttons and form labels. Escape returns to the board. Focus moves into the overlay when it opens and returns to the Final Jeopardy button when it closes.

The Final Jeopardy section and editor use one column on narrow screens.

## Verification

Test these flows in a browser and check the browser console:

- Start, reveal the clue, reveal the response, and complete Final Jeopardy.
- Leave at each stage, reload the page, and resume.
- Reset only Final Jeopardy and use the full reset.
- Edit all Final Jeopardy fields and reject partial content.
- Export and import each saved Final Jeopardy stage.
- Load an old JSON file without `finalJeopardy`.
- Use regular clues, answer reveal, tile reset, configuration, JSON load, and saved-game reload.
- Use the controls with a keyboard and on a narrow screen.
