# Design rules

These rules are taken from the level definitions in `index.html` (the `fit`, `goal` and `eval` fields of each entry in `LV`). If you change the game, update this file to match.

## Which tool fits which domain

| Domain | Fitting tool | Response pattern |
|--------|--------------|------------------|
| Clear | Rules | Sense, categorize, respond |
| Complicated | Analyze | Sense, analyze, respond |
| Complex | Probe | Probe, sense, respond |
| Chaotic | Act | Act, sense, respond |

## Verdicts

Every level ends with one of three verdicts:

- **Right tool:** the tools matched the domain.
- **Half right:** part of it was right, but not all of it.
- **Wrong tool:** the tools used didn't fit the domain.

The best verdict per level is saved in the browser's local storage.

## Domain reveal

The domain is named only in the debrief (the "It was" line and the map under "Learn more", `cmap(l)`). Before that, nothing names or colours it: the level selection shows the first sentence of the intro and a neutral dot, the briefing has no domain map, only the intro and the question "Watch how the world responds: what kind of situation is this?", and the HUD chip (`hud()`) shows "?". It doesn't change when the foundry stabilizes; the toast announces the calm. The cliff is the exception: its chip shows "Clear?" for the whole level, also after the shift, because the stale label matches the stale signs. During play, texts (tool messages, scan findings, scan labels, intros, signs and hints) say what you see and what a tool did. Framework words, such as domain names, best or good practice, expert, "stabilize first" or advice to probe or analyse, appear only on the start screen, in the debrief and on the end screen, which also shows the overview of which tool fits which domain; the cliff's "Clear?" chip is the one exception. The tool descriptions (`TOOLS`: side panel, tool button titles, "Training complete" and the pause menu) say what each tool does, never when it fits. Analyze reports its findings but not why it fits, and Act gives one neutral message when there is no room for an anchor because you're standing on solid ground.

## Debrief

`showDebrief()` is short on purpose: the verdict and three parallel lines, read top to bottom. Nothing in it changes the verdict.

- **It was:** the domain, or both domains for the foundry and the cliff, with your guess below it (see below).
- **What fits:** one short phrase (`fits` in `LV`).
- **Your run:** one note. For "Right tool" it is `praise` from `eval`; otherwise the first of `gaps`, which `eval` orders by what matters most for the verdict (the goal for "Right tool" if there is none).

Everything else is under **Learn more**: four collapsed `<details>`, each opened on its own, ordered by how much they teach:

1. **At work:** the work example (`example`).
2. **About <domain>** ("About Clear"; "About Chaotic and Complex" in the foundry, "About Clear and Chaotic" in the cliff): the domain map (`cmap(l)`), why the fitting tool works there (`head`) and the lesson.
3. **How to spot it:** what gave the domain away (`cues`).
4. **Your numbers:** the goal for "Right tool" (`goal`), the tool bars with the fitting tool highlighted (both Act and Probe in the foundry), and the full run: what you did with each tool (`did`, per phase in the foundry and the cliff), the remaining `gaps`, the level's `stats` from `eval`, time and falls, and the number of hints shown.

## Guessing the domain (unscored)

