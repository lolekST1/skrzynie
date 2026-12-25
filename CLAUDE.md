# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**Gierki** — a single-file HTML5 mini-game hub in Polish for a small child (~3 y.o.). The
opening screen (`#hub`) is a menu of thirty cards in five groups, leading to thirty mini-games; a 🏠 button in
each game returns to the hub. All games share one juice toolkit (Web Audio sounds, canvas
confetti/sparks, screen flash, `navigator.vibrate`, and `pl-PL` speech via the Web Speech API).

**Age presets & difficulty levels.** The hub has a "Ile lat ma gracz?" row (`.agechip`
3 / 6 / 9 years, `sk_age`). `applyAge()` silently presses one difficulty chip in every game
(`AGE_PRESETS[age].chips`, dispatched while the global `quiet` flag mutes `tone()`/`buzz()`)
and sets the paint brush. Each game keeps its own chip row (`.sizes`) for fine-tuning. Presets:

| game | 3 y. | 6 y. | 9 y. |
|---|---|---|---|
| PUZZLE (`.szchip`) | 2×2 | 3×3 | 4×4 (also 3×2, 5×5) |
| PARY (`.mzchip`) | 3×2 | 4×3 | 5×4 (also 2×2, 4×4) |
| CO SŁYSZYSZ? / CIENIE | 2 | 4 | 6 |
| POLICZ! (`.czchip`) | do 3 | do 10 | ➕➖ within 20 (`data-n="20"`) |
| CO NIE PASUJE? (`.ozchip`) | 2×2 | 3×3 | 5×5 — 4×4+ uses look-alike pairs (`ODD_ALIKE`) |
| KOLORY (`.szcchip`) | 2 | 4 | 🧠 Napisy (`data-n="0"`, Stroop: pick the INK colour) |
| BĄBELKI (`.bzchip`, `sk_bubble`) | 🐢 slow/big | 🐇 | 🚀 fast + "catch only X" |
| PIANINO (`.pnchip`, `sk_piano`) | free play | ⭐ melody, next key glows | 🌟 tune is played first, glow after 2.2 s idle |
| MALOWANIE (`.brush`, `sk_brush`) | thick | medium | thin |
| STUKANKA (`.wzchip`, `sk_whack`) | 🐢 | 🐇 | 🚀 + 💣 (tapping one costs a point) |
| LABIRYNT (`.mlchip`, `sk_maze`) | 1 (slalom) | 3 | 5 |
| ŚWIATŁA (`.smchip`, `sk_simon_lv`) | 🐢 4 pads | 🐇 4 pads | 🚀 6 pads, fast |
| POTWOREK (`.mochip`, `sk_monster`) | 1 item | 2 kinds, 1–3 of each | 3–4 kinds, order hides after ~4 s |
| POCIĄG (`.tnchip`, `sk_train`) | ABAB | ABC / AAB / ABB / AABB | number sequences, gap anywhere |
| MATRIOSZKI (`.dlchip`, `sk_doll`) | 3 sizes | 5 sizes, up or down | 5 equal dolls with numbers to 60 |
| GWIAZDKI (`.stchip`, `sk_stars`) | 4–7 stars, next one glows | 10–12 | 12–16, counting by twos |
| LITERKI (`.ltchip`, `sk_letter`) | missing first letter | 3–4 letter words | 5–7 letters + 2 spare |
| ŻABKA (`.fgchip`, `sk_frog`) | hop along, one tap = one syllable | choose 1–3 syllables | choose 2–5 |
| SKLEPIK (`.spchip`, `sk_shop`) | 1 zł coins, price ≤ 4 | 1/2/5 zł, price ≤ 10 | notes too, prices < 50, or give change |
| LUSTRO (`.mrchip`, `sk_mirror`) | 4×4 | 6×6 | 8×8 + choose the colour |
| ROBOCIK (`.rbchip`, `sk_robot`) | arrows move at once, 3×3 | arrow program, 4×4 + rocks | 5×5, battery first |
| KOSZYK (`.bkchip`, `sk_basket`) | slow, only fruit | skip non-fruit | a named group; a wrong catch costs one |
| ZEGAR (`.ckchip`, `sk_clock`) | full hours, one hand | + half hours | both hands, 5-minute steps, 24 h |
| CO ZNIKNĘŁO? (`.vnchip`, `sk_vanish`) | 3 pictures | 5 | 8, the rest gets shuffled |
| RYMY (`.rmchip`, `sk_rhyme`) | 2 choices | 3 choices | find the rhyming pair among 5 |
| WIEŻA (`.twchip`, `sk_tower`) | 5 floors, slow | 7 | 10, fast and precise |
| RURKI (`.ppchip`, `sk_pipes`) | 3×3, only needed pipes | 4×4 + spare pipes | 5×5 |

SKRZYNIE (speech therapy, parent-driven) and ZDRAPKA (sensory) have no levels.

