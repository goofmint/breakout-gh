# Research: Contribution Graph Breakout

## Decisions

- **Decision**: Target platform is desktop browsers via developer tools console on GitHub profile pages.
  - **Rationale**: The feature is explicitly a snippet run in Chrome DevTools on a profile page; other platforms are out of scope.
  - **Alternatives considered**: Browser extension or bookmarklet. Rejected because the requirement is a direct console snippet.

- **Decision**: Use JavaScript as the execution language for the snippet.
  - **Rationale**: The snippet runs directly in the browser console; JavaScript is the native language there.
  - **Alternatives considered**: TypeScript or compiled outputs. Rejected because compilation is not part of the usage flow.

- **Decision**: No persistent storage is required.
  - **Rationale**: Gameplay is transient and resets per snippet run.
  - **Alternatives considered**: Local storage for settings or high scores. Rejected as not required by the spec.

- **Decision**: Performance goal is smooth play at 60 frames per second on a typical desktop browser.
  - **Rationale**: Breakout-style games require smooth motion; 60 fps is the common baseline for perceived smoothness.
  - **Alternatives considered**: Lower frame targets (30 fps). Rejected due to potential choppy experience.

- **Decision**: Testing approach is lightweight: manual smoke checks against the acceptance scenarios and edge cases.
  - **Rationale**: The feature is a small interactive snippet with DOM coupling; manual validation is sufficient for the current scope.
  - **Alternatives considered**: Automated browser tests. Deferred until the feature expands beyond a single snippet.
