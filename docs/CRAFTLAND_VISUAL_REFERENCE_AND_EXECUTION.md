# Craftland Visual Reference & Execution Plan

This plan adapts Lemon Factory Tycoon to the actual Craftland Studio creation workflow, rather than treating Craftland as a generic browser-based 3D engine.

## Research references reviewed

Official Garena references:
- Design Your Own Scenery (Free Fire India Official): https://www.youtube.com/watch?v=Kp1hxYn7VrI
- Craftland — How to Play (Free Fire India Official): https://www.youtube.com/watch?v=xm_cHuSAKFc
- Official Craftland creator video library: https://ffcraftland.garena.com/en/community/videos/
- Official Create and Publish Map guide: https://ffcraftland-pre.garena.com/en/tutorial/cl/3-40

The official creator library groups learning topics around scene editing, frequently used objects, resource management, economy, coding, UI, camera, performance, time axis, cinematics, and sound effects/events. Confirm exact names and available features in the user's installed editor version.

Note: video search results and official tutorial pages were reviewed. The video player itself was not accessible for full playback in this research session. The phrase "spin for seed" did not resolve to a clearly identifiable Craftland video or map title; keep it as an unconfirmed reference until the user clarifies its exact title or shares a link.

## 1. Visual direction

Target visual identity:
- Bright, polished, colourful 3D tycoon environment.
- Golden-green grassland, sunny daylight, soft shadows, clean roads and clearly separated business zones.
- Large readable factory silhouettes and colourful fruit-themed signs.
- Machines should look like recognizable processing stations, even if Craftland requires them to be represented by combinations of available props.
- Use consistent fruit colours and signage so players can recognize each production area from a distance.
- Prioritize readable gameplay and smooth performance over excessive decoration or thousands of small objects.

Do not assume custom imported models, arbitrary textures, or unrestricted object placement are supported. First inspect the current asset library and resource manager.

## 2. Scene composition / map blocking

Build the map in layers, using the editor's available terrain, scene objects, props, and placement tools:

### Main landmarks
1. Spawn / welcome plaza: map title, short instructions, and visible route signs.
2. Lemon collection landmark: large lemon-themed pile or orchard, collection interaction point, and stock sign.
3. Main factory: clearly separated fruit intake, washing/sorting, cutting/crushing, juicing, mixing, bottling, and dispatch stations.
4. Sales avenue: several visually distinct juice stalls, queue lanes, counter props, and menu boards.
5. Fruit discovery garden: locked/available fruit plots with signs showing the next unlock milestone.
6. Staff and expansion zone: staff building, training area, storage, and future construction pads.

### Layout principles
- Keep the first playable route obvious: spawn → collect → process → sell → upgrade.
- Use roads, floor colours, fences, signs, and lighting to communicate zones.
- Leave enough clear space around interactive objects so players can approach them.
- Use repeated prop groups only after checking the map's scene/resource cost.
- Build a compact vertical slice before attempting the full 200 × 200 m concept. The 200 × 200 m measurement is a design target, not a confirmed Craftland map dimension.

## 3. Editor workflow mapped to our project

### A. Create map and choose template
- Create a new map and choose the mode/template available in the current editor.
- Select the most open suitable environment.
- Configure only the minimum player/team settings required for testing.
- Save a working draft before large edits.

### B. Basic scene editing
- Establish terrain, floor, roads, boundaries, and player spawn.
- Place the main landmarks using large simple shapes first.
- Use preview mode and test play to check scale, navigation, and sightlines.
- Adjust camera position and camera speed for comfortable editing and playtesting.

### C. Frequently used objects / asset library
- Search the available object categories for factory buildings, counters, crates, tanks, pipes, signs, trees, lights, and decorative fruit-like props.
- Prefer built-in assets where possible.
- If an exact fruit or machine model is unavailable, use a clear themed prop arrangement and a sign; do not pretend the prop itself performs a function.
- Keep a small asset inventory in the project notes, including the actual asset names chosen in the editor.

### D. Resource manager and performance
- Check scene/resource usage after each zone.
- Prioritize high-value landmarks and interactive objects.
- Reduce duplicate decorations and unnecessary small props if performance or resource usage rises.
- Test on the target device class, especially mobile.
- Do not commit to the entire orchard, fruit mountain, or many stalls until a small test section performs acceptably.

### E. Economy
- Use the editor's supported economy features only after confirming how its shop, currency, and purchase rules work.
- Implement game-coin costs for collection tools, machines, stalls, and upgrades where supported.
- Keep the previously documented prices provisional until tested in the Craftland economy system.
- Ensure rewards cannot be repeated infinitely through one interaction.

### F. Coding / gameplay logic
Prototype one transaction at a time:
1. Player interacts with fruit pickup.
2. Fruit count increases by a defined amount.
3. Player interacts with one juicer.
4. Required fruit is deducted.
5. A processing state or timer completes.
6. Product count increases.
7. Player sells product at one counter.
8. Coins increase by the configured reward.

Then add fruit milestone progress, one task, one machine purchase, and one upgrade. Only use scripting blocks/events and APIs actually exposed by the editor. Do not paste Three.js/browser code into Craftland scripts.

### G. UI
First UI pass should show:
- Coin balance.
- Current fruit count.
- Next fruit discovery name.
- Progress to the next 100,000-fruit milestone.
- One or two active tasks.
- Interaction prompt or machine state if supported.

Keep labels short and readable on mobile. Test safe margins and visibility during play.

### H. Audio, camera, and polish
- Add restrained collection, machine, sale, and unlock feedback only if supported by available sound/event features.
- Use camera and cinematic tools sparingly for map intro or milestone celebrations.
- Keep normal gameplay camera clear and responsive.
- Recheck performance after adding sound, effects, and animated props.

## 4. First playable vertical slice

Do not build the whole factory first. The first Craftland test should contain only:
- One spawn point and a short path.
- One lemon collection station.
- One basic juicer.
- One sales counter.
- A coin/fruit UI display if supported.
- One small task and one unlock progress display if supported.

Success criteria:
- The player can find the collection station without guidance.
- Fruit collection changes the correct count.
- The juicer consumes fruit and produces a product.
- The sales counter exchanges product for coins.
- The UI reflects the state correctly.
- The map runs smoothly on the intended device.

## 5. Full build order after the vertical slice works

1. Expand the main factory and add clear production zones.
2. Add the sales avenue and customer presentation.
3. Add the fruit discovery garden and 100,000-fruit milestones.
4. Add additional fruit types and recipe interactions.
5. Add more machines and their purchase/upgrade gates.
6. Add task board and balanced rewards.
7. Add employee/staff systems only where Craftland's supported NPC and scripting features allow them.
8. Add decorations, companion-themed characters, audio, and milestone effects if supported.
9. Test solo and multiplayer behaviour separately.
10. Optimize resource use, then publish through Craftland Studio and record the published map code.

## 6. What remains unverified

- Exact current editor version and feature availability.
- Exact asset names for fruits, factory machines, counters, and NPCs.
- Whether the current mode supports persistent per-player progression.
- Whether custom HUD elements can display all desired dynamic values.
- Whether staff/customer AI and per-player factory ownership are supported in the intended mode.
- Actual map dimensions and resource limits.
- The user's intended "spin for seed" reference.

These must be checked in the editor or confirmed with a direct video/link before they are treated as implementation facts.
