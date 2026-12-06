# Local LLM Game Builder Kit

_2 December 2026. A repeatable way to get a playable game out of the local Qwen rig (Open WebUI, `avance-coding:9b`). The settings are starting points; none of them have been tested on the rig yet._

## 1. Setup

A dedicated model preset fixes the two things that sank the clicker run: the context kept overflowing, and the model was busy with GitHub tools instead of the game.

Create it once in Open WebUI under Workspace → Models, based on `avance-coding:9b`.

| Setting | Value | Why |
| --- | --- | --- |
| Name | Game Builder | Keeps these settings away from your everyday chat model |
| Base model | avance-coding:9b | Same model as the clicker run, so the comparison is fair |
| System prompt | Section 2 below | Spells out the rules small models tend to break |
| Context length | 32768 | A full game is roughly 8k tokens; revising one means 8k in, 8k out, plus the brief |
| Max tokens | Unlimited (-1), or at least 12000 | Stops files getting cut off mid-function |
| Temperature | 0.6 for building, 0.3 for bug fixing | Starting points only; adjust from what you see |
| Tools | All off | Tool definitions eat context; deploy as a separate step |

If "Context compacted" still appears mid-stage, the window is still too small.

How a run works:

1. Start a fresh chat for every stage. Long chats are what trigger compaction.
2. Paste the stage prompt from section 4, filling in the brief and the current file.
3. Save each output as its own file (`callout-s1.html`, `callout-s2.html`, …) so you can always step back.
4. Open it in a browser, press F12 for the console, and play for two minutes.
5. If it's broken, use the Fix prompt with the console errors. If it works, move to the next stage.

## 2. System prompt

Paste this into the preset's system prompt. It's short on purpose: each line targets a common small-model failure, like skipping code with "..." or calling functions that don't exist.

````text
You are a senior browser-game developer. You write complete, working, single-file HTML5 games.

Output rules
- When a step asks for a plan: reply in plain text, with no code.
- When a step asks for code: reply with ONE complete HTML file in ONE ```html code block, with nothing before it.
- After the code block, add up to 5 short notes: what changed, and any assumption you made.
- Write every line of the file in full, every time, including the parts that did not change. A "..." where code should be breaks the game.

Code rules
- Use vanilla JavaScript and one <canvas>, all in this one file. Draw everything with canvas shapes and text, so the game runs offline from a double-click.
- Keep all game state in one `state` object. Keep update logic separate from drawing.
- Define every function and variable before the code uses it.
- Wrap every localStorage call in try/catch.

Working rules
- Change only what the current step asks for. Leave working code as it is.
- If the brief is unclear, pick the simplest option and say which one in the notes.
````

## 3. Game brief: Callout

In Callout every step costs battery, so the player keeps weighing the short route against a detour for a power bank. A flat phone, or a third grab, ends the run. It's turn-based on a grid, so a 9B model can get the logic right. The technical hints cover the parts small models usually fumble.

The brief is about 1.6k tokens. Paste it whole into every stage. The numbers are starting points to tune after playtesting.

```markdown
# Game brief: Callout

## Pitch
A storm has knocked out power across Dubbo, and you are the on-call sparky (electrician) sent to the old town gaol. The council's new "haunted gaol" robots run on the site Wi-Fi. With the power down they have lost the network, and now they roll toward anything warm. Your head torch is flat, so you work by phone light. Reset every switchbox, then get out the front gate to your ute before your phone dies.