Mini-games:
- **SKRZYNIE** (`#chestGame`) — the original speech-therapy game. The player picks Polish
  phonemes (SZ, Ż, CZ, S, Z, C, R, L, K, G, P, B, T, D, F, W) and where the phoneme should sit
  in the word (POCZĄTEK / ŚRODEK / KONIEC), then taps a colorful treasure chest **3 times** to
  open it. Each chest rewards a word+emoji practising the chosen phoneme; the phoneme is
  highlighted in yellow and the phone speaks the word aloud.
- **PUZZLE** (`#puzzleGame`) — a tap-to-swap jigsaw of one big emoji sliced into a grid.
  Selectable piece count via chips: **2×2 / 3×2 / 3×3** (cols×rows). Tap two cells to swap;
  when every piece is home it celebrates and speaks the picture's word. A target thumbnail
  shows the goal. Pieces are rendered by clipping an oversized emoji (`.pzInner` translated
  inside an `overflow:hidden` `.pzCell`).
- **ZDRAPKA** (`#scratchGame`) — a scratch-off card. A silver canvas foil covers a big
  emoji+word; dragging erases it (`destination-out`). When ~70% is uncovered it auto-reveals,
  celebrates and speaks the word.
- **PARY** (`#memoryGame`) — a memory / matching game. Cards flip on tap (CSS 3D `rotateY`);
  find two identical emoji. Selectable board via chips **2×2 / 3×2 / 4×3** (`sk_memory`).
  A matched pair locks face-up (sparks + speech); all pairs → celebrate. A brief `mem.lock`
  holds input only during the mismatch flip-back (not a per-tap cooldown).
- **CO SŁYSZYSZ?** (`#listenGame`) — listen-and-point. The phone speaks a word; the child taps
  the matching emoji among **2 / 3 / 4** choices (`sk_listen`). A 🔊 button repeats the word;
  wrong taps shake + gently re-speak with no penalty; correct → celebrate + advance.
- **BĄBELKI** (`#bubbleGame`) — endless bubble-pop. Emoji bubbles rise (rAF loop, DOM nodes in
  `#bubField`); tapping pops them (confetti + tone + counter). The loop self-stops when
  `current !== 'bubble'`, so it pauses on 🏠 and restarts on re-entry.
- **CIENIE** (`#shadowGame`) — shadow matching. A big black silhouette (an emoji rendered with
  `filter: brightness(0)`) sits above **2 / 3 / 4** colorful emoji tiles (`sk_shadow`); the
  child taps the one whose shape matches. Correct → the silhouette regains its colours,
  celebrate + speech + advance; wrong taps shake with no penalty. Mirrors CO SŁYSZYSZ?'s
  solve/advance flow (600 ms grace).
