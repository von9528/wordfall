# Wordfall

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/von9528/wordfall/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/von9528/wordfall/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

**Wordfall** — letters rain from the sky. Catch them, spell words, don't let a
single letter touch the ground.

- **Catch:** press a letter key (or tap a falling tile) to catch it into your word tray.
- **Spell:** submit real words of 3+ letters with Enter. Longer words score more.
- **Combo:** words in a row multiply your points; a miss resets the combo.
- **Lives:** 3 lives — a letter that lands costs one. Golden letters are worth double.
- **Levels:** every 5 words the rain falls faster.
- **Extras:** particles, sound effects (WebAudio, speaker button to mute), pause (Esc),
  local high score, game-over stats (words, longest word, best combo, level).

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080. Or just open `game/index.html` in a desktop
browser — the game is a single self-contained page with no build step and no
network requests.

## Layout

- `game/index.html` — the complete game (HTML + CSS + JS in one file)
- `main.ts` — the make.fun entry program: copies `game/` and `screenshots/`
  to the output directory and writes `dossier.json`
- `screenshots/` — start screen, gameplay, game over (the first is the cover)
- `vendor/makefun-game.ts` — the make.fun dossier library, unchanged
- `serve.ts` — tiny static server for local play

---

<sub>Entered on [make.fun](https://make.fun/?ref=gentle-beacon-64-4866&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>
