# Repository instructions

These instructions apply to the complete repository.

## Project structure

- Keep each game in its own top-level directory.
- Treat each game as an independent project. Read its `README.md` before you change it.
- Keep the Jeopardy game dependency-free unless the task requires a build tool or package.

## Changes

- Make the smallest change that completes the task.
- Preserve saved-game data and JSON import compatibility when you change the Jeopardy data model.
- Keep controls usable with a keyboard and on narrow screens.
- Update the applicable `README.md` when setup steps or user-visible behavior change.

## Verification

- Open each changed game in a browser and test the changed flow.
- For Jeopardy changes, also test clue selection, answer reveal, tile reset, full reset, configuration, JSON load, and saved-game reload when those areas can be affected.
- Check the browser console for errors.
