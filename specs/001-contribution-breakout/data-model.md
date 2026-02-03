# Data Model: Contribution Graph Breakout

## Entities

### Block

- **id**: Unique identifier
- **position**: Grid coordinates within the contribution graph
- **intensity**: 1-4 scale derived from contribution color
- **hits_remaining**: Integer, decremented on each ball collision
- **state**: active | cleared

### Ball

- **id**: Unique identifier
- **position**: X/Y coordinates within the game area
- **velocity**: X/Y vector
- **state**: active | lost

### Paddle

- **position**: X coordinate on the bottom row
- **length**: Width in grid units, capped to graph width

### Item

- **id**: Unique identifier
- **type**: add_ball | extend_paddle | shrink_paddle
- **position**: X/Y coordinates
- **state**: falling | caught | missed

### Game State

- **status**: running | clear | game_over | not_started
- **input_mode**: mouse | keyboard (last used)
- **blocks_remaining**: Integer
- **balls_active**: Integer

## Relationships

- A **Game State** contains many **Blocks**, **Balls**, and **Items**.
- **Items** may be spawned from **Blocks** when they are hit or cleared.

## Validation Rules

- **intensity** must be within 1-4.
- **hits_remaining** must be >= 0.
- **length** must be >= 1 and <= graph width.

## State Transitions

- **Block**: active -> cleared when hits_remaining reaches 0.
- **Ball**: active -> lost when it drops below the paddle.
- **Item**: falling -> caught or missed depending on collision with paddle.
- **Game State**: not_started -> running -> clear or game_over.
