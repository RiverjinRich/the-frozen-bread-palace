[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/RiverjinRich/the-frozen-bread-palace/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/RiverjinRich/the-frozen-bread-palace/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

# The Gilded Parlour

A tiny, original palace escape room that runs offline in a desktop browser.
One dim, gorgeous room — a half-shuttered window letting in a single shaft
of grey light, a marble fireplace, a vast tapestry, a gloomy portrait, a
tea table — and several things in it that are quietly wrong. The scene is a
realistic painted palace parlour; every object in it can be examined.

On the tea table sits a **frozen loaf of bread** with a golden key frozen
inside it. A knight in full armour guards the door. He has one rule, carved
before anyone's grandfather's time:

> **No bread shall pass.**

Carry the loaf past him and his sword falls. You wake at your last
checkpoint, and you think. That is the game.

## How to play

Open `game/index.html` in a desktop browser. No server, no network,
no build step. Mouse to explore and click; keyboard shortcuts:
`H` hint, `S` save, `L` load, `Esc` close, digits on the keypad.

- Click objects to examine them; some of them examine you back.
- Select an inventory item, then click where to use it.
- **Save / Load** buttons are up top. Milestones also autosave a
  **checkpoint**; death always returns you to it.
- The **Hint** button always knows the next sensible step.

## Puzzle outline (no full spoilers)

1. A number is woven into the tapestry in plain sight — count carefully.
2. Three brass dials guard a drawer: fire, a winding key, and a note.
3. The clock stopped at a very specific time, and only runs backwards.
4. Behind a painting, a keypad safe wants that same time of day.
5. Tongs, a lit fireplace, and a loaf that must thaw **twice** —
   warm bread is still bread, and he can smell it.
6. A wax seal, a match, a golden key, and a soldier who finally bows.

Expect jump scares: a portrait that comes too close, a cat, a reflection
in the window glass that stands too far behind you, a visor that gains
eyes after your first death, and a music box that occasionally plays a
wrong note on purpose. Or not on purpose. Hard to say.

## Tech

- `game/index.html` + `game/room.webp`: inline CSS/JS over a realistic
  painted room, with hover-glow hotspots, firelight and dust effects;
  WebAudio-synthesised sound and music box (no audio files). Plays offline
  from the `game/` folder with no network requests.
- `main.ts` (Node 22) copies the game and screenshots into `out/`.
- Save data lives in `localStorage` only. Nothing leaves the browser.

## License

MIT. All art, names, text and music are original to this entry.
