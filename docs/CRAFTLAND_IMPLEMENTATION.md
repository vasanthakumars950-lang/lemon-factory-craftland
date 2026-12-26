# Craftland Implementation Plan

## Platform architecture

Craftland documentation distinguishes server-side scripts (called Primitive Scripts in the editor) from client-side scripts (User-side Scripts). Multiplayer-critical state and persistent results belong on the server side. Client scripts handle local presentation and input, and communicate with server logic through configured custom events.

Official references:
- Craftland API overview: https://ffcraftland.garena.com/en/docs/api
- Server-side and client-side scripts: https://ffcraftland.garena.com/en/tutorial/undefined/4-107/
- Craftland editor troubleshooting and map resource limits: https://ffcraftland.garena.com/en/tutorial/undefined/4-90/

## Implementation phases

### Phase 0 — Validate the editor environment
- Confirm the exact Craftland Studio version and available scripting APIs.
- Confirm map object/resource limits and available interactive entities.
- Build a small test map and verify server/client custom-event communication.
- Record the supported APIs and script format before authoring gameplay scripts.

### Phase 1 — Player and factory foundation
- Establish a separate factory state for each player.
- Define server-authoritative player progression: lemons, coins, business XP, unlocks.
- Prevent one player's actions from changing another player's factory state.

### Phase 2 — Lemon collection
- Prototype hand, basket, trolley, and excavator collection interactions.
- Enforce the excavator's 1,000-lemon load capacity.
- Route accepted lemon quantities to production inputs.

### Phase 3 — Production
- Prototype one juice machine with validated lemon input, processing duration, and output.
- Add machine tiers and upgrade values after the prototype is stable.
- Add manual and automatic routing only where supported by the editor.

### Phase 4 — Customers and economy
- Prototype customer spawn, queue, order, payment, and satisfaction.
- Validate all currency rewards and purchases on the server.

### Phase 5 — Staff and expansion
- Add employee records, role assignment, skill EXP, promotions, salaries, resignation, and rehire.
- Add training and capacity upgrades.
- Add factory building upgrades and new buildings after map budget testing.

### Phase 6 — Multiplayer testing
- Test simultaneous collection and purchases.
- Test isolated factory ownership and leaderboard updates.
- Test reconnects, persistence, and invalid/repeated requests.

## Engineering guardrails

- Do not invent Craftland API names or assume ordinary JavaScript/Lua code will run in Craftland.
- Do not trust client-reported currency, inventory, customer purchases, or staff progression.
- Keep server-side logic authoritative for shared and persistent state.
- Measure object/resource cost early; the official editor documentation describes a map-wide scene cost limit.
- A GitHub repository is for source and documentation. It does not automatically import or publish a playable Craftland map.
