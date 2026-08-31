# Agent Garden

> A concept-stage game and social space that turns AI coding-agent activity into a calm, shared world.

AI-assisted work is often solitary, even when everyone is wrestling with similar agents, waiting on similar runs, and wanting to share the small victories and absurd failures. Agent Garden explores a lightweight 2D space where those background moments become play, presence, and low-pressure conversation.

The project is at the concept stage. Everything here is open to iteration.

## The idea

Your character lives in a small personal home: part bedroom, part office, part base camp. When you start coding, the character is at the desk. When an AI coding agent begins a longer run, the world opens up: you can leave home, explore a shared map, fight monsters, gather resources, or chat with whoever happens to be nearby. When the coding session ends, your character returns home.

The inspiration is the feeling of old-school MapleStory: simple 2D movement, low-pressure grinding, familiar places, and the quiet pleasure of sharing a map with other people. Agent Garden is not trying to reproduce MapleStory or build a giant MMO. It is trying to recover that sense of place for people working with AI.

## Two-state play

Agent Garden combines two complementary loops:

1. **Passive growth while you work.** Coding and agent activity can translate into gentle background progress, without demanding attention or encouraging fake productivity.
2. **Active rewards while you wait.** During an agent run, you can step into the world for short sessions: fight, gather, discover an event, or talk to someone. Active play offers extra rewards, but is optional.

The goal is to make waiting time feel alive without turning focused work into a game that constantly interrupts you.

## One world, richer moments

The early direction favors one large, memorable map over many thin zones. A single map can support:

- Different monster and resource spawns
- Short-lived events and rare encounters
- Quiet corners for chatting or idling
- A shared sense of who is around
- Personal homes that act as private starting and return points

This keeps the world legible and social while leaving room for variety.

## Privacy by design

Agent Garden should know as little as possible.

It may receive abstract state and limited metadata such as:

- Coding
- Agent running
- Reviewing
- Debugging
- Idle or away
- Run duration or completion state

It should not read or transmit prompts, source code, file contents, project names, or other work product. Integrations should expose only the minimum status needed to drive the experience, with clear user control over what is shared.

## Visual and technical direction

- Low-spec, lightweight, and quick to enter
- 2D pixel-style presentation
- Short, interruption-friendly play sessions
- Desktop-first experimentation
- A thin online presence layer in the future, rather than full MMO infrastructure

The online layer could eventually synchronize only presence, abstract work state, nearby chat, and small world events. The core game should remain useful and enjoyable before that layer becomes complex.

## MVP

The first playable version should prove the feeling, not the scale:

- One map
- Basic movement and combat
- A small set of monsters and resources
- Simple character growth
- A personal home/office
- Agent-state-to-game-state mapping
- Minimal room presence and nearby chat

See [docs/idea.md](docs/idea.md) for the expanded concept and [ROADMAP.md](ROADMAP.md) for a phased plan.

## Current status

**Concept stage — no production implementation yet.**

This repository is a place to refine the product idea, test the core loop, build small prototypes, and learn in public. Names, mechanics, architecture, and scope may change as the project develops.

Thoughtful discussion, critique, and future contributions are welcome.

