# Notes for coding agents

This file is for AI coding agents and for anyone new to the repo. It describes how the project is set up and how changes get from a branch to the live website.

## The project

Cynefin Run is a retro jump-and-run that teaches the Cynefin framework. The README explains the game; `docs/design.md` has the scoring rules for each level.

- **One file:** the whole game (HTML, CSS, JavaScript, level data) lives in `index.html`. Keep it that way: no build step, no dependencies, no external assets apart from what the file already loads.
- **Runs everywhere:** modern desktop and mobile browsers, with keyboard and touch controls.
- **Language:** game text, docs and commit messages are in English.

## Files

| Path | What it is |
|------|------------|
| `index.html` | The game. Levels are the entries of the `LV` array; each has `build`, `fit`, `goal` and `eval`. |
| `docs/design.md` | Scoring rules, derived from `LV`. Update it whenever `fit`, `goal` or `eval` changes. |
| `README.md` | Player-facing description, controls, levels and tools. Update it when those change. |
| `CHANGELOG.md` | One entry per release, newest first. |
| `.github/workflows/deploy.yml` | Deploys a release to GitHub Pages. |

## Testing a change

There are no automated tests. Open `index.html` directly in a browser and play the affected levels. Before a release, check:

- Desktop with keyboard, and a narrow window or phone with the touch buttons.
- The wide-screen layout (window wider than 1000 px).
- Every level you changed, through to its debrief, including the verdict you expect.
- The browser console shows no errors.

## Branches and pull requests

- `main` is the next release. It must always be playable, but it is not live.
- Every change happens on its own branch, named after what it does: `feat/…`, `fix/…`, `docs/…` or `chore/…`.
- Merge into `main` only through a pull request.
- Commit messages are one plain sentence that says what changed for the player, e.g. `Meltdown: remaining holes become dormant vines after stabilizing`. Start with the level or area when it helps.
- Add a line under `## [Unreleased]` in `CHANGELOG.md` for every change a player would notice.

## Versions and releases

The website at https://tschaena.github.io/cynefin-run/ always shows the latest published GitHub release, not the latest commit on `main`.

Versions follow [Semantic Versioning](https://semver.org/), with tags like `v1.2.0`:

- **Major:** big changes to how the game works, such as a new level concept or new scoring.
- **Minor:** new levels, tools or features.
- **Patch:** bug fixes, balancing and wording.

The version shown in the page footer is `dev` in the repository. The deploy workflow replaces it with the release tag, so don't change that placeholder by hand.

To make a release:

1. In `CHANGELOG.md`, rename `## [Unreleased]` to `## [x.y.z] - YYYY-MM-DD`, add a new empty `## [Unreleased]` above it, and update the compare links at the bottom. Merge this into `main` through a pull request.
2. Create the release from `main`, e.g. `gh release create vx.y.z --target main --title vx.y.z --notes "…"`, with the changelog entry as notes.
3. Publishing the release starts the deploy workflow. Check the Actions tab and then the live site.

To roll back, run the "Deploy to GitHub Pages" workflow manually and give it an older tag.
