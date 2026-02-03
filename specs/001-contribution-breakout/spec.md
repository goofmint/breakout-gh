# Feature Specification: Contribution Graph Breakout

**Feature Branch**: `001-contribution-breakout`  
**Created**: February 3, 2026  
**Status**: Draft  
**Input**: User description: "GitHubのプロフィール画面にあるContribution Graphをブロック崩し風ゲームにするJavaScriptスニペット。Chromeの開発者ツールで実行すると、Contribution Graphに小さなボールとバーが表示されて、ブロック崩し風に遊べる。 緑の濃さによって、当てる回数が異なる。 アイテムが落ちてきて、ボールが増えたり、バーが伸びたり（逆に縮んだり）する。 全部消すとクリア バーはContribution Graphの一番下に留まる。マウス、またはキーボードの左右キー（HLキーも可能）での操作のみ"

## Clarifications

### Session 2026-02-03

- Q: What should happen if the contribution graph has zero blocks? → A: Show a message "no blocks to clear" and do not start the game.
- Q: When should game over occur with multiple balls? → A: Game over only when all balls are lost.
- Q: Can the paddle extend beyond the graph edges when enlarged? → A: The paddle is capped to stay fully within the graph width.
- Q: What happens after the player clears all blocks? → A: Stop the game and show a “clear” message (no auto-restart).
- Q: How should simultaneous mouse and keyboard input be handled? → A: The last input source used takes control until the other is used.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start Game On Contribution Graph (Priority: P1)

A user on a GitHub profile runs the snippet and immediately sees a playable breakout-style game overlay aligned to the contribution graph.

**Why this priority**: This is the core value; without a playable overlay tied to the graph, the feature does not exist.

**Independent Test**: Can be fully tested by running the snippet on a profile page and confirming the game appears and starts.

**Acceptance Scenarios**:

1. **Given** a GitHub profile page with a contribution graph visible, **When** the user runs the snippet, **Then** a ball, paddle, and blocks aligned to the graph appear and the game begins.
2. **Given** the contribution graph is not present or not visible, **When** the user runs the snippet, **Then** the user is informed that the graph is required and the game does not start.
3. **Given** the contribution graph has zero blocks, **When** the user runs the snippet, **Then** a message indicates there are no blocks to clear and the game does not start.

---

### User Story 2 - Play And Clear Blocks (Priority: P2)

A user can control the paddle with mouse or keyboard to keep the ball in play and clear contribution blocks based on their hit requirements.

**Why this priority**: The primary interaction is playing the game and clearing blocks; it defines the play experience.

**Independent Test**: Can be tested by controlling the paddle and confirming blocks take the correct number of hits and can be fully cleared.

**Acceptance Scenarios**:

1. **Given** the game is running, **When** the ball hits a block, **Then** the block's remaining hits decrease according to its contribution intensity and the block disappears when hits reach zero.
2. **Given** the game is running, **When** the user moves the mouse or presses left/right (including H/L), **Then** the paddle moves horizontally along the bottom row of the graph and the ball can be kept in play.
3. **Given** all blocks are cleared, **When** the last block is removed, **Then** a clear state is shown and gameplay stops.
4. **Given** the game is running, **When** the ball contacts the paddle, **Then** the ball remains in play and bounces away from the paddle.
5. **Given** the game is running with one or more balls, **When** all balls fall below the paddle, **Then** a game-over state is shown and gameplay stops.

---

### User Story 3 - Catch Items And Change Play (Priority: P3)

A user can catch falling items that change gameplay by adding balls or changing paddle length.

**Why this priority**: Items add the described variety and replay value beyond basic block clearing.

**Independent Test**: Can be tested by triggering item drops and confirming each item effect occurs on catch.

**Acceptance Scenarios**:

1. **Given** an item drops, **When** the paddle catches it, **Then** the item applies one of the supported effects: add a ball, extend the paddle, or shrink the paddle.

---

### Edge Cases

- If the contribution graph has no colored cells (no blocks to clear), a message is shown and the game does not start.
- How does the game handle all balls falling below the paddle?
- What happens if the contribution graph is too narrow to fit the paddle at its maximum size?
- How does the game behave if the browser window is resized mid-play?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST render a breakout-style game overlay aligned to the contribution graph when the snippet is run on a GitHub profile page.
- **FR-002**: The system MUST create blocks that correspond to contribution cells and assign hit counts based on the contribution color intensity using a consistent 1-4 scale (lightest = 1 hit, darkest = 4 hits).
- **FR-003**: The system MUST display a paddle that stays on the bottom row of the contribution graph and moves only horizontally.
- **FR-003a**: The system MUST cap the paddle length so it remains fully within the contribution graph width at all times.
- **FR-004**: Users MUST be able to move the paddle using the mouse or the keyboard left/right keys, including H/L.
- **FR-004a**: The system MUST use the most recently used input source (mouse or keyboard) as the active control method until the other is used.
- **FR-005**: The system MUST move the ball(s), detect collisions with blocks and the paddle, and update block hit counts on impact.
- **FR-006**: The system MUST remove a block when its hit count reaches zero.
- **FR-007**: The system MUST declare a clear state and stop gameplay when all blocks are removed.
- **FR-007a**: The system MUST show a clear message and must not auto-restart after all blocks are removed.
- **FR-008**: The system MUST allow items to drop from blocks and be catchable by the paddle.
- **FR-009**: The system MUST support item effects that add a ball, extend the paddle, or shrink the paddle.
- **FR-010**: The system MUST end the game when all balls fall below the paddle and present a game-over state.
- **FR-011**: The system MUST provide a clear message when the contribution graph is missing or not visible, and avoid starting the game.
- **FR-012**: The system MUST show a message indicating there are no blocks to clear and avoid starting the game when the contribution graph has zero blocks.

### Key Entities *(include if feature involves data)*

- **Block**: Represents a contribution cell with a position, color intensity, and remaining hit count.
- **Ball**: Represents a moving ball with position and velocity; multiple balls may exist.
- **Paddle**: Represents the player-controlled bar with position and length.
- **Item**: Represents a falling modifier with a type (add ball, extend, shrink) and position.
- **Game State**: Represents overall status (running, clear, game over) and current active objects.

### Assumptions

- Users run the snippet in a browser developer tools console on a GitHub profile page.
- A GitHub profile page has a visible contribution graph when the user runs the snippet.
- If all balls are lost, the game ends and indicates game over rather than auto-restarting.
- Items are optional and may not drop from every block.

### Dependencies

- A GitHub profile page with a visible contribution graph is available.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 95% of test runs on GitHub profile pages with a visible graph display a playable game overlay within 5 seconds of running the snippet.
- **SC-002**: 90% of participants in a basic usability test can clear at least one block using mouse or keyboard controls on their first attempt.
- **SC-003**: The game reaches a clear state when all blocks are removed, and reaches a game-over state when all balls are lost, in 100% of test cases.
- **SC-004**: At least 80% of participants rate the control responsiveness as 4 or higher on a 5-point scale.