- **PIANINO** (`#pianoGame`) — free-play animal piano. Eight rainbow keys (C-major octave, an
  animal emoji on each) play a `tone()` note on press; a pressed finger sliding across keys
  glissandos — the finger is tracked with `document.elementFromPoint` on `pointermove` (touch
  captures the pointer to the first key, so `pointerover` can't be used). Sparks/confetti spawn
  at the finger, not the key centre. No win state; keys are built once (`pianoBuilt`).
- **MALOWANIE** (`#paintGame`) — finger painting. Drag on `#paintCanvas` to draw thick round
  strokes; a palette of color swatches picks the brush, 🌈 gives a hue-cycling rainbow brush,
  🧽 clears. Canvas uses `devicePixelRatio` scaling and `touch-action:none`; `paintSize()`
  refits on resize while preserving the drawing (snapshot → redraw). Chosen color persists
  (`sk_paint`). No win state.
- **STUKANKA** (`#whackGame`) — whack-a-mole. Six dirt holes (`.wmHole`); a picture emoji pops
  up (`.wmMole` translated) for ~0.9–1.7 s, tap it before it hides for a point (`#whackCount`).
  A self-scheduling `whackTick` timer pops random free holes and stops when `current !== 'whack'`.
  No win state.
- **POLICZ!** (`#countGame`) — counting. Shows N copies of one emoji; child taps the matching
  digit among 1..max buttons. Max **3 / 5** via chips (`sk_liczby`). Correct → celebrate + speaks
  the Polish number word (`NUM_WORDS`) + advance; wrong shakes with no penalty.
- **CO NIE PASUJE?** (`#oddGame`) — odd-one-out. A grid of one repeated emoji with a single
  different tile; tap the different one. Grid **2×2 / 3×2 / 3×3** via chips (`sk_odd`). Mirrors
  the solve/advance + speech flow (says the odd picture's word).
- **KOLORY** (`#sortGame`) — colour sorting. A varied emoji **shape** in one colour appears
  (heart/circle/square/object from `SORT_COLORS[i].ems`); tap the basket of the matching colour
  among **2 / 3 / 4** (`sk_sort`). Correct → celebrate + speaks the colour name + advance; wrong
  shakes. Emoji are picked to be strongly single-coloured so the colour reads clearly.
- **LABIRYNT** (`#mazeGame`) — trace-to-goal. Level 1 is the two-hedge slalom; levels 2–5 are
  freshly generated perfect mazes (`mazeCarve()`, iterative DFS backtracker) of
  `MAZE_LV[lv]` = [short, long] cells (2×3, 3×5, 5×7, 7×10; the long side follows the screen).
  Start = random left-column cell, goal = the right-column cell farthest by BFS. Walls are line
  segments (`maze.walls` `{x1,y1,x2,y2}`, thickness `maze.t`); `mazeBlocked()` samples the whole
  finger move so fast swipes can't tunnel. A stroke must begin near 🐭; touching a hedge stops 🐭
  there (buzz, no reset); 🐭 follows the finger and the trail is redrawn on top. Markers
  (`.mazeMark`) scale with the cell size. The finish is generous and drawn as a soft yellow
  zone: `mazeAtGoal()` = anywhere in the cheese's whole cell (grid levels) or within `goalR`
  (level 1: max(52 px, 17% of width)); it's checked on pointerdown, every move, a move stopped
  by a wall, and pointerup. Don't let the zone cross a wall into a neighbouring cell.
- **ŚWIATŁA** (`#simonGame`) — Simon. Four colour pads flash a growing sequence with tones
  (`SIMON_COLORS`/`SIMON_TONES`); child repeats it. Correct round → celebrate + sequence grows;
  a mistake is toddler-forgiving (gentle buzz, replays the same sequence — no game over). Best
  length persists (`sk_simon`).
- **POTWOREK** (`#monsterGame`) — feed the monster exactly what its speech bubble asks for: drag
  food to it or just tap the food. At level 3 the bubble turns into `?`; tapping it peeks.
- **POCIĄG** (`#trainGame`) — which wagon fits the gap? Correct → the train drives away.
- **MATRIOSZKI** (`#dollGame`) — tap nesting dolls in order (size, or number at level 3); each hops
  onto the upper shelf.
- **GWIAZDKI** (`#starsGame`) — dot-to-dot: tap or slide through numbered stars, a picture lights up.
- **LITERKI** (`#letterGame`) — spell the pictured word with letter biscuits; tap the picture to
  hear the word again.
- **ŻABKA** (`#frogGame`) — syllables: the frog jumps one lily pad per syllable of the word.
- **SKLEPIK** (`#shopGame`) — tap coins to pay the exact price (tap a paid coin to take it back).
- **LUSTRO** (`#mirrorGame`) — symmetry: fill in the right half of a mosaic, by tapping or sliding.
- **ROBOCIK** (`#robotGame`) — first programming: arrows lead the robot to the rocket.
- **KOSZYK** (`#basketGame`) — slide the basket and catch falling pictures until it is full.
- **ZEGAR** (`#clockGame`) — drag the clock hands to the shown time; checked when the finger lifts.
- **CO ZNIKNĘŁO?** (`#vanishGame`) — remember the stage, tap the hat, say what the curtain took.
- **RYMY** (`#rhymeGame`) — find the picture whose name rhymes (names are printed under pictures).
- **WIEŻA** (`#towerGame`) — tap to drop swinging floors; a miss just falls off, nothing is lost.
- **RURKI** (`#pipesGame`) — tap pipes to turn them until water reaches the flower.

PUZZLE, ZDRAPKA, PARY, CO SŁYSZYSZ?, BĄBELKI, CIENIE, STUKANKA, POLICZ!, CO NIE PASUJE? and
LABIRYNT-goal draw pictures from the shared `PICS` array (~178 simple, bold, recognizable emoji +
Polish word); `randomPics(n)` returns n distinct. After a win, tapping the board/card advances to
the next round (600 ms grace so mashing can't skip it).

The entire app lives in `index.html` — inline CSS + one inline `<script>`. No build system,
no dependencies, no external requests (works offline once loaded). Screens are `.screen`
elements toggled by a `.on` class via `show(name)`; `goHome()` cancels speech + timers.

## Workflow — commit straight to `main`

Per the maintainer's standing instruction, land finished changes **directly on `main`** (no
feature-branch/PR gate) so the Vercel production deploy updates immediately and can be checked
live. Always **syntax-check + Playwright smoke-test before pushing** (see below); push only when
green. Branch/PR only when the maintainer explicitly asks for one.

## Deployment (Vercel)

- **Live URL: https://skrzynie.vercel.app**
- Vercel project: `skrzynie` (team `lolekst1s-projects`, project id `prj_yCsPAmdIF3O5fChlEoSIjoC5IikY`), framework: none (static).
- If this GitHub repo is connected to the Vercel project (Vercel dashboard → project →
  Settings → Git), **pushing to `main` auto-deploys production** — that is the preferred flow.
- Fallback without Git integration: deploy `index.html` with the Vercel MCP tool
  (`deploy_to_vercel`, name `skrzynie`, target `production`) — same project, same URL.

## Running & testing locally

Open `index.html` via any static server (or `file://` — no CDN deps):

```bash
python3 -m http.server 8080   # http://localhost:8080
```

After every edit:

1. **Syntax check** the inline script:
   `node -e "const fs=require('fs'),vm=require('vm');new vm.Script(fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1]);console.log('OK')"`
2. **Playwright smoke test** (Chromium is preinstalled at `/opt/pw-browsers/chromium` in
   Claude Code web sessions). Dispatch raw `PointerEvent('pointerdown')` — regular
   `page.click()` times out because animated elements (chest idle-bob) never settle.
   Key flows to check:
   - **Hub**: `#hub` is shown on load; each card opens its game on **`click`** (dispatch
     `el.click()`; a bare `pointerdown` must NOT open — that's the scroll-safety rule); each 🏠
     (`.homeBtn`, pointerdown) returns to the hub (multiple `.homeBtn`s — scope to the game
     screen). Cards ignore clicks for 450 ms after returning to the hub (ghost-click guard), so
     wait ≥ 600 ms between 🏠 and the next card. Browser **back** also returns to the hub.
   - **Grupy**: clicking each `.groupTab[data-g]` shows only its cards; together they are all 30, each
     once. Hidden cards still react to `el.click()`, so check `offsetWidth` for visibility.
   - **Skrzynie**: picker requires ≥1 phoneme, 3 taps open the chest, `#pWord` shows only words
     matching the selected phonemes+positions, rapid mashing (10 fast taps) opens exactly once
     and never freezes, tap after the 800 ms grace advances to the next chest.
   - **Puzzle**: size chips give 4 / 6 / 9 `.pzCell`s; tapping two cells swaps them (so does a
     drag: `pointerdown` on one, `pointerup` on `#pzBoard` over another); a solved
     board gets `#pzBoard.solved` and shows `#pzBravo`. (A test can read each cell's
     `translate(...)` to recover the current order and solve blind.)
   - **Zdrapka**: heavily dragging `pointermove` across `#scCanvas` reveals the picture
     (`#scBravo` shown, canvas faded out).
   - **Pary**: `.mzchip` gives 4 / 6 / 12 `.memCard`s; a test can read each `.memFace`'s emoji
     to pair slots blind; matched pairs get `.matched`, all matched → `#memBravo`
     (leave ≥ 400 ms between pairs: the match is confirmed after 360 ms).
   - **Co słyszysz?**: `.lzchip` gives 2 / 3 / 4 `.lisTile`s; the correct tile carries
     `data-ok="1"` (the spoken prompt may be a question, not the word); wrong tile gets `.wrong`
     (no solve), correct → `#lisBravo`.
   - **Bąbelki**: after ~1.5 s `#bubField .bubble` nodes exist; a `pointerdown` on one pops it
     and bumps `#bubCount`; leaving via 🏠 stops the rAF loop (node count stays constant).
   - **Cienie**: `.hzchip` gives 2 / 3 / 4 `.shTile`s; the correct tile's emoji equals
     `#shTarget`'s (a test finds it by matching `textContent`); correct tap gets `.right` and
     shows `#shBravo`, wrong gets `.wrong` (no solve). Reversed rounds have `.shTile.sil`.
   - **Pianino**: `#pianoKeys .pKey` has 8 keys; a `pointerdown` on one adds `.down` and plays a
     tone. No win state.
   - **Malowanie**: `#paintTools .swatch` has 11 buttons (9 colors + 🌈 + 🧽) plus 3 `.brush`
     thickness buttons; dragging
     `pointermove` across `#paintCanvas` paints (non-transparent pixels appear); the 🧽 tool
     clears the canvas back to empty.
   - **Stukanka**: `#whackGrid .wmHole` has 6 holes; after ~1.5 s some carry `.up`; a
     `pointerdown` on an `.up` hole bumps `#whackCount`; leaving via 🏠 stops the pop timer.
   - **Policz!**: `.czchip` gives max 3/5 → that many `.cntBtn`s; the correct button's digit
     equals the `#countItems span:not(.other)` count (`.other` = mixed-in pictures in "count only
     these" rounds); correct → `.right` + `#countBravo`, wrong → `.wrong`.
   - **Co nie pasuje?**: `.ozchip` gives 4 / 6 / 9 `.oddCell`s; the odd cell has `data-odd="1"`;
     tapping it → `.right` + `#oddBravo`, others `.wrong`.
   - **Kolory**: `.szcchip` gives 2 / 3 / 4 `.sortBasket`s; the correct basket is the one whose
     colour matches `#sortItem` (tap-with-delay since a wrong tap briefly locks input) → `.right`
     + `#sortBravo`.
   - **Labirynt**: `#mazeCanvas` is sized; a touch far from 🐭 must not draw (no cheating from
     the cheese); a finely-interpolated `pointermove` drag from 🐭 down
     through the bottom gap, across, up through the top gap, to 🧀 shows `#mazeBravo` (a test can
     try both gap orientations since `maze.flip` is random).
   - **Światła**: `#simonPads .simPad` has 4 pads (6 at level 🚀); watch the `.lit` flash order (record via
     MutationObserver until `#simonPads.wait`), replay that order → `#simonBravo`.
   - **Potworek / Matrioszki / Gwiazdki / Literki**: with `#test`, `__gierki.monster.order`
     (`{f:[emoji…], need, got}`), `.doll.want` (`{v}` in tap order ↔ `.dollB[data-v]`),
     `.star.pic.p` (points in 0–100 units; the SVG viewBox starts at −8 and is 116 wide) and
     `.letter.w` give the solution. A food tap is `pointerdown` + `pointerup`; a drag ends with
     `pointerup` over `#monsterBody`. Win = `#monsterBravo` / `#dollBravo` / `#starsBravo` / `#letterBravo`.
   - **Pociąg**: exactly one `#trainChoices .gTile` has `data-ok="1"` → `#trainBravo`.
   - **Żabka / Sklepik / Lustro / Robocik / Koszyk**: with `#test`, `__gierki.frog.syl`,
     `.shop.need` / `.shop.paid`, `.robot.path` (a shortest solution as U/D/L/R; press `.rkey.<d>`,
     then `#robotGo` from level 2; 480 ms per step) and `.basket.items` (`{x, y, bad}` in
     `#basketField` px) give the solution. LUSTRO: `.mc.todo[data-k]`, `.` = must stay empty.
   - **Zegar / Co zniknęło? / Rymy / Wieża / Rurki**: with `#test`, `__gierki.clock` (`h, m` now,
     `th, tm` target; drag = pointer events on `#clockFace`), `.vanish.gone.e` (tap `.hatBtn`, wait
     1.1 s), `#rhymeChoices [data-ok]`, `.tower` (`x` vs `topX`, in floor widths; tap when close) and
     `.pipes.goal` / `.cells` (tap `.pc[data-i]` until equal) give the solution.
   - **Levels / age**: clicking `.agechip[data-age="9"]` sets `sk_maze=5`, `sk_liczby=20`,
     `sk_sort=0`, … ; open the page with `#test` to get `window.__gierki.maze()` (read-only maze
     state) and solve every maze level along a BFS path through cell centres, and check a
     straight start→goal drag does NOT win. POLICZ! ➕➖: parse `#countItems .eq`, 4 `.cntBtn`s.
     KOLORY 🧠: the right basket's colour equals `#sortItem`'s ink colour. PIANINO ⭐: press the
     `.pKey.next` key repeatedly until `#pianoHint` says BRAWO.

## Architecture notes (all inside index.html)

- **Art direction ("every game is a place")**: no image files. The `ART` section (right before
  `show()`) holds small SVG helpers (`tree`, `pine`, `palm`, `cloud`, `hill`, `alongHill`…),
  `SCENES[screen] = { sky, gh, ground(), live() }` and `CARD_ART[cardId]()` (hub pictures).
  `buildScene(name)` runs once per screen from `show()` and inserts a `.scene` (z-index −1,
  no pointer events). `ground` uses an 800×500 box scaled by **height** (`gh` = % of the screen)
  and centred with visible overflow: phones see x≈180–620, tablets the full −900…1700 hills, so
  keep props near the middle and check portrait phone, 320 px, landscape phone and tablet.
  `live` parts animate `transform`/`opacity` only; `prefers-reduced-motion` stops them.
- **Look CSS** (the `LOOK` section, just before the landscape media query): each screen sets
  `--ink` (its darkest scene colour), from which title/hint outlines and buttons take their
  colour; `--paper`/`--edge` style tiles and chips. JS passes colours as `--c`
  (piano keys, baskets, light pads) and CSS does the shading. Decor must not give away or
  confuse a task (e.g. KOLORY's washing line is all white).
- **Font**: Baloo 2 (weight 800, SIL OFL 1.1) is embedded as two tiny base64 woff2 subsets with
  only basic Latin + Polish letters; a new non-Polish character falls back to a system font.
- `mazeHedge()` paints the leafy hedges once per maze into an offscreen canvas; leaves stay within
  the collision thickness `maze.t`.
- `PHONEMES` — word bank: phoneme → `[word, emoji]` pairs (~130 words). Every word must have a
  clearly recognizable emoji. `MATCHERS` maps a phoneme to the letter groups that count as it
  inside a word (e.g. `Ż` matches both `ż` and `rz`).
- `wordPos(word,key)` classifies the first phoneme occurrence as `start`/`middle`/`end`;
  `buildBag()` filters the bank by selected phonemes+positions (falls back to all positions if
  the combo has no words) and shuffles; prizes draw from the bag without repeats.
- `PICS` — shared picture bank (`[word, emoji]`, ~178 entries) for PUZZLE, ZDRAPKA, PARY,
  CO SŁYSZYSZ?, BĄBELKI, CIENIE, STUKANKA, POLICZ! and CO NIE PASUJE?; keep emoji simple and bold
  so a sliced/half-scratched/bubbled/silhouetted/counted version stays recognizable.
  `randomPics(n)` returns n distinct `{w,e}`.
- **Puzzle**: state in `pz` (`cols,rows,pic,order,cell,sel,solved`); `order[slot]=correctIdx`.
  `pzLayout()` (re)computes cell size + emoji font on resize; `pzPaint()` sets each cell's
  `translate` to reveal its slice; `pzTapSlot()` swaps; solved = `order[i]===i` for all. Chosen
  size persists in `localStorage` (`sk_puzzle` = `{c,r}`).
- **Scratch**: `sc` state; `scDrawCover()` paints the foil, `scErase()` uses
  `globalCompositeOperation='destination-out'`, `scFraction()` samples pixels (throttled) and
  reveals past ~0.7 (~0.66 on pointer-up). Canvas uses `devicePixelRatio` scaling and `touch-action:none`.
- **Pary**: `mem` state; `deck[slot]={id,p}`, two of each `id`. `mem.lock` guards only the
  compare window; matched slots get `.matched`, solved when all pairs matched. `memLayout()`
  recomputes on resize. Grid size persists (`sk_memory` = `{c,r}`).
- **Task variety** (`QUESTIONS`, `CAT` right after `PICS`): picture games mix several kinds of
  round so the child keeps meeting new tasks. `CAT` = disjoint main groups (animal / eat / ride /
  plant / thing) by PICS word; `QUESTIONS` = `{id, q, yes, no|not, lv}` — categories, animal &
  vehicle sounds, colours, riddles. `questionPool(Q)` builds the wrong answers (`no` = groups or
  word lists; else all PICS minus `yes` and `not`) — keep answers unambiguous, list every picture
  that would also fit in `not`. `lv` = smallest choice count that gets the question.
  CO SŁYSZYSZ? picks name-the-picture (5 phrasings) or a question (skips the last 12 asked);
  CIENIE reverses 40% of rounds (colour picture on top, find its shadow: `.shTile.sil`);
  POLICZ! mixes in another picture ("policz tylko 🍎") and, at ➕➖, missing-number equations;
  CO NIE PASUJE? has category rounds (3 animals + 1 car → "to nie jest zwierzątko");
  BĄBELKI 🚀 sometimes targets a whole group ("Łap tylko: ZWIERZĄTKA").
- **Co słyszysz?**: `lis` state; `newListen()` renders `lis.count` tiles, one is `lis.target`.
  One `#lisArea` handler routes 🔊-repeat / advance-after-solve / tile-tap. Count persists
  (`sk_listen`). If TTS doesn't work (`speechWorks===false`), `lisApplyFallback()` reveals the
  target word (`#lisWord`) with a "Rodzicu, przeczytaj" hint so a parent can voice it.
- **Bąbelki**: `bubbles[]` of DOM nodes moved by a single `bubStep` rAF loop that returns
  (stops) when `current !== 'bubble'`; `openBubbleGame()` clears + restarts it. No win state.
- **Cienie**: `sh` state; `newShadow()` renders `sh.count` tiles + sets `#shTarget` to one
  pic's emoji shown as a black silhouette (`filter: brightness(0)` in CSS). Correct tap clears
  the filter to reveal the colours; mirrors CO SŁYSZYSZ?'s single-handler solve/advance. Count
  persists (`sk_shadow`).
- **Pianino**: `buildPiano()` (once) makes 8 `.pKey`s from `PIANO_NOTES`/`PIANO_COLORS`/
  `PIANO_EMOJI`; `pianoNote(el,x,y)` plays a `tone()` + spawns sparks/confetti at `(x,y)`.
  The container captures the pointer on `pointerdown`; `pointermove` resolves the key under the
  finger via `pianoKeyAt()` (`elementFromPoint`) and retriggers when it changes (`pianoLast`).
  No state persisted, no win.
- **Malowanie**: `paint` state; canvas drawn with round `lineCap`/`lineJoin` strokes. `paintSize()`
  fits the backing store to the CSS box at `devicePixelRatio`, snapshotting + redrawing so a
  resize doesn't wipe the picture. 🌈 sets `paint.rainbow` (hue cycles per stroke segment); 🧽
  (`paintWipe()`) clears. Selected color index persists (`sk_paint`).
- **Stukanka**: `whack` state; `buildWhack()` (once) makes 6 `.wmHole`s, each layered `.wmBack`
  (hole opening) / `.wmMole` (rises from behind) / `.wmFront` (dirt lip) so the animal emerges and
  pokes well above the rim. `whackTick()` self-schedules (`whack.spawnT`) to `whackPop()` a random
  free hole, and returns when `current !== 'whack'`. Each pop hides after a random delay; `whackHit()` scores.
- **Policz!**: `cnt` state; `newCount()` renders `cnt.n` emoji + digit buttons 1..`cnt.max`.
  `countTap()` compares the button's `data-d` to `cnt.n`; speaks `NUM_WORDS[cnt.n]`. Max persists
  (`sk_liczby`). One `#countArea` handler routes tap / advance-after-solve.
- **Co nie pasuje?**: `odd` state; `newOdd()` fills the grid with `common.e` and one `oddP.e`
  (`data-odd="1"`); `oddLayout()` recomputes cell size on resize. Mirrors the single-handler
  solve/advance; says the odd word. Grid persists (`sk_odd`).
- **Kolory**: `sort` state; `SORT_COLORS` palette (each has `col` + `ems`, several strongly
  single-coloured emoji). `newSort()` picks `sort.count` distinct colours, renders `#sortItem` as a
  random emoji from the target colour's `ems` and the coloured baskets; `sortTap()` matches
  `data-ci` to `sort.target`, speaks the colour name. Count persists (`sk_sort`).
- **Labirynt**: `maze` state; `mazeSetup()` fits `#mazeCanvas` at `devicePixelRatio`, computes a
  two-bar slalom (`mazeGeometry()`, `maze.flip` chooses gap sides) and positions the DOM markers
  (`mazePlaceMarks()`). `pointermove` draws the trail, `mazeHitsWall()` soft-resets the stroke,
  reaching `maze.goalR` of the goal calls `mazeWin()`. Re-fits on resize.
- **Światła**: `simon` state; `buildSimon()` (once) makes 4 `.simPad`s. `simonPlaySeq()` flashes
  `simon.seq` on a timer (guarded by `current === 'simon'`), then sets `simon.accept`;
  `simonInput()` checks each tap against `simon.step`, growing the sequence on success and
  forgivingly replaying on a mistake. Best length persists (`sk_simon`).
- **`levelGame({name, cls, key, start})`** — shared plumbing of the fifteen newest games
  (POTWOREK … RURKI): level chips 1/2/3 + storage, `next()`, `open()`,
  `advance()` (post-win tap with the 600 ms grace) and `win(el, hint, word)`. Element ids follow
  `<name>Area/Bravo/Hint`. With no saved level it follows `sk_age`. Use it for further games;
  `nope(el)` is the gentle wrong-answer shake. Chips pressed by an age preset must not start a
  round or speak while the hub is showing (`current === name`).
- **Potworek**: `FOODS` holds Polish forms `[emoji, accusative singular, plural 2–4, feminine]`.
- **Gwiazdki**: `STAR_PICS` outlines `{lv, w, c, p, eye}` in a 0–100 box; keep points ≥ ~12 units
  apart. A press on a wrong star shakes it and makes the next one glow; sliding never counts as wrong.
- **Literki**: `SPELL_SHORT` / `SPELL_LONG`; the emoji must name exactly that word.
- **Żabka**: `SYLLABLES` is keyed by syllable count, words are split with `-`; a pad tap at levels
  2–3 is the answer, then the frog hops there by itself (`frog.busy`).
- **Sklepik**: `zl(n)` declines złoty/złote/złotych; coins 1–5, notes from 10.
- **Lustro**: `MIRRORS` rows are the left half, edge → axis, letters from `MIR_COL`; the board is
  square (rows = 2 × row length).
- **Robocik**: `newRobot()` retries random boards until `robPath()` (BFS) gives a path of the wanted
  length; `robot.round` cancels a running program when a new round starts. A failed run keeps the
  program so the child can correct it.
- **Koszyk**: rAF loop `bkStep` stops on 🏠 and after a win; `newBasket()` restarts it.
- **Zegar**: at level 3 the nearer hand is taken; when both overlap, the one not yet right.
- **Rymy**: `RHYMES` groups must rhyme when spoken; wrong answers never share the last two letters.
- **Wieża**: rAF loop `twStep`; positions are in floor widths from the middle, `tower.shift` is the camera.
- **Rurki**: a pipe is a bit set (1 up, 2 right, 4 down, 8 left); any connected route wins, not only
  `pipes.goal`.
- Class names are global: before adding a short one (`.c5`, `.n10`, `.pc`…) check it is not taken.
- `MON_BODY`, `LOCO_G`, `FROG_G`, `ROBOT_G`, `BASKET_SVG`, `dollG()` are SVG characters shared by the games and their hub cards.
- **Speech on iOS/iPad**: iOS ignores `speechSynthesis.speak()` unless first primed *inside* a
  user gesture — every prize speaks from a timer, so a document-level `pointerdown` capture
  listener calls `primeSpeech()` once. `say()` uses **default** rate/pitch and **no explicit
  `u.voice`** (both silence some iOS builds; `lang='pl-PL'` still selects Zosia); utterances are
  kept referenced (`retain()`, anti-GC) and `speakUnblocked()` **closes the `AudioContext`** for
  the word's duration (a running WebAudio context otherwise starves speech — the utterance never
  even fires `onstart`). `ctx()` recreates the context afterwards. Some iPads still never start
  speech (Safari limitation) — `speechWorks` (tri-state, persisted as `sk_tts`) detects this via
  `onstart`/timeout and drives the visible word fallback. The old 🔔/🗣️ sound self-test in the
  hub footer was removed (c96c3c2) — don't re-add it. (Also: Control-Center
  **mute** silences audio; the Polish "Zosia" voice may need downloading in iOS Settings.)
- Selections persist in `localStorage`: `sk_gloski` (phonemes), `sk_pozycje` (positions),
  `sk_puzzle` (puzzle grid size), `sk_memory` (memory grid size), `sk_listen` (choice count),
  `sk_shadow` (Cienie choice count), `sk_paint` (Malowanie brush color index),
  `sk_liczby` (POLICZ! max), `sk_odd` (CO NIE PASUJE? grid size), `sk_sort` (KOLORY basket count),
  `sk_simon` (ŚWIATŁA best at the 🐇 level; per-level bests in `sk_simon_best` JSON, level in
  `sk_simon_lv`), `sk_age`, `sk_maze`, `sk_bubble`, `sk_piano`, `sk_brush`, `sk_whack`,
  `sk_monster`, `sk_train`, `sk_doll`, `sk_stars`, `sk_letter`,
  `sk_frog`, `sk_shop`, `sk_mirror`, `sk_robot`, `sk_basket`,
  `sk_clock`, `sk_vanish`, `sk_rhyme`, `sk_tower`, `sk_pipes` (levels 1–3),
  `sk_layout` (hub `list`/`grid` view), `sk_group` (open hub group),
  `sk_tts` (`1`/`0` — whether speech synthesis works).
- **Hub groups**: `GROUPS` splits the cards into five shelves (Słowa / Liczby / Pamięć / Logika /
  Zabawa); `#groupTabs` is sticky, `applyGroup(id)` shows one shelf (other cards get `hidden`) and
  sets the card order; persists in `sk_group`. The tapped group's name is spoken for non-readers.
  A new game's card must be added to exactly one group, otherwise it is always visible, unsorted.
- **Hub layout**: a top-right toggle (`#layoutToggle`) switches `#cards` between the roomy list
  and a compact 2-column `.grid` (`applyLayout()`); the choice persists (`sk_layout`).
- **iOS audio unlock**: a fresh `AudioContext` starts muted until a buffer actually plays —
  `acKick()` plays a 1-sample silent buffer whenever `ctx()` (re)creates the context (it's rebuilt
  after every spoken word), fixing "first sounds silent until volume-up". `primeSpeech()` nudges
  speech (`resume()` + a short `speakUnblocked('ok', 1200)`) on gestures, retried/throttled/capped
  until `speechWorks===true`, so a flaky engine gets several chances without muting game sound.
- Input model: in-game taps count on `pointerdown` with **no cooldown** (a 3-year-old mashes) —
  except the scrollable hub cards and picker chips, which use `click`; only
  post-win screens have a grace period (chest 800 ms; puzzle/scratch 600 ms) so mashing can't
  skip the reward, plus a 350 ms `transitioning` guard during chest theme swap. Don't
  reintroduce per-tap cooldowns — that caused the game to "freeze" under fast tapping.
- Juice: squash/shake CSS animations, canvas confetti/sparks, rotating rays, screen flash,
  Web Audio sounds (no audio files), `navigator.vibrate`. Shared helpers (`say`, `tone`,
  `celebrate`, `spawnConfetti`, `flash`, `buzz`) live once and are used by all games.
- All UI text is Polish and lives directly in the markup/JS strings.
- **Phoneme correctness**: `findMatch()` skips letters that belong to a different sound
  (`badAt()`: s in sz/si, z in sz/cz/rz/dz/zi, c in cz/ch/ci, d in dz/dż/dź, r in rz), and
  bank words with no genuine occurrence are filtered out at startup. When adding words, make
  sure the phoneme is really pronounced (e.g. not "kasza" for S, "zima" for Z, "pizza" for Z).
- **Navigation**: `show(game)` pushes a history entry, so Android back / iOS edge-swipe returns
  to the hub (`popstate` → `leaveToHub()`); `goHome()` pops it. Esc also goes home.
- **Delayed speech** goes through `sayLater(word, ms)`, which only speaks if the player is still
  on the same screen. `speakUnblocked()` tokens each utterance (`speakSeq`) so cancelling the
  previous word can't un-mute game sounds early; the safety un-mute is 1.5 s until the engine
  is known to work (6–8 s after).
- **Layout**: board games size from their flex area's real box (`areaRoom()`, areas have
  `min-height:0`), not a fixed fraction of the window. All difficulty-chip rows share the
  `.sizes` class (style `.sizes > button` — never per-game chip classes). A
  `(orientation: landscape) and (max-height:560px)` media query compacts phones held sideways
  (chips move to the top-right corner, sizes switch to `vh`).
- **Multi-touch**: PIANINO and MALOWANIE track fingers per `pointerId` (chords, two-hand
  painting). Pinch-zoom (`gesturestart`, 2-finger `touchmove`) and the long-press context menu
  are blocked globally.
- **Forgiving input**: BĄBELKI accepts a tap up to ~28 px outside a bubble; PARY takes a new tap
  ~450 ms into a wrong pair (closes it at once) instead of ignoring it; LABIRYNT lets the child
  lift the finger and continue from where 🐭 stopped (a wall just stops 🐭); ZDRAPKA advances on
  a tap anywhere in `#scArea`; PUZZLE sparkles when a piece lands home.

## History

Originally prototyped inside the `lolekST1/Wedding-MC-Poland-game` repo (PRs #22/#23 there
added then removed it) — it is intentionally a separate product and must stay out of that repo.
