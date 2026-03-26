# sound-effects Specification

## Purpose

TBD - created by archiving change 'add-sound-effects'. Update Purpose after archive.

## Requirements

### Requirement: Sound Engine Initialization

The game SHALL initialize a Web Audio API `AudioContext` on the first call to `startGame()`, which is triggered by a user gesture (button click). The sound engine SHALL NOT create an `AudioContext` automatically on page load.

#### Scenario: AudioContext created on game start

- **WHEN** the player clicks the "開始 / 重置" button for the first time
- **THEN** an `AudioContext` is created and stored for reuse by all subsequent sound playback

#### Scenario: AudioContext reused on restart

- **WHEN** the player clicks "開始 / 重置" while an `AudioContext` already exists
- **THEN** the existing `AudioContext` is reused without creating a new one

---
### Requirement: Mute Toggle

The game SHALL provide a mute toggle button in the UI. When muted, all sound playback SHALL be suppressed. The button label SHALL reflect the current state.

#### Scenario: Toggle to muted

- **WHEN** the player clicks the mute button while sound is enabled
- **THEN** all subsequent sounds are silenced and the button label changes to indicate muted state

#### Scenario: Toggle to unmuted

- **WHEN** the player clicks the mute button while muted
- **THEN** sounds resume on the next game event and the button label changes to indicate sound-on state

---
### Requirement: Rotation Sound

The game SHALL play a short synthesized sound when a piece is successfully rotated.

#### Scenario: Piece rotated clockwise

- **WHEN** the player presses the clockwise rotation key and the rotation succeeds
- **THEN** a short rotation sound plays

#### Scenario: Piece rotated counter-clockwise

- **WHEN** the player presses the counter-clockwise rotation key and the rotation succeeds
- **THEN** a short rotation sound plays

#### Scenario: Rotation fails (wall kick exhausted)

- **WHEN** no valid rotation position is found
- **THEN** no sound plays

---
### Requirement: Hard Drop Sound

The game SHALL play an impact sound when a piece is hard-dropped and placed.

#### Scenario: Hard drop executed

- **WHEN** the player triggers a hard drop (W key or Space)
- **THEN** a low-frequency impact sound plays upon piece placement

---
### Requirement: Line Clear Sound

The game SHALL play a sound when one or more lines are cleared. The sound SHALL escalate in intensity based on the number of lines cleared simultaneously.

#### Scenario: Single line clear (1 line)

- **WHEN** exactly 1 line is cleared
- **THEN** a single ascending tone plays

#### Scenario: Double or triple clear (2–3 lines)

- **WHEN** 2 or 3 lines are cleared simultaneously
- **THEN** a two-note ascending sequence plays

#### Scenario: Tetris (4 lines)

- **WHEN** 4 lines are cleared simultaneously
- **THEN** a triumphant multi-note celebratory sequence plays

---
### Requirement: Game Over Sound

The game SHALL play a descending sound sequence when the game ends.

#### Scenario: Game over triggered

- **WHEN** a newly spawned piece overlaps existing board cells
- **THEN** a descending tone sequence plays to signal game over
