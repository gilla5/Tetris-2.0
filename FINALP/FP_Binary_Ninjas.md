---
marp: true
theme: default
paginate: true
header: "Tetris-2.0 | Binary Ninjas | Team Final Presentation (FP)"
---

<style>
h1, h2 { color: #1f4e79; }
header { color: #8a8a8a; font-size: 18px; }
table { font-size: 24px; }
</style>

# Tetris-2.0

## Team Final Presentation (FP)

Team: Binary Ninjas
Team Leader: Aiden Gill
Members: Aiden · Jacob

---

## 1. Final Demo: Gameplay

Shows:

- 3-piece next queue
- Row bombs (`B`, with a `Bombs: 0/3` counter)
- Sound toggle (`M`) for the level-speed music
- Live stats: score, level, lines, pieces, time
- Signed in as `gilla5`
- Game over summary: pieces, lines, level, time
- Restart, Sign Out, and Quit buttons
- Per-player high scores (top 3)
- Current run highlighted in the list

**Final Demo**: https://youtu.be/QMX0yVSaXJI

---

## 2. Progress: Lines of Code

| Measure | Sprint 1 (S1P) | Added in Sprint 2 | Final |
|---|---:|---:|---:|
| Game code | 1,424 | +120 | 1,544 |
| Test code | 953 | +146 | 1,099 |
| **Team total** | **2,377** | **+266** | **2,643** |

---

## 2. Progress: Burndown

Features and requirements completed:

| | Planned | Completed | Burndown |
|---|:-:|:-:|:-:|
| Sprint 1 | 30 | 30 | 100% |
| Sprint 2 | 4 | 4 | 100% |
| **Total** | **34** | **34** | **100%** |

Remaining: 0

---

<style scoped>
table { font-size: 21px; }
</style>

## 2. Progress: Tests

| Test file | Tests | Sprint |
|---|---:|:-:|
| `test_tetris_auth.py` | 56 | 1 |
| `test_tetris_features.py` | 43 | 1 |
| `test_tetris_render.py` | 10 | 1 |
| `test_tetris_cloud.py` | 27 | 2 |
| `test_tetris_extras.py` | 23 | 2 |
| `test_tetris_regression.py` | 23 | 2 |
| `test_tetris_acceptance.py` | 20 | 2 |
| **Total** | **202** | 109 + 93 |

All four test types: unit, integration, regression, and acceptance

---

## 3. Sprint 1 Summary

Goal: working prototype

- Accounts work end to end: sign up, sign in, per-player high scores
- Engine, rendering, and gameplay extras: pause, T-spins, combos, lock delay, sound, themes, animations
- Code organized into `Board`, `Piece`, `SevenBag`, and `Game`
- 109 automated tests, 2,377 lines
- Burndown: **30 / 30 (100%)**

---

<style scoped>
table { font-size: 22px; }
</style>

## 3. Sprint 1: Original Plan

| Area | Plan (from S1P) |
|---|---|
| Scope | 24 features and 20 requirements |
| Tracks | Aiden: core engine and accounts · Nathan: rendering and visual feedback · Caleb: input and controls · Jacob: audio and systems |
| Timeline | Weeks 5–9: build the prototype |
| Status at S1P | Features 18 / 24 (75%), requirements 12 / 20 (60%) |
| Next | Sprint 2: refactor into a `tetris/` package, finish the MVP, adopt `uv`, write the docs |

---

<style scoped>
table { font-size: 20px; }
</style>

## 3. Sprint 1: How the Plan Changed

| Original plan | What changed |
|---|---|
| Four members, four tracks | Two members and one with heavy workload |
| 24 features and 20 requirements | Scope set to 30 approved items, all done (30 / 30); Sprint 2 added 4 more (34 / 34) |
| 5 planned test files | 7 test files, 202 tests |
| Not in the original plan | Cloud sync server and client, row bombs, level-speed music, three themes |

---

<style scoped>
table { font-size: 21px; }
</style>

## 4. Sprint 2 Goals and Outcomes

| Goal | Outcome |
|---|---|
| **Refactoring** | Rule numbers are named constants; rules are separate from drawing, audio, and storage. Package split moved to future work |
| **MVP** | Done: 7-bag, hold, next queue, SRS wall kicks, soft and hard drop, line clears with speed, pause, game over, high scores |
| **Quality** | README, setup guide, user manual, architecture, software design, and testing documents |

---

## 4. Sprint 2 Requirements and Features

4 items, 2 requirements and 2 features:

| Type | Item | What it does |
|---|---|---|
| Requirement | 3-piece next queue | Shows the next three pieces |
| Requirement | High score cloud sync API | Syncs scores, with API-key authentication and input validation |
| Feature | Row bombs | Press `B` to use one, up to 3 per game |
| Feature | Level-speed music | Background music tied to the level, toggled with `M` |

---

## 4. Sprint 2 Burndown

| | Planned | Completed | Burndown |
|---|:-:|:-:|:-:|
| Requirements | 2 | 2 | 100% |
| Features | 2 | 2 | 100% |
| **Sprint 2 total** | **4** | **4** | **100%** |

Start: 4 remaining → End: 0 remaining

---

## 4. Sprint 2 Responsibilities

| Member | Sprint 2 responsibility |
|---|---|
| Aiden (Leader) | Engine refactor, features and requirements, cloud sync, integration, tests, documents |

---

## 4. Sprint 2 Weekly Progress

**Week 14: Final Polish, Performance Benchmarks, and Retrospective**

- Memory profiling (0 heap allocations during the gameplay loop)
- Verify a consistent 60 FPS across display configurations
- Finalize documentation and repository packaging
- LOC: 2,643 lines
- Burndown: 4 / 4 completed

**Week 15:** final progress report before the FP

---

## 4. Sprint 2 Summary

- Separated the rules from drawing, audio, files, and network; rule numbers are named constants
- Added the 3-piece next queue, row bombs, level-speed music, and high score cloud sync API
- 202 automated tests (93 new) across all four test types
- User manual, architecture, software design, and testing documents
- Burndown: ** 4 / 4 (100%)**

---

<style scoped>
table { font-size: 20px; }
</style>

## 5. Applications of Software Design

| Pattern | How it shows up in the game |
|---|---|
| **Flyweight** | Piece shapes, rotation states, and wall kick tables are built once and shared. A `Piece` stores only its kind, rotation, and position. Music loops are cached per tempo. |
| **Facade** | `CloudSync` hides the HTTP calls behind simple methods. `SoundBank` and `Music` hide sound generation and the mixer. |
| **Mediator** | The play loop sits between input, `Game`, audio, and drawing, so those parts never call each other. |
| **Observer** (event queue) | The rules add names to `game.events`. The loop reads them each frame and plays the matching sounds. |
| **State** (state field) | `Game.state` is `playing`, `paused`, or `gameover`, and actions are ignored unless the game is playing. |
| **Factory** | `SevenBag.next_piece()` hands out the next piece, and `make_server()` builds the score server. |

---

## 6. What Went Well

- Both sprints finished at 100% burndown (**34 / 34**)
- 202 automated tests across all four test types
- Accounts, high scores, and the sprint 2 features all work end to end
- Rules are separate from drawing, audio, storage, and network, which kept them easy to test

---

## 7. Schedule

| Weeks | Plan | Status |
|---|---|---|
| 5–9 | Sprint 1: prototype | Done |
| 10–15 | Sprint 2: refactor, MVP, tests, documents, final submission | Done |

Burndown is 100% (34 / 34)

---

## Summary

- Sprint 1: accounts, engine, rendering, and gameplay extras; 109 tests; ** 30 / 30**
- Sprint 2: 4 new requirements and features, 93 new tests, documents; ** 4 / 4**
- Software design: layered rules, data-driven tables, fail-soft handling
- Total burndown: **34 / 34 (100%)**

Questions?
