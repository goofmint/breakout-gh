# Smoke Checklist: Contribution Graph Breakout

## Setup

- Open a GitHub profile page with a visible contribution graph.
- Open Developer Tools console.

## Basic Checks

- Paste the snippet and confirm it runs without errors.
- Confirm a ball, paddle, and blocks appear aligned to the graph.
- Confirm the missing-graph and no-blocks messages appear in their respective scenarios.

## Controls

- Move the paddle with the mouse.
- Move the paddle with left/right arrow keys and H/L keys.
- Confirm last input source controls the paddle.

## Gameplay

- Hit blocks and confirm hit counts decrement with color intensity.
- Clear all blocks and confirm a clear message appears and play stops.
- Lose all balls and confirm game-over message appears.

## Items

- Catch item drops and confirm effects: add ball, extend paddle, shrink paddle.

## Acceptance Scenarios

- Graph missing: message appears and game does not start.
- Graph has zero blocks: message appears and game does not start.
- Clear: after last block, clear message appears and play stops.
- Game over: after all balls are lost, game-over message appears.
