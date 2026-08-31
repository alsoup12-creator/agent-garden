# Roadmap

Agent Garden is a concept-stage project. This roadmap is a sequence of learning goals, not a fixed release promise.

## Phase 0 — Define the contract

**Goal:** turn the concept into testable product rules.

- Define the minimal agent-status schema
- Write the privacy and data-retention contract
- Decide how states transition between home, coding, waiting, reviewing, and idle
- Prototype the reward model without incentivizing fake work
- Establish an original visual identity and placeholder asset policy

**Exit signal:** the core loop can be described precisely enough to prototype, and the integration requires no prompts, code, or file contents.

## Phase 1 — Single-player feeling prototype

**Goal:** test whether the work-to-world transition feels good.

- Build one 2D pixel-style map
- Add a personal home with bed and desk
- Add movement, simple combat, monsters, and resources
- Add basic inventory or currency and visible character growth
- Simulate agent state changes before connecting a real agent
- Support instant, safe entry and exit during short wait periods

**Exit signal:** a player can work at home, enter the map during a simulated run, earn something meaningful, and return home without friction.

## Phase 2 — Local agent-state integration

**Goal:** connect real work state while proving the privacy boundary.

- Implement a local status adapter
- Map agent started, completed, failed, and cancelled states
- Expose exactly what metadata is collected
- Add pause, disable, and manual-state controls
- Measure reliability without recording work content

**Exit signal:** real agent runs drive game state consistently, and a user can verify that no prompts, code, or files are read.

## Phase 3 — Growth and map variety

**Goal:** make one map support repeat visits.

- Tune passive and active rewards
- Add richer monster and resource spawn patterns
- Add rare encounters and short world events
- Add lightweight equipment, cosmetics, or home decoration
- Prevent idle farming and excessive-work incentives

**Exit signal:** the map remains enjoyable across repeated work sessions without demanding constant attention.

## Phase 4 — Thin social layer

**Goal:** test companionship without building a full MMO.

- Add small rooms or map instances
- Synchronize presence, movement, and user-approved abstract status
- Add nearby chat
- Add mute, block, report, and basic moderation tools
- Minimize server-held identity and activity data

**Exit signal:** a small group can share the map, recognize recurring players, and talk naturally while retaining clear privacy controls.

## Phase 5 — Public experiment

**Goal:** learn whether the space creates durable social value.

- Package a low-spec desktop build
- Run a limited community test
- Observe retention by session pattern, not private work volume
- Document failures, privacy findings, and design changes
- Decide whether to deepen social systems, progression, or integrations

**Exit signal:** evidence shows whether Agent Garden should become a larger game, remain a small ambient tool, or change direction.

## Not in the initial scope

- A seamless, massive MMO world
- Reading or analyzing prompts, source code, or project files
- Competitive productivity rankings
- Complex economies or real-money trading
- Mobile and console clients
- Large-scale guild, raid, or PvP systems

