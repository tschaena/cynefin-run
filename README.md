# Cynefin Run

A retro jump-and-run for learning the Cynefin framework. Five levels, four tools: each level is a different Cynefin domain, and only one tool really fits it. Use the wrong one and the level fights back. Every level ends with a short debrief: your verdict, then three lines saying what the situation was, what fits it, and the one thing to change next time. Below it, "Learn more" has four sections you can open one at a time: a real work situation, why the tool fits (with the Cynefin map), how to spot the domain, and your numbers.

It's a single HTML file with no build step and no dependencies. It runs in any modern browser, on desktop or phone.

## Play it

**▶ [Play Cynefin Run](https://tschaena.github.io/cynefin-run/)**

No account or install needed.

## Controls

- **Touch:** on-screen buttons below the game for running, jumping and the four tools.
- **Keyboard:**
  - Arrow keys or A/D to run
  - Space or W to jump
  - 1–4 or Z/X/C/V for the tools (Rules, Analyze, Probe, Act)
  - E to switch the probe kind (Lure, Gust, Seed)
  - Esc or P to pause and resume

## Training

On your first Start the game offers a short training (about a minute) before Level 1. Five stations show what running, jumping and each tool do: Rules shows signs that point past a dead end, Analyze reveals hidden spikes, Probe wakes dormant vines and introduces the probe kinds, and Act drops an anchor mid-air over a gap too wide to jump. Each gate opens once you've tried what its station shows, and on-screen prompts name the keys or buttons for your device. Training has no domain and no score, and it never says which tool fits where. You can skip it, and replay it any time as "0. Training" in the level selection.

## Hints

If you're stuck at the same spot for a while, or keep dying there, the game offers a hint: first what to look at, then how it works, and finally the concrete move. Hints exist in the greenhouse at the tall wall and in the foundry after the crisis is over, never in the middle of a crisis. They describe the world, never which tool fits, and they don't affect your verdict.

## Which domain is it?

Working out the domain is part of the game. The level selection, the briefing and the bar above the game don't name it: the briefing only describes the place and asks you to watch how the world responds, and the bar shows "?". The last level is the exception: its bar shows "Clear?" from start to finish, even after the route has changed, just as its signs keep saying all is normal. The debrief then reveals the domain, or both domains for the foundry and the last level. The overview of which tool fits which domain appears only on the end screen, after the last level.

## What kind of situation was it?

When you reach the flag, the game asks what kind of situation it was, before the debrief: Clear, Complicated, Complex, Chaotic or Not sure (keys 1–5, or tap). The debrief then shows what it was, with what you said below it. For the two levels that change halfway, either domain counts. "Learn more" points out the cues to look for. The end screen shows how many domains you named correctly. Your answer is not scored and never changes the verdict.

## The levels

| # | Level | Domain | What it teaches | At work |
|---|-------|--------|-----------------|---------|
| 1 | The daily route | Clear | Sense, categorize, respond. The answer is known: follow the posted signs and don't overthink it. | Filing an expense report |
| 2 | The basement | Complicated | Sense, analyze, respond. There is a right answer, but you need expert analysis to find it. Trial and error is expensive. | Diagnosing a fault in a legacy system |
| 3 | The greenhouse | Complex | Probe, sense, respond. Run several different, safe-to-fail experiments and build on what works. | Building a community of practice, changing a team culture |
| 4 | The foundry | Chaotic | Act, sense, respond. The hall looks calm, until the floor suddenly gives way. Stabilize first; once the crisis is contained, the situation becomes complex and you switch to probing. | A data breach: contain it, then win back customers' trust |
| 5 | The daily route, again | Clear, then Chaotic | The cliff: a familiar situation on autopilot can tip into chaos. Notice the shift and act fast. | A routine deployment, until an unnoticed change takes production down |

## The four tools

The panel next to the game, the "Training complete" screen and the pause menu describe each tool in one line: what it does, never when it fits.

- **Rules:** shows the posted signs, the known best way through. Quick, but the signs don't notice when the world changes. Every level has signs, and they aren't always right.
- **Analyze:** you freeze for a moment and scan like an expert. Reveals hidden structure, if there is any. Costs time.
- **Probe:** a kit of three cheap experiments (Lure, Gust, Seed). Throw one and watch how the world reacts. Repeat the same one in the same spot and the world gets used to it, so switching kinds pays off.
- **Act:** drops a solid anchor platform under your feet, even in mid-air. Instant stability, limited supply.

## How it maps to Cynefin

Each tool stands for the response pattern of one domain:

| Domain | Response | Tool |
|--------|----------|------|
| Clear | Sense, categorize, respond (best practice) | Rules |
| Complicated | Sense, analyze, respond (good practice) | Analyze |
| Complex | Probe, sense, respond (emergent practice) | Probe |
| Chaotic | Act, sense, respond (novel practice) | Act |

The last two levels cover movement between domains: stabilizing a chaotic situation until it becomes complex, and the "cliff" where complacency in Clear tips into Chaotic. The final screen points to the domain the game doesn't play: confusion, not knowing which domain you're in.

The detailed scoring rules are in [docs/design.md](docs/design.md).

## Credit

The Cynefin framework was created by Dave Snowden. This game is an independent learning aid and is not affiliated with or endorsed by him or The Cynefin Company.

## Versions

The website always runs the latest [release](https://github.com/tschaena/cynefin-run/releases); the version is shown at the bottom of the page. What changed in each version is listed in the [changelog](CHANGELOG.md). The `main` branch can be ahead of the live version.

## Feedback and contributions

Feedback is welcome: open an issue if something is unclear, too hard, or teaches the framework wrongly. Pull requests are welcome too; please keep the game a single self-contained `index.html`. How branches, versions and releases work is described in [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)

## More projects

More of my projects are at [tschaena.github.io](https://tschaena.github.io/).
