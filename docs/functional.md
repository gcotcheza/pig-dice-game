# Pig Dice Game: functional reference

Pig Dice Game is a two-player dice game that runs in the browser. Two people share one screen and take turns. The first to reach the target score wins. There are no accounts and no server logic. This page says what each feature does and which rules it enforces.

## Taking a turn (roll and hold)

**Who and why.** The two players at the screen. A turn is a push-your-luck choice: roll again for more points, or bank what you have.

**How it works.**

1. The active player is marked on the scoreboard. The "Turn" label (small screens) shows their name.
2. The player presses **Roll** (or the `R` key). The 3D die spins for under a second and lands on a number from 1 to 6.
3. On any number from 2 to 6, the number is added to the turn total, shown as "Current". A dot is added to the streak display, up to 8 dots.
4. The player can roll again, or press **Hold** (or the `H` key).
5. On Hold, the turn total is added to the player's score, the turn total goes back to 0, and the other player becomes active.
6. On a 1, the player loses the turn total, the player's box flashes, and the other player becomes active.

```mermaid
sequenceDiagram
    actor P as "Active player"
    participant G as "Game in the browser"
    P->>G: "Roll"
    G->>G: "Pick 1 to 6, spin the die"
    alt "Rolled 2 to 6"
        G-->>P: "Add to Current, show streak dot"
        P->>G: "Hold"
        G-->>P: "Add Current to score, other player's turn"
    else "Rolled 1"
        G-->>P: "Bust, Current lost, other player's turn"
    end
```

**Rules enforced.**

- A roll of 1 gives no points for the turn. The turn history shows it as "Bust".
- A banked turn shows in the history as the points added, for example "+14".
- Hold does nothing until the player has rolled at least once in the turn, so a player cannot bank 0 and skip.
- Roll and Hold are both disabled while the die is spinning, and after the game is won.
- The history under each name keeps the last 5 turns.

**Limits and edge cases.**

- The die is chosen by the browser's random number generator. There is no way to replay or fix a roll.
- On a small screen the "Current" total sits under the die. On a wide screen it sits inside the active player's box.

## Winning a game

**Who and why.** Both players. It ends the game and marks the winner.

**How it works.** When Hold brings a score to the target or above, the game stops. The winner's box is highlighted, the turn label reads "<name> wins!", and confetti and fireworks play on the screen. Roll and Hold stay disabled until a new game starts.

```mermaid
sequenceDiagram
    actor P as "Active player"
    participant G as "Game in the browser"
    P->>G: "Hold"
    G->>G: "Add Current to score"
    alt "Score reaches target"
        G-->>P: "Highlight winner, show name wins, play confetti"
    else "Score below target"
        G-->>P: "Other player's turn"
    end
```

**Rules enforced.**

- The sentence shown is the winner's name followed by "wins!". If the name is empty, "Player 1" or "Player 2" is used.
- Only Hold can win. A player cannot win by rolling.
- The game ends at "target or above", so a score can pass the target.

**Limits and edge cases.** The progress bar under each score (small screens) fills to 100 percent and never beyond it.

## Starting a new game

**Who and why.** Either player, to reset the scores and play again.

**How it works.** Press **New game** (wide screens), **New Game** in the settings panel (small screens), or the `N` key. Scores, turn total, history and the winner highlight reset, confetti stops, and Player 1 starts. The names and target typed in the fields are kept.

**Rules enforced.**

- The new game uses the target currently in the "First to" field.
- If the target field is empty or not a number, the target is 100.

**Limits and edge cases.** New game has no confirmation. A game in progress is lost as soon as it is pressed.

## Player names

**Who and why.** Each player, so the scoreboard and the turn label show who is who.

**How it works.** Each name is a text box on the scoreboard, starting as "Player 1" and "Player 2". Typing changes the turn label at once. Pressing Enter leaves the box. The name is saved when the change is committed.

**Rules enforced.**

- A name can hold at most 12 characters.
- A name left empty falls back to "Player 1" or "Player 2".

**Limits and edge cases.** The `R`, `H` and `N` keys are ignored while the cursor is in a name box, so typing a name does not roll the die.

## Target score

**Who and why.** The players, to make a game shorter or longer.

**How it works.** The "First to" number field sets the score needed to win. It starts at 100. On small screens it is in the settings panel. There is one setting, kept the same in both places.

**Rules enforced.**

- The target is clamped to 10 to 999. A value outside that range is moved to the nearest limit. A value that is not a number becomes 100.
- Once a game has started (any score, turn total or history), the field is disabled so the target cannot change mid-game.
- The field unlocks when a new game starts.

**Limits and edge cases.** The browser's own number arrows are the only hint of the range. No message is shown when a value is moved.

## Rules and settings panel

**Who and why.** Anyone who wants to read the rules, or, on small screens, reach New Game and the target.

**How it works.** Press **Rules** (wide screens) or the gear button (small screens). A panel opens over the board. Close it with the x button, a click on the dark area, or the `Escape` key. On small screens the panel also holds New Game and "First to".

The rules text the panel shows:

- "Each turn, a player repeatedly rolls a die until either a 1 is rolled or the player decides to "hold":"
- "If the player rolls a 1, they score nothing and it becomes the next player's turn."
- "If the player rolls any other number, it is added to their turn total and the player's turn continues."
- "If a player chooses to "hold", their turn total is added to their score, and it becomes the next player's turn."
- "The first player to reach the target score wins."

**Limits and edge cases.** While the panel is open the `R`, `H` and `N` keys do nothing. Only `Escape` works.

## Keyboard shortcuts

**Who and why.** Players who want to play without the mouse. The footer shows the hints "R Roll", "H Hold" and "N New".

**Rules enforced.**

- `R` rolls, `H` holds, `N` starts a new game. Case does not matter.
- Nothing happens when Ctrl, Cmd or Alt is held, so browser shortcuts such as Ctrl+N are left alone.
- Nothing happens while the cursor is in a text or number field, or while the rules panel is open.
- `Escape` closes the rules panel.

## Saved game

**Who and why.** A player who closes or reloads the page and expects the game to still be there.

**How it works.** After every roll, hold, new game and name or target change, the whole game is saved in the browser's local storage. On the next visit the game is restored exactly: scores, turn total, history, whose turn, names, target, and a finished game.

**Rules enforced.**

- A saved game that cannot be read, or that lacks the scores or the playing flag, is ignored and a fresh game starts.
- A save that cannot be parsed is removed.

**Limits and edge cases.**

- The save lives in one browser on one device. Another browser, a private window or cleared site data starts a fresh game.
- Nothing is sent to a server. The two players share one browser.
- A die roll cut off by closing the page is not counted, because the result is only applied when the die lands.