## Feel
- Palette: near-black blue (#0b0f1a) for the dark, cold white (#e8f0ff) for the phone torch, warm amber (#ffb347) for restored lights, red (#ff3b30) for robot sensor lights.
- Outside any light the screen is near-black. Light circles have soft edges and flicker slightly.
- Corridors are wet sandstone flagstones: tan tiles with a faint sheen near light.
- Cell blocks are sandstone walls with one barred iron door drawn on a corridor side.
- Switchboxes are grey metal boxes: a red LED when off, a green LED and an amber glow once reset.
- Power banks are small black bricks with a blue LED. The front gate is iron with a keypad: red when locked, green when open.
- Robots are white bedsheet shapes on small wheeled bases with two red sensor lights. In the dark only the red lights show.
- Rain falls in thin diagonal streaks. Every 15 to 25 seconds, lightning shows the whole map for 150 ms.
- Movement glides between tiles over about 120 ms.

## Map
- Grid 16 columns x 13 rows, 40 px tiles. HUD bar above the grid.
- A tile is corridor if x % 3 === 0 or y % 3 === 0; otherwise it is cell-block wall. This makes 2x2 cell blocks with corridors between, all connected.
- Turn 3 random cell blocks into open courtyard (corridor tiles).
- Player starts at (0,0), the side door. The front gate is at (15,12).
- 5 switchboxes on corridor intersections (x % 3 === 0 and y % 3 === 0), each at least 4 steps from the start and from each other.
- 3 power banks on random empty corridor tiles.

## Rules (turn-based: one move = one turn)
- Battery starts at 35%, max 40% (the cracked phone won't charge past that). Each successful step costs 1%. Walking into a wall costs nothing and is not a turn.
- Power bank: +8%. Resetting a switchbox (step onto it): +5%, because you charge while you work. Each switchbox resets once.
- Every tile within 2 steps (Manhattan distance) of a reset switchbox is lit, and lit tiles are safe.
- Torch radius in tiles = 1 + Math.floor(battery / 10). Low battery means you see less.
- Robots: 2 on callout 1, +1 per callout. They spawn on dark corridor tiles at least 6 steps from the player.
- Each turn, each robot moves to the neighbouring corridor tile closest to the player (Manhattan), never onto a lit tile and never onto another robot. If no move gets closer, it stays put. This simple rule lets them get stuck on walls; keep it that way.
- Grab (you step onto a robot, or it rolls onto you): lose 1 nerve (start with 3). That robot reappears on a dark corridor tile at least 8 steps away.
- Flash (Space): the camera flash costs 5%, needs at least 6%. Robots within 4 steps are blinded for 3 turns and fully visible. Does not use a turn.
- Front gate: locked until all 5 switchboxes are reset, then its keypad turns green. Step on the open gate to finish the callout.
- Next callout: new layout, +1 robot, +10% battery (max 40%), nerve carries over.
- Lose: battery reaches 0 ("Phone died. You're spending the night in C Block.") or nerve reaches 0 ("Third grab. The council can find another sparky.").
- Pay (the score): +$20 per switchbox reset, +$200 per callout finished. Save the best pay.

## Screens and HUD
- Title: CALLOUT, the line "The gaol's robots lost the Wi-Fi.", best pay, "Press any key or tap to take the callout".
- HUD: battery bar with percentage, nerve, switchboxes reset (x/5), callout number, pay.
- "Callout N done" banner for 1.5 s when a callout is finished.
- Game over: the cause, pay, best pay, "Press R or tap to take another callout".

## Controls
- Arrows or WASD to move, Space to flash, R to restart, M to mute.
- Phone: on-screen D-pad (bottom left) and Flash button (bottom right), at least 56 px each.

## Technical hints
- Turn order inside takeTurn(dx, dy): blocked? return -> move player, battery -1 -> grab check -> pick up power bank or reset switchbox -> on open gate? finish callout, return -> move robots (blinded ones count down instead) -> grab check -> lose check.
- Keep tile position (player.x, player.y) for logic and pixel position (player.px, player.py) for drawing. Ease the pixel position toward the tile each frame.
- One requestAnimationFrame loop that only draws. Turns happen only on input.
- Darkness: draw the scene, then an offscreen canvas filled with rgba(5,8,15,0.94). On it, set globalCompositeOperation = 'destination-out' and draw radial gradients (solid centre, transparent edge) at the player and each reset switchbox. Draw it over the scene, then reset the composite mode.
- Flicker: radius * (1 + 0.04 * Math.sin(time / 90 + i)).
- Draw robot bodies before the darkness layer (so the dark hides them) and their red sensor lights after it, at 50% opacity.
- After generating a map, BFS from the start. If any switchbox, power bank or the gate is unreachable, generate again.

## Acceptance checklist
1. Opens from a local file with no console errors and no network requests.
2. Title screen shows; any key or tap starts.
3. Arrows/WASD move one tile; walls block; a blocked move costs no battery.
4. Each successful step costs exactly 1% battery, and the HUD updates.
5. Stepping on a switchbox resets it once; the switchbox counter never double-counts.
6. Robots never enter a lit tile (within 2 steps of a reset switchbox).
7. The front gate does nothing until all switchboxes are reset, then finishes the callout.
8. Battery 0 or nerve 0 ends the run with the right message.
9. Best pay survives a page reload; R restarts.
10. On every map, the start can reach every switchbox, every power bank and the gate.
11. Playable on a phone with on-screen buttons, no double-tap zoom.
```

## 4. Stage prompts

Build in six small stages, one fresh chat each, and play the result before moving on. Each prompt puts the instructions last, because small models tend to follow the end of a prompt most closely.

Stage 1 deliberately has no darkness, so you can see the whole map and check the logic. Stage 4 adds the darkness and sound once the rules work.

**Stage 0: Plan** (no code; keep the output for stage 1)

```text
<brief>
[PASTE THE BRIEF]
</brief>

Do not write code yet. Write a build plan in under 250 words:
1. The `state` object: every field and its starting value.
2. Every function you will write, one line each on what it does.
3. The exact order of steps inside takeTurn(), matching the brief.
```

**Stage 1: Core loop**

```text
<brief>
[PASTE THE BRIEF]
</brief>
<plan>
[PASTE THE STAGE 0 PLAN]
</plan>

Build STEP 1 only: map generation with the reachability check, title screen, HUD, player movement with gliding, battery, power banks, switchboxes, front gate, callout progression, game over, best pay, restart.
Leave robots, the flash and the darkness layer for later steps. Draw the whole map fully lit so the logic is easy to check.
It must pass acceptance items 1, 2, 3, 4, 5, 7, 9, 10, and item 8 for a flat battery.
Output the complete file.
```

**Stage 2: Robots and flash**

```text
<brief>
[PASTE THE BRIEF]
</brief>
<current_file>
[PASTE THE STAGE 1 FILE]
</current_file>

Add STEP 2: robots, nerve, lit safe zones around reset switchboxes, grabs, and the camera flash. Follow the brief's turn order exactly.
Keep map generation, movement and the HUD layout as they are.
It must pass acceptance items 6 and 8.
Output the complete file.
```

**Stage 3: Bug hunt**

```text
<brief>
[PASTE THE BRIEF]
</brief>
<current_file>
[PASTE THE LATEST FILE]
</current_file>

Check this file against the acceptance checklist. For EACH item 1 to 11:
- Quote the line(s) of code that make it true, or write MISSING.
- Write PASS or FAIL.
Then list any other bugs you can see: undefined variables, functions never called, off-by-one errors, state not reset on restart.
Then output the complete fixed file. Fix only the FAILs and the bugs you listed.
```

Making it quote the code stops it from claiming PASS without actually looking.

**Fix prompt** (use at any stage when something's broken)

```text
<current_file>
[PASTE THE BROKEN FILE]
</current_file>
<problems>
[PASTE CONSOLE ERRORS FROM F12, AND/OR WHAT YOU SAW, e.g. "the gate opened with 4 of 5 switchboxes reset"]
</problems>

For each problem, find the cause and explain it in one line. Then output the complete fixed file. Leave the rest of the file as it is.
```

**Stage 4: Feel**

```text
<brief>
[PASTE THE BRIEF]
</brief>
<current_file>
[PASTE THE LATEST FILE]
</current_file>

Make it match the brief's Feel section. Keep every game rule and number exactly as they are.
- Darkness layer with soft, flickering light circles, using the technical hint.
- Robot bodies hidden in the dark; only their red sensor lights show outside light.
- Rain: 60 to 80 thin, faint diagonal streaks. Lightning every 15 to 25 seconds shows the whole map for 150 ms.
- Juice: small screen shake on a grab, amber glow when a switchbox comes back on, white screen flash for the camera flash, gate keypad turns green when open.
- Sound with WebAudio, no files: heavy clunk when a switchbox resets, low thud on a grab, shutter click on the flash, quiet rain hiss underneath. Start audio on the first key or tap. M toggles mute.
Output the complete file.
```

**Stage 5: Phone**

```text
<current_file>
[PASTE THE LATEST FILE]
</current_file>

Make it fully playable on a phone:
- On-screen D-pad bottom left and Flash button bottom right, each at least 56 px, semi-transparent.
- Canvas scales to fit the screen and keeps its aspect ratio; no page scrolling.
- touch-action: manipulation, no double-tap zoom, tap to start and restart.
Keep keyboard controls working. Output the complete file.
```

## 5. Comparing drafts

Run stage 1 three to five times, keep the best, and build only that one forward. With seven cards, several drafts can run at once, which beats waiting on one slow answer.

How many run in parallel depends on how Ollama is spread across the cards (`OLLAMA_NUM_PARALLEL`, or one instance per GPU). At 32k context it's worth testing rather than assuming.

Scoring takes about five minutes per draft:

- **Runs clean:** console errors or it won't start = out. Don't score the rest.
- **Checklist passed:** acceptance items that actually work when you play, out of the ones that stage covers.
- **Decisions (1–5):** how often you stopped to think about route, battery or the flash. 1 = never, 5 = most turns.
- **Feel (1–5):** from stage 4 on. 1 = generic, 5 = you'd show it to someone.
- **Play again:** would you start another run without being asked?

| Draft | Stage | Runs clean | Checklist passed | Decisions (1–5) | Feel (1–5) | Bugs seen | Play again |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A |  |  |  |  |  |  |  |
| B |  |  |  |  |  |  |  |
| C |  |  |  |  |  |  |  |
| D |  |  |  |  |  |  |  |
| E |  |  |  |  |  |  |  |

For a baseline, run the same brief and prompts through a bigger model and score it in the same table.
