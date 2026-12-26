# Lemon Factory Craftland

A Free Fire Craftland game concept: build and manage a lemon-juice business, collect lemons, operate production lines, serve customers, train staff, and compete with other players.

## Project status

**Foundation stage.** This repository stores the game design and implementation planning. It is not yet an exported or playable Craftland map.

## Target platform

- Garena Free Fire Craftland / Craftland Studio.
- Use Craftland's supported visual scripting and APIs.
- Keep multiplayer-critical game state authoritative on the server side.
- Use client-side scripts for local interface and feedback, communicating through supported custom events.

## Core game loop

1. Collect lemons from the large lemon field.
2. Feed collected lemons directly into juice production.
3. Process juice through upgraded machines.
4. Serve customers and earn coins and experience.
5. Hire, assign, train, and promote staff.
6. Expand the factory and improve customer satisfaction.
7. Compete through separate player-owned factories and leaderboards.

## Confirmed design highlights

- Long-term collection goal: 100,000,000 lemons.
- Collection methods: hands, baskets, trolley, and a player-controlled or automatic excavator.
- Excavator capacity: 1,000 lemons per load.
- Each player operates a separate factory.
- Starting employee capacity: 20 workers per player.
- Staff earn EXP through work and task completion; promotions improve skills and salary tier.
- Reducing an employee's agreed salary causes that employee to resign.
- Customer flow includes queues, orders, service, purchases, and satisfaction ratings.

## Repository layout

- `docs/GAME_DESIGN.md` — consolidated confirmed design.
- `docs/CRAFTLAND_IMPLEMENTATION.md` — platform constraints and implementation plan.
- `docs/CRAFTLAND_BUILD_BLUEPRINT.md` — practical multi-fruit factory layout, machine chain, economy, HUD, tasks, and staged Craftland build checklist.
- `docs/CRAFTLAND_VISUAL_REFERENCE_AND_EXECUTION.md` — visual direction and step-by-step workflow aligned to Craftland scene editing, assets, resource manager, economy, coding, UI, and performance.

## Important

Craftland has its own editor, scripting model, API availability, and map resource limits. Do not treat ordinary web-game code as Craftland code. Actual scripts and map assets must be authored and tested in the supported Craftland environment before claiming they are playable.
