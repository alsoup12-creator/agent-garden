# Agent Garden: Concept Note

## 1. Why this space should exist

AI coding tools make work more capable but often more solitary. A person starts an agent, watches it run, waits, reviews the result, and tries again. The workflow is personal, yet the urge to compare experiences and casually talk with others is strong.

Most of those social moments are too small for a formal post or meeting:

- “My agent has been running for eight minutes.”
- “Did the model get slower today?”
- “I just shipped something strange and useful.”
- “Has anyone solved this kind of failure?”

Agent Garden proposes a shared place for this ambient conversation: people can work independently, see that others are around, exchange a sentence or two, and return to their tasks without social pressure.

The primary value is companionship. Making agent wait time enjoyable comes next. Character growth supports both, but should not dominate them.

## 2. Product fantasy

Each player has a personal home that combines a bed, an office, and a small base. It represents the private side of their workday.

The broad state transition is:

1. **At home / coding:** the character works at the desk while the player is focused.
2. **Agent running / world open:** the player can leave home and enter the shared map.
3. **Waiting actively:** the player fights monsters, gathers resources, encounters an event, or chats nearby.
4. **Work resumes or ends:** the character returns home and the world recedes into the background.

These transitions should feel gentle. The product must never pressure someone to interrupt focused work merely to avoid losing rewards.

## 3. The two-state game loop

### Passive growth

Legitimate work activity creates modest, capped progress. The design should reward a healthy rhythm rather than raw hours, excessive agent calls, or manufactured activity.

Possible forms include:

- Rested experience or energy
- Materials delivered after a completed run
- Home decoration progress
- Small companion or garden growth

Passive rewards provide continuity for users who want presence and atmosphere but little active play.

### Active rewards

When an agent is running, the player may choose to enter the map. Short actions produce additional rewards:

- Fight a few monsters
- Gather a nearby resource
- Join a brief world event
- Help another player
- Trade a few chat messages

Sessions should work at many lengths, from under a minute to a longer agent run. Leaving at any time should be safe.

## 4. World structure

The initial world is one large map, designed to become familiar. Its value comes from density and variation rather than geographic scale.

The map may contain:

- Common and uncommon monster spawn areas
- Resource pockets with different refresh rhythms
- Rare encounters or weather-like events
- Safe social areas
- Quiet edges for players who prefer ambient company
- Portals or doors connecting players to their own homes

A single shared map increases the chance of natural encounters and makes it possible to develop local culture: favorite idle spots, recurring jokes, recognizable regulars, and spontaneous celebrations.

## 5. Social design

Social interaction should feel closer to being near coworkers or old online-game acquaintances than entering a busy public chat room.

Useful principles:

- Nearby or room-based chat instead of one overwhelming global feed
- Small status labels that create natural conversation starters
- Easy silence: presence without an obligation to respond
- Fast mute, block, and reporting controls before public scaling
- No productivity leaderboard based on private work activity

An avatar might show a user-selected abstract state such as `Agent running · 08:42`. That state is both a game trigger and a social signal, without revealing what the person is building.

## 6. Privacy boundary

The integration layer should be deliberately narrow. It can answer questions such as:

- Is the user actively coding, waiting on an agent, reviewing, or away?
- When did the current abstract state begin?
- Did an agent run finish successfully, fail, or get cancelled?

It should not access:

- Prompt text or conversation content
- Source code or diffs
- File names or file contents
- Repository or client names
- Secrets, credentials, or environment variables
- Model outputs beyond a minimal completion state

Status collection should be local-first, transparent, revocable, and easy to pause. Online presence should share only fields the user has explicitly enabled.

## 7. Visual direction

The target is a lightweight 2D pixel-style world with expressive characters and readable animation. It should run comfortably on modest hardware alongside development tools and an AI agent.

The art direction can borrow the emotional qualities of old-school side-scrolling social RPGs—cozy scale, clear silhouettes, satisfying movement, and memorable gathering spots—without copying protected characters, maps, art, names, or assets.

## 8. Online scope

Agent Garden may eventually add a thin online presence layer rather than full MMO infrastructure. A small service could synchronize:

- Who is present in a room
- Avatar position and basic actions
- User-approved abstract status
- Nearby chat
- Small shared spawn or event state

Combat progression, inventory, and most simulation can remain local or server-light until there is evidence that stronger authority is necessary.

## 9. Questions to test early

- Does entering the world during agent runs feel natural or distracting?
- Is passive growth satisfying without encouraging fake activity?
- Does one map create companionship, or does it feel crowded or empty?
- Which status signals help conversation while preserving privacy?
- How quickly must the game open and close to fit real wait periods?
- Is nearby chat enough to create repeat social encounters?
- Which parts must be online for the concept to feel alive?

## 10. Working principle

Build the smallest version that can test the emotional loop:

> I am working alone, my agent starts running, I step into a living place, and other people are there.

Everything else is open to iteration.

