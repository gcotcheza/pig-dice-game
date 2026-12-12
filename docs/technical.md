# Pig Dice Game: technical reference

## Architecture

Pig Dice Game is a static site. A flat set of files is served as they are. There is no build step, package manager, server code, database, background job or test runner. All logic runs in the visitor's browser.

| Part | File | Job |
| --- | --- | --- |
| Page | `index.html` | Scoreboard, die, buttons and the rules panel. Loads the stylesheet and script. |
| Styles | `style.css` | Layout for small and wide screens, die cube, animations, state classes. |
| Game | `script.js` | One `PigGame` class that holds the state, applies the rules and draws the page. |
| Dice images | `dice-1.png` to `dice-6.png` | The six faces of the 3D die. |

There are no layers beyond this. The `PigGame` class mixes rules and drawing, grouped by comment into game logic, rendering, dice animation, celebration and storage.

```mermaid
flowchart LR
    B["Visitor's browser"] -->|"page, script, styles, dice images"| N["Host nginx"]
    N -->|"static files"| W["Static file directory"]
    B -->|"font request"| F["Google Fonts"]
    B <-->|"saved game state"| L["Browser local storage"]
```

## Runtime

The browser loads `index.html`, then `style.css` and `script.js` with a version query string (`?v=`) that is bumped by hand when they change. The script runs in strict mode and builds one `PigGame` at the bottom of the file. The constructor looks up the page elements by id, wires the events, then restores a saved game or starts a new one.

Per-player elements follow one naming rule: the same id with a `--0` or `--1` suffix. Visual state is driven by toggling CSS classes on existing elements, not by re-rendering the page.

## Data model

There is no server-side data. The game state is one object kept on the `PigGame` instance:

- scores, one per player
- history, the list of turn results per player (0 means a bust)
- turn total and number of rolls in the turn
- active player (0 or 1)
- playing flag (false once someone has won)
- target score
- names

A transient `rolling` flag blocks input during the die animation. It is not saved.

The state is written to the browser's local storage under the key `pigGame` as JSON, and read back on load. A save without a scores array or a playing flag is discarded. Missing optional fields get defaults. A save that fails to parse is removed.

## Routes and API

There is no API and no server route. The site is one page. The only network requests the page makes are for its own static files and the fonts. To see how the host maps the site to the directory, read the app's nginx configuration on the host.

## Integrations

- **Google Fonts.** The page loads the DM Sans and Playfair Display fonts from Google Fonts. If the request fails, the browser falls back to its default fonts and the game still works.
- **Hosting.** The files are served by the host's nginx from the deployed checkout. A merge to `main` does not publish by itself. The deploy runbook is `.claude/commands/deploy.md`.

## Background jobs

None. Timers in the browser only drive animation: the die spin, the bust flash, and the confetti and fireworks on a canvas.

## Configuration

There is no environment configuration, no secrets and no feature flags. The few tunable values are constants in `script.js`:

- the roll animation length and number of revolutions (`ROLL_DURATION_MS`, `ROLL_REVOLUTIONS`)
- the die face orientations (`FACE_ROTATIONS`)
- the default target, 100, and its allowed range, 10 to 999
- the number of history items shown and streak dots shown
- the confetti and firework counts

The page also carries the minimum and maximum of the target field in `index.html`, which must match the script.

## Commands

There is no build or test command. To run it locally, open `index.html` in a browser, or serve the directory with any static file server. `.prettierrc` holds the formatting style for manual use.
