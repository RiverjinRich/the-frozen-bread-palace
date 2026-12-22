# Dossier — The Gilded Parlour

## Concept

A dim European palace parlour, painted in a realistic style: a
half-shuttered window admitting one shaft of grey light full of dust, a
marble fireplace, a vast tapestry, a gloomy portrait, a gilt mantel
clock, a tea table — gorgeous and cozy on the surface, quietly wrong
underneath. The portrait comes too close and whispers; after the fire
is lit a dark tear runs down its cheek, and after your first death its
mouth rearranges itself. The knight's visor gains faint glowing eyes.
Your reflection in the window glass stands too far behind you. Whispered
text drifts at the edge of hearing, and a sparse original music-box loop
(WebAudio) occasionally plays a wrong note.

The core mechanic is a single, legible rule: **a golden key is frozen
inside a hard loaf of bread, and the knight in full armour by the door will
cut down anyone who tries to pass carrying bread.** Death is dramatic
but not gory (sword swing, slash streak, red vignette, fade) and always
restores the last checkpoint, so the player must think: the key has to
travel without its bread.

## How each bounty requirement is met

- **One room in a single frame** — the whole parlour is one fixed SVG
  scene: fireplace, portrait, tapestry, desk, clock, mirror, painting,
  safe, soldier, door, sofa, tea table, chandelier. No scrolling, no
  room changes.
- **Two or three locks** — three, interlocked: (1) a drawer with three
  rotating brass dials, (2) a wall safe with a four-digit keypad hidden
  behind a painting that only slides after the clock is wound, and
  (3) the palace door itself, plugged with a red wax seal over a golden
  lock. The soldier is effectively a fourth, ambulatory lock.
- **A clue hidden in plain sight** — the drawer combination is woven
  into the tapestry border the whole time: four stars, one crown, six
  roses. The safe code is likewise on display: the stopped clock and
  the teapot engraving both insist on twenty-five past eight.
- **A keypad or dial** — both: clickable rotating dials on the drawer
  and a full keypad modal for the safe (mouse and keyboard digits).
- **An inventory** — a persistent inventory bar with drawn item icons,
  selection state, examine-on-second-click, and use-on-object logic.
- **Offline desktop browser, mouse + keyboard** — one self-contained
  HTML file, inline CSS/JS/SVG, synthesised audio, zero network
  requests. Keyboard: H/S/L/Esc and keypad digits.
- **Original art and names** — every shape is hand-placed SVG; the
  parlour, Duchess, weaver and guard are invented for this entry.

## Puzzle chain (interlocking, hinted at every step)

1. Count the tapestry border (4 stars, 1 crown, 6 roses) → drawer
   dials **416** → matches, brass winding key, weaver's note (lore 1:
   "wind time backwards").
2. Light the fireplace with the matches (the portrait gains a tear
   streak; the room warms).
3. Wind the clock with the winding key — it only turns the wrong way;
   the second hand ticks backwards and a clockwork latch behind the
   landscape painting releases. Before this, the painting will not move.
4. Slide the painting → wall safe. Keypad code **0825**, from the
   stopped clock and the teapot's engraving ("tea at twenty-five past
   eight"). Inside: brass tongs and the guard's-rule note (lore 2:
   "warm bread is still bread; he can smell it").
5. Take the frozen loaf. Try the door → sword death → checkpoint
   restore; afterwards the soldier's visor is darkness with two faint
   glowing eyes, and the portrait grins.
6. Thaw the loaf at the lit fireplace, held in the tongs — **stage
   one** only half-thaws it. The half-thawed loaf smells of butter;
   approaching the soldier with it makes his helmet sniff and his sword
   twitch, and carrying it to the door still kills you.
7. Thaw **stage two** → the golden key comes free, breadless.
8. The door lock is plugged with a red wax seal: melt it with a match,
   then turn the key. The soldier lowers his sword and bows. Ending
   screen shows time and deaths.

Red herring: a jeweled egg on the mantel opens by itself and confidently
offers the wrong code ("1234. Trust me."). Second/third scares beyond
the sword: the portrait's eyes and whisper, a cat erupting from the
sofa cushions, chandelier flicker with a too-tall soldier shadow, and
the lagging mirror.

## Save / checkpoint system

- **Autosave checkpoints** at every milestone (drawer opened, fire lit,
  clock wound, safe revealed/opened, loaf taken, half-thawed, key
  freed, wax melted), stored in `localStorage`.
- **Manual Save / Load** buttons (and `S` / `L` keys) with a separate
  save slot.
- **Death** restores the last checkpoint while preserving the death
  count and the player's hard-won knowledge that the soldier checks
  for bread.
- A contextual **Hint** button always describes the next sensible step,
  so the longer chain stays solvable without a walkthrough.

## Structure

- `game/index.html` — the complete game (scene, logic, audio, saves).
- `main.ts` — Node 22 entry that copies the game + screenshots to `out/`
  (`node main.ts --list` to inspect).
- `screenshots/` — real captures of the running game: the room, the
  keypad safe, the half-thawed loaf by the fire with the visored
  soldier watching, and the escape ending.
- `README.md` — how to play and a spoiler-light outline.
