# 💣 RHYME BOMB — Defuse it with a rhyme

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

A small, complete word game for the make.fun bounty
**"Build a Word Game People Want to Play"**.
One file, zero setup, zero network — open `index.html` in any browser and play.

## How to play

1. A bomb ticks down and shows a word, e.g. **LIGHT**.
2. Type **any word that rhymes with it** — NIGHT, BRIGHT, KITE — and press
   Enter (or hit DEFUSE). The bomb is defused and the next one arms.
3. Every bomb is faster than the last: the fuse shortens as your level rises.
4. You have **3 wires**. A bomb that explodes cuts one wire. Lose all three
   and the game is over.
5. **No repeats**: each word works only once per game. Your vocabulary is
   your ammo — all 211 words across 20 rhyme families are fair game.

## Scoring

- Each defusal scores **word length × 10** points.
- **Streak multiplier**: ×2 from a 3-defusal streak, ×3 from 5+.
- Longer, rarer rhymes are worth more, so reaching for SPLAT over CAT pays.
- Your best score is saved on your device (localStorage).

## Controls

| Input | Action |
|---|---|
| Type + Enter | Submit a rhyme |
| 💡 Hint (3 per game) | Reveals the first letter of a valid rhyme |
| 🔊 button | Mute / unmute the beeps |
| Give up | End the run early |

Difficulty: **Chill (15s fuse) / Classic (10s) / Blitz (7s)** — pick on the
start screen. Fuse floor is 4s no matter the level.

## The wordplay at its heart

Most word games ask you to *find* words. RHYME BOMB asks you to *hear*
them: under a ticking fuse you have to reach into the sound of a word, not
its spelling. LIGHT and KITE look nothing alike — they only rhyme — so the
game rewards phonetic thinking over pattern-matching. The no-repeat rule
turns your own vocabulary into a depleting resource: the easy rhymes go
first, and every bomb after that forces you one shelf deeper into the
rhyme family. That tension — sound vs. spelling, speed vs. recall — is the
whole game.

## Files

- `index.html` — the entire game: markup, styling and logic in one file.
  No external assets, fonts, libraries or network calls.
- `README.md` — this file.

## Run it

```sh
# Option 1: just double-click index.html
# Option 2: serve locally
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

## Local verification

Pure game logic (rhyme validation, scoring, fuse, timeouts) is written
DOM-free at the top of the `<script>` block, so it can be tested headlessly:

```sh
node --check <(extract the script)   # syntax check
node test-game.mjs                    # headless logic tests (see STATUS.md)
```
