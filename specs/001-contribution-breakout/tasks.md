---

description: "Task list for Contribution Graph Breakout"
---

# Tasks: Contribution Graph Breakout

**Input**: Design documents from `/specs/001-contribution-breakout/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Not requested (manual smoke checks only).

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single project**: `src/`, `tests/` at repository root

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [x] T001 Create snippet and test directories at src/snippet/ and tests/manual/
- [x] T002 [P] Add empty snippet entry file at src/snippet/contribution-breakout.js
- [x] T003 [P] Add manual smoke checklist template at tests/manual/smoke-checklist.md

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core scaffolding required before any user story implementation

- [x] T004 Define game constants and shared types in src/snippet/contribution-breakout.js
- [x] T005 Implement base game state container and lifecycle hooks (init, start, stop) in src/snippet/contribution-breakout.js
- [x] T006 Implement render/update loop wrapper (tick scheduling) in src/snippet/contribution-breakout.js

**Checkpoint**: Foundation ready - user story implementation can now begin

---

## Phase 3: User Story 1 - Start Game On Contribution Graph (Priority: P1) 🎯 MVP

**Goal**: Running the snippet on a GitHub profile shows a playable overlay aligned to the contribution graph, or a clear message if the graph is missing/empty.

**Independent Test**: Run the snippet on a profile page and confirm the game starts when blocks exist, or shows the appropriate message when missing/empty.

### Implementation for User Story 1

- [x] T007 [US1] Detect and validate the contribution graph container in src/snippet/contribution-breakout.js
- [x] T008 [US1] Map contribution cells to Block objects with intensity 1-4 in src/snippet/contribution-breakout.js
- [x] T009 [US1] Render blocks, paddle, and ball aligned to the graph in src/snippet/contribution-breakout.js
- [x] T010 [US1] Show missing-graph message and stop when graph not found in src/snippet/contribution-breakout.js
- [x] T011 [US1] Show no-blocks message and stop when graph has zero blocks in src/snippet/contribution-breakout.js

**Checkpoint**: User Story 1 is independently functional

---

## Phase 4: User Story 2 - Play And Clear Blocks (Priority: P2)

**Goal**: Users can control the paddle, keep the ball in play, and clear blocks with correct hit rules and win/lose states.

**Independent Test**: Move the paddle via mouse/keyboard, hit blocks to reduce hits, clear all blocks for a win, and lose all balls for game-over.

### Implementation for User Story 2

- [x] T012 [US2] Implement paddle movement with mouse tracking and keyboard controls (left/right, H/L) in src/snippet/contribution-breakout.js
- [x] T013 [US2] Enforce paddle length cap to stay within graph width in src/snippet/contribution-breakout.js
- [x] T014 [US2] Implement ball physics and wall/paddle collision in src/snippet/contribution-breakout.js
- [x] T015 [US2] Implement block collision and hit decrement/removal in src/snippet/contribution-breakout.js
- [x] T016 [US2] Implement clear state and message (no auto-restart) in src/snippet/contribution-breakout.js
- [x] T017 [US2] Implement game-over when all balls are lost in src/snippet/contribution-breakout.js
- [x] T018 [US2] Apply last-input-wins control mode switching in src/snippet/contribution-breakout.js

**Checkpoint**: User Stories 1 and 2 are independently functional

---

## Phase 5: User Story 3 - Catch Items And Change Play (Priority: P3)

**Goal**: Falling items can be caught to add balls or change paddle length.

**Independent Test**: Trigger item drops, catch them, and verify effects apply.

### Implementation for User Story 3

- [x] T019 [US3] Add item spawn logic on block hit/clear events in src/snippet/contribution-breakout.js
- [x] T020 [US3] Implement item falling motion and collision with paddle in src/snippet/contribution-breakout.js
- [x] T021 [US3] Apply item effects: add ball, extend paddle, shrink paddle in src/snippet/contribution-breakout.js

**Checkpoint**: All user stories are independently functional

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, performance, and validation

- [x] T022 [P] Update manual smoke checklist with acceptance scenarios in tests/manual/smoke-checklist.md
- [x] T023 [P] Add usage notes to quickstart.md for messages and controls at /Users/nakatsugawa/Code/CodeRabbit/block-breaker/specs/001-contribution-breakout/quickstart.md
- [x] T024 Optimize render loop to maintain ~60 fps under typical load in src/snippet/contribution-breakout.js
- [ ] T025 [P] Validate snippet runs cleanly on a profile page per quickstart.md

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
- **Polish (Phase 6)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - no dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - builds on US1 rendering
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - builds on US2 gameplay loop

### Within Each User Story

- Core rendering before interaction
- Interaction before collision effects
- Win/lose states after collision logic

### Parallel Opportunities

- Setup tasks T002 and T003 can run in parallel
- Polish tasks T022, T023, and T025 can run in parallel

---

## Parallel Example: User Story 2

```bash
# Implement control and physics in parallel after foundational work:
Task: "Implement paddle movement with mouse tracking and keyboard controls (left/right, H/L) in src/snippet/contribution-breakout.js"
Task: "Implement ball physics and wall/paddle collision in src/snippet/contribution-breakout.js"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: User Story 1
4. Validate the game appears or shows the correct message on a profile page

### Incremental Delivery

1. Add User Story 1 → validate
2. Add User Story 2 → validate gameplay and win/lose
3. Add User Story 3 → validate items and effects

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Then parallelize US2 tasks (controls vs physics) and polish tasks