At the flag, before the debrief, `showGuess()` asks "What kind of situation was this?" with buttons for Clear, Complicated, Complex, Chaotic and Not sure (keys 1–5; clicks and keys in the first 0.4 seconds are ignored, so a tool key pressed at the flag doesn't answer). The guess is **not scored**: `eval` and the verdict never see it, and it isn't saved in `cynefinRun1`.

- **Debrief:** one small line under "It was": "You said Complicated." or, if it matches, "You said Complex: right." Levels that change halfway count either domain as correct (`domsOf(l)`): the foundry (Chaotic, then Complex) and the cliff (Clear, then Chaotic); a match there reads "…: either counts." **Not sure** gets "You weren’t sure. Not knowing is a domain too: confusion." The level's `cues` are under "Learn more" as "How to spot it", whatever the answer.
- **End screen:** "You named 3 of 5 domains correctly", counting the levels answered in this session, and each level's row shows what you said and what it was.
- **Storage:** the latest guess per level is kept under the separate local-storage key `cynefinRunGuess`. No analytics, nothing leaves the browser.

## Posted signs

Every level has posted signs, shown while Rules is on (`hints()`). Only in Clear are they right. In the other levels they look believable but are wrong, so seeing signs gives nothing away and Rules is a real choice everywhere. Following them costs time or a fall, never a soft lock:

- **The basement:** a `PRESS` arrow above a wrong (trap) switch at each door (cols 15, 37 and 63). Pressing it zaps you back to the checkpoint.
- **The greenhouse:** last season's path: arrows lead to `BRIDGE` signs over the gaps (vines, jellies, wind), where nothing grows any more, and a `JUMP` sign at the tall wall.
- **The foundry:** `WAIT FOR THE ALL-CLEAR` at two spots on the floor that collapses (cols 6 and 32), posted from the start. A `BRIDGE` sign marks the dormant vines after the crisis.

**Scoring (`signsCap`):** in these three levels, Rules on for at least 30% of the run (`rulesTime / time`, in the foundry including the quiet start) lowers "Right tool" to "Half right". "Half right" and "Wrong tool" stay as they are. The debrief's notes say that the signs were followed: best practice applied in the wrong domain. When this is what lowered the verdict, it is the note shown on the "Your run" line.

## Hints when stuck

Levels with a known stuck spot list it in `stuck` (in `LV`). After 40 seconds at the same checkpoint of that spot, or 3 deaths there, the game shows the next of three graded hints as a message: an observation, then the mechanic, then the concrete move. Each further 40 seconds or 3 deaths there shows the next one. The 40 seconds only count, and a hint only shows, while what it talks about is on screen; walking away pauses the count without resetting it. The latest hint is repeated in the pause menu.

- **The greenhouse:** at the checkpoint before the tall wall (cols 41–58), while the mushroom at its foot is on screen. The concrete move is a Seed beside the mushroom, then the updraft.
- **The foundry:** only after stabilizing, while a gap of dormant vines is on screen. Never during the crisis.

There are no hints in the other levels, including the cliff after the shift: dying to the fire front in a crisis is the intended challenge. Hints describe the world and its mechanics; they never name a domain or say which tool fits. They have no effect on the verdict; the debrief only notes how many were shown, under "Learn more".

## Training

Training (`TRAIN` in `index.html`) is kept out of `LV`, so level numbers, routes and scoring are unaffected. It has no `fit`, `goal` or `eval`: no verdict, nothing saved in `cynefinRun1`, and it is left out of the end-screen summary. It teaches what each tool does, never which domain it fits. Five stations, each closed by a gate:

1. **Run and jump:** a block and a small gap, no gate.
2. **Rules:** the gate opens when Rules is on. The tunnel you'd walk into is a dead end; the signs point over it.
3. **Analyze:** the gate opens after a scan at the station, which reveals two hidden spikes behind it.
4. **Probe:** dormant vines over a gap grow where spores gather; a Lure gathers them. The gate opens once 2 different probe kinds have been thrown. The spores get used to repetition, as in the greenhouse.
5. **Act:** a gap too wide to jump; anchors (3) only work from this station on.

It is offered once, on the first Start, to players with no saved results; the separate local-storage key `cynefinRunTrained` remembers that (`offered` or `done`). It can be skipped and replayed from the level selection ("0. Training", route `#training`).

## Levels and thresholds

### 1. The daily route (Clear, fits Rules)

Tests whether you follow known best practice instead of overthinking a solved problem. Anchors available: 2.

- **Right tool:** Rules on for at least 50% of the run, no entry into the dead-end tunnel, and Analyze, Probe and Act used at most once each.
- **Wrong tool:** Rules on for less than 20% of the run, and either entered the tunnel or used one of Analyze, Probe and Act 2 or more times.
- **Half right:** anything in between.

### 2. The basement (Complicated, fits Analyze)

Tests whether you analyse a knowable system before acting, rather than using trial and error on its switches. Anchors available: 2.

- **Right tool:** at least 2 Analyze scans and no wrong switch pressed (0 zaps).
- **Half right:** at least 1 scan and at most 1 zap, or "Right tool" with Rules on for at least 30% of the run.
- **Wrong tool:** anything else.

### 3. The greenhouse (Complex, fits Probe)

Tests whether you run several different, cheap experiments in a system that has no stable pattern to analyse. Anchors available: 2.

- **Right tool:** at least 4 probes, using at least 2 different probe kinds (Lure, Gust, Seed), with at most 1 Analyze and at most 1 Act.
- **Half right:** at least 2 probes (including "Right tool" with Rules on for at least 30% of the run).
- **Wrong tool:** fewer than 2 probes.

The greenhouse gets used to repetition: each probe of the same kind that lands within about 11 tiles of the last ones (in the last 30 seconds) gets a weaker reaction (100 %, 55 %, 30 %, then 15 %), so it pulls fewer spores from a smaller radius, and jellies follow it from less far away. A different kind in that spot brings the full reaction back. No obstacle needs a particular kind, but one kind alone soon stops working. The same applies after the calm in the foundry.

### 4. The foundry (Chaotic, fits Act, then Probe)

Tests whether you stabilize first and then, once the situation calms down, switch from acting to probing (Chaotic becomes Complex). Anchors available: 5.

The level starts quiet (`quiet` in `LV`): for 5 seconds, or until you pass column 30, the hall is grey with amber furnace windows, the floor holds and the tools give ordinary messages (`msgs0`, palette `pal0`). Then the floor suddenly gives way (`doOnset()`): the colours turn to fire, a few plates ahead crack, and after 1.5 seconds of "BRACE!" a fire front sweeps in from 3 tiles behind you. It kills you on contact; each Act pauses it for 3 seconds. After a death the crisis continues, it doesn't go quiet again. The crisis starts at that moment: tools used before it are left out of the crisis counts, and anchors dropped before it don't count toward the 3 that stabilize the floor.

- **Right tool:** both of these:
  - first Act within 4 seconds of the floor giving way, and no Analyze during the crisis;
  - after things are stable, at least 2 probes and at most 1 Act.
- **Half right:** first Act within 10 seconds of the floor giving way, or at least 1 probe after things are stable, or "Right tool" with Rules on for at least 30% of the run.
- **Wrong tool:** anything else.

### 5. The daily route, again (Clear, then Chaotic, fits Act)

Tests whether you notice when a familiar Clear situation tips over the cliff into Chaotic, even though the signs keep saying "all normal". Anchors available: 10.

- **Right tool:** first Act within 3 seconds of the shift, and no deaths after the shift (falling, or being caught by the fire front that follows the shift).
- **Half right:** first Act within 8 seconds of the shift.
- **Wrong tool:** no Act after the shift, or later than 8 seconds.
