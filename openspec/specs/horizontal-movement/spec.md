# horizontal-movement Specification

## Purpose

TBD - created by archiving change 'fix-arr-double-move'. Update Purpose after archive.

## Requirements

### Requirement: Single-cell move on direction switch

When ARR is active in one direction and the player presses the opposite direction key, the piece SHALL move exactly one cell in the new direction at the moment of key press. ARR timing SHALL use the current runtime value of `ARR_MS` (which may be modified by player settings).

#### Scenario: Press right while ARR is moving left

- **WHEN** ARR is actively moving the piece left (A held) AND the player presses D
- **THEN** the piece moves exactly 1 cell to the right, and ARR begins for the right direction using the current `ARR_MS` value

#### Scenario: Press left while ARR is moving right

- **WHEN** ARR is actively moving the piece right (D held) AND the player presses A
- **THEN** the piece moves exactly 1 cell to the left, and ARR begins for the left direction using the current `ARR_MS` value

#### Scenario: Release first key does not cause additional move

- **WHEN** D was pressed while A was held (piece moved 1 cell right), and the player then releases A
- **THEN** the piece does NOT move again, and ARR continues moving right uninterrupted

---

### Requirement: ARR continues on key release of the opposite direction

When two direction keys are held simultaneously and the first-pressed key is released, ARR for the still-held key SHALL continue without interruption. DAS timing SHALL use the current runtime value of `DAS_MS`.

#### Scenario: Release A while D is still held

- **WHEN** both A and D are held (D's ARR is active) AND the player releases A
- **THEN** D's ARR continues moving the piece right without any interruption or restart

#### Scenario: Release D while A is still held

- **WHEN** both A and D are held (A's ARR is active) AND the player releases D
- **THEN** A's ARR continues moving the piece left without any interruption or restart
