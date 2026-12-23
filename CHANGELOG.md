# Changelog

All notable changes to Cynefin Run are listed here. The project uses [Semantic Versioning](https://semver.org/):

- **Major:** big changes to how the game works, such as a new level concept or new scoring.
- **Minor:** new levels, tools or features.
- **Patch:** bug fixes, balancing and wording.

## [Unreleased]

## [1.4.1] - 2026-12-23

### Added

- The page footer links to more projects, next to the version number.
- Shared links to the game show a preview with title, description and picture.

## [1.4.0] - 2026-12-19

### Added

- At the flag, the game asks what kind of situation it was: Clear, Complicated, Complex, Chaotic or Not sure (keys 1–5, or tap). The debrief says what you said and what it was, with both domains for the foundry and the last level, where either counts, and the cues to look for under “Learn more”. The end screen shows how many you named correctly. The answer is not scored and never changes the verdict.
- Signs in every level: the basement's signs point to a switch at each door, the greenhouse's arrows lead along last season's path, and the foundry's signs say “Wait for the all-clear”. They look believable but are wrong, and following them costs a zap, a fall or time. In those three levels, keeping Rules on for 30% of the run or more lowers “Right tool” to “Half right”, and the debrief says so.
- The pause menu lists what each tool does, and on desktop the tool buttons show the same line on hover.

### Changed

- The cheat sheet next to the game is gone: which tool fits which domain is now shown on the end screen, after the last level. The tool descriptions next to the game are shortened to the same one-liners as the "Training complete" screen, saying what each tool does, never when it fits. On wide screens the side column is narrower, so the game gets more room.
- The debrief fits on one screen: your verdict, then three lines: what the situation was (with your guess), what fits it, and the one thing that kept you from “Right tool”, or a line of praise. Below, “Learn more” has four sections you open one at a time: At work, About the domain (with the Cynefin map and the lesson), How to spot it, and Your numbers.
- The foundry: the stretch after the crisis is shorter. The gap of dormant vines is about half as wide, so the level ends sooner once the floor holds.

## [1.3.0] - 2026-12-19

### Added

- The domain is revealed in the debrief: the level selection, the briefing and the bar above the game no longer name it. The briefing drops the domain map and asks you to watch how the world responds, and the bar shows “?”. The last level keeps saying “Clear?”, even after the route has changed.
- Hints when you're stuck: after 40 seconds at the same checkpoint, or 3 deaths there, the greenhouse's tall wall and the foundry after the crisis show a hint, from an observation to the concrete move. They never name the domain or the fitting tool, the pause menu repeats the latest one, and the debrief notes how many you saw, without changing the verdict.

### Changed

- Level names describe a place, not how the level works: The machine room is now **The basement**, The spore garden is now **The greenhouse**, and Meltdown is now **The foundry**. Saved results are kept.
- The foundry starts as a quiet hall: for the first 5 seconds the floor holds and nothing is on fire, then the floor suddenly gives way. The 4 seconds to the first anchor count from that moment, and tools used before it don't count as crisis moves.
- The greenhouse: the intro only describes the place, and no longer explains how it behaves or points to the probe kit.
- Texts during play describe what you see and what a tool did. They no longer name the domain, quote its definition or say which tool fits after a wrong try. Analyze shows only its findings, the basement's "Ask expert" sign is now a plain "?", and the intros of the daily route, the basement and the foundry only describe the place.

### Fixed

- The foundry: after the floor stabilizes, a scan no longer says "No time!".

## [1.2.0] - 2026-12-19

### Added

- Training: a short, unscored level before Level 1 with five stations that show what running, jumping and each tool do, with on-screen prompts for keys or touch. Offered on your first Start, skippable, and listed as “0. Training” in the level selection.

### Changed

- The spore garden, and Meltdown after the calm: the garden gets used to the same probe kind thrown again and again in one spot and reacts less each time. Switching to another kind brings the full reaction back, so the Lure alone no longer gets you through.

## [1.1.0] - 2026-12-19

### Changed

- Debrief: now opens with why the fitting tool works in that level, based on what you did (for example how many seconds analysing cost you), followed by “What you did” next to “What fits” and a real-world example of the domain. Verdict, numbers and tool bars follow below.

### Fixed

- The daily route: scoring now matches the goal text, so you can use Analyze, Probe and Act once each and still get “Right tool”.

## [1.0.1] - 2026-12-19

### Added

- Version number in the page footer, linking to the release notes.

### Fixed

- Meltdown and The daily route, again: the fire front now kills you when it catches you, instead of passing through you.

## [1.0.0] - 2026-12-16

First public version.

### Added

- Five levels, one per Cynefin domain plus the cliff from Clear to Chaotic.
- Four tools (Rules, Analyze, Probe, Act) and a debrief with a verdict after each level.
- Separate views for start, level selection, briefing, game and debrief; Esc and browser Back go one view back.
- Layout for phones, desktop and wide screens.

[Unreleased]: https://github.com/tschaena/cynefin-run/compare/v1.4.1...HEAD
[1.4.1]: https://github.com/tschaena/cynefin-run/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/tschaena/cynefin-run/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/tschaena/cynefin-run/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/tschaena/cynefin-run/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/tschaena/cynefin-run/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/tschaena/cynefin-run/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/tschaena/cynefin-run/releases/tag/v1.0.0
