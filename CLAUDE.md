# Hand & Foot scorekeeper
One of 13 card game apps that open on their own or from Card Night (porkupine0/card-night). The whole app is `index.html`: no build step. Live at https://porkupine0.github.io/Hand-Foot-Scoring/, served from `main`.

## Shared code: don't edit it here
- **Claude helper** (between `ai:css:start` / `ai:js:start` and their `end` markers) is generated. Edit `source/claude/` in card-night, then run `node source/claude/ai-inject.js ../Hand-Foot-Scoring source/claude/adapters/hand-foot.js` from there. This game's part is that adapter file. The model is set once, in `ai-module.js`.
- **Game history** (the `game history (shared module…)` block) is the same code in 12 games. This game's part is the `HX` object just above it. A fix to the shared block goes into every game.
- **Paused games** (between `pause:css:start` / `pause:js:start` and their `end` markers) is generated too. Edit `source/pause/` in card-night, then run `node source/pause/inject.js ../Hand-Foot-Scoring source/pause/adapters/hand-foot.js` from there.

## House rules (scoring is in `scoreTeam` and `breakdown`)
- Teams of 2 (2 teams, or 3 for 6 players). 4 rounds; opening melds 90 / 120 / 150 / 180. Ties stand.
- Books: clean 500, dirty 300, clean 7s 1,500. A dirty book needs more natural cards than wild ones. No all-wild books.
- Going out takes 2 dirty books and 1 clean, with both partners in their foot. No bonus for going out.
- Cards in unfinished melds count. Each black 3 left is −5. A red 3 is −500, but only if another team went out.
- The group counts its own cards and types totals. They like the round breakdown, the go-out checklist and the round 4 lead.

## Rules that must hold
- Saved data: `hand-foot-scorekeeper-v1` for the game in progress, the History key, and `hand-foot-paused-v1` for paused games (whole saved games, not in backups). Old saves and backups must keep loading, so new fields are optional.
- Every key is shared with other apps on the same site. The Claude key lives in `cards-claude-key` and never goes into a backup.
- Card Night reads this game's History and saved game directly. Changing either format means changing card-night too.
- How to play is also what the Claude helper answers from. When a rule changes, change the guide with it.
- `sw.js` loads the page from the network first, so editing `index.html` needs no cache bump.

## What the group likes in every game
Fast entry with big taps, a dealer tracker, edit and undo, gaps to the leader and the next player up, fun stats and awards, and the screen staying on.

## Checking a change
There are no test files here. For pausing or saving, run `NODE_PATH=$(npm root -g) node source/pause/check.js ../Hand-Foot-Scoring hand-foot` from card-night. For anything else, play a full game in Playwright at 390 px wide (`NODE_PATH=$(npm root -g)`, Chromium is preinstalled), check the score by hand, and check for page errors. Then push to `main`.
