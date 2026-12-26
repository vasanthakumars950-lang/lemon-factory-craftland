# Craftland Build Blueprint — Multi-Fruit Juice Factory Tycoon

This document turns the current game concept into a practical Craftland Studio build plan. It is a build specification, not an exported Craftland map. All object names, script APIs, limits, and HUD capabilities must be checked in the installed Craftland Studio version before implementation.

## 1. Target experience

A non-combat business tycoon in which players collect fruit, operate juice-processing equipment, sell drinks, earn coins, complete tasks, discover new fruit varieties, and expand their own factory.

## 2. Map layout

Target concept: an open 200 m × 200 m golden-green grassland. The actual playable dimensions must be adapted to the selected Craftland template and its resource limits.

- Central zone: main juice factory and processing line.
- Right/rear zone: large lemon mountain, stock billboard, and fruit collection interaction.
- Left/front zone: juice sales stalls and customer queue area.
- Side zone: fruit orchard/collection plots for later fruit discoveries.
- Remaining space: roads, trees, employee area, storage, expansion plots, and decoration.

Build a small representative section first. Measure scene/object cost before duplicating scenery across the full map.

## 3. Fruit progression

Starting fruit: Lemon. The original lemon stock target is 100,000,000.

Proposed discovery sequence, based on cumulative fruit collected:
- 100,000: Orange
- 200,000: Strawberry
- 300,000: Mango
- 400,000: Watermelon
- 500,000: Pineapple
- 600,000: Apple
- 700,000: Grapes
- 800,000: Pomegranate

A HUD sticker near the coin balance should show:
- Next fruit name and icon.
- Current cumulative collection progress.
- Progress bar.
- Remaining fruits to unlock.

Unlocks should be awarded by trusted game logic, not by a client-only counter. Fruit discovery unlocks the new fruit area/collection option; it should not automatically grant unlimited stock or free machines.

## 4. Collection equipment

Proposed gameplay tiers:
- Hands: free, 10 fruits per collection action.
- Small basket: 500 coins, 100 fruits capacity.
- Large basket: 1,500 coins, 250 fruits capacity.
- Collection trolley: 5,000 coins, 500 fruits capacity.
- Heavy trolley: 12,000 coins, 750 fruits capacity.
- Fruit excavator: 30,000 coins, 1,000 fruits per load.
- Advanced excavator: 75,000 coins, 2,500 fruits per load.
- Industrial loader: 180,000 coins, 5,000 fruits per load.

These are provisional economy values. Verify that the selected Craftland objects can support the required interaction and capacity logic.

## 5. Juice production chain

A standard production chain should be represented in the factory as:
1. Fruit collection point / input hopper.
2. Fruit washer.
3. Fruit sorter.
4. Fruit cutter or crusher, where appropriate.
5. Juice extractor or blender.
6. Filter / mixing tank.
7. Cooling or finishing station, depending on product.
8. Bottle filler.
9. Bottle capper / label station.
10. Finished-product pickup or sales counter.

Proposed starter batch examples:
- Manual squeezer: 5 fruits → 5 servings.
- Small juicer: 20 fruits → 20 bottles.
- Fresh juice extractor: 50 fruits → 50 bottles.
- Commercial juicer: 100 fruits → 100 bottles.
- Industrial juicer: 250 fruits → 250 bottles.
- Mega processor: 500 fruits → 500 bottles.
- Ultimate processor: 1,000 fruits → 1,000 bottles.

These are game-balance ratios, not real-world manufacturing claims. Actual recipes should vary by fruit and product. Mixed-fruit recipes consume each listed fruit input separately.

## 6. Proposed machine purchase prices

All prices are game coins and are provisional:
- Basic hand juicer: free.
- Small juice machine: 2,500.
- Fresh juice machine: 7,500.
- Iced juice machine: 15,000.
- Shake machine: 25,000.
- Slush machine: 40,000.
- Sparkling juice machine: 65,000.
- Mega juice processor: 120,000.
- Ultimate juice processor: 250,000.
- Industrial juice line: 500,000.

Supporting equipment:
- Fruit washer: 1,000.
- Fruit cutter: 2,500.
- Juice extractor: 7,500.
- Cooling machine: 5,000.
- Bottle filling line: 12,000.
- Mixing tank: 35,000.
- Bottle capper: 4,000.
- Label printer: 3,000.

Do not expose every machine for purchase at the start. Gate higher tiers behind business milestones and fruit discoveries.

## 7. Sales stalls and product examples

Proposed stalls: fresh juice, iced juice, shakes, slush, sparkling juice, and mixed-fruit specials.

Suggested sample menu prices:
- Fresh lemon juice: 15 coins.
- Orange juice: 20 coins.
- Strawberry juice: 25 coins.
- Mango juice: 25 coins.
- Watermelon juice: 20 coins.
- Pineapple juice: 25 coins.
- Apple juice: 20 coins.
- Grape juice: 25 coins.
- Pomegranate juice: 30 coins.
- Mixed-fruit smoothie: 60 coins.

These are sale prices, not profit. Production must consume fruit and packaging and account for machine running costs and salaries.

## 8. HUD and tasks

HUD should remain readable on mobile:
- Coin balance.
- Current fruit stock / collected total.
- Next fruit discovery sticker and progress bar.
- Current task list with progress.
- Machine status and finished product count.
- Optional business level / XP.

Example daily tasks:
- Collect 500 fruits.
- Produce 200 bottles.
- Serve 20 customers.
- Complete one mixed-fruit order.
- Upgrade one machine.

Rewards are provisional and must be balanced against running costs. Tasks should not be infinitely repeatable for unlimited money. Prefer a daily refresh plus longer-term milestones.

## 9. Economy and difficulty

- Fruit is consumed by production; bottles/packaging are also consumed.
- Salaries and machine running/maintenance costs create ongoing expenses.
- Higher-capacity machines cost more and should require progression.
- Customer demand and sales throughput should be limited by stall capacity and service speed.
- New fruit discovery unlocks content but does not remove the need to buy equipment.
- Keep early progression approachable; make mid- and late-game expansion require saving and planning.
- Validate all purchases, stock deductions, rewards, and unlocks in trusted game logic wherever Craftland supports it.

## 10. Craftland implementation mapping

| Game system | Craftland implementation approach to validate |
|---|---|
| Land, buildings, trees, machines | Place supported scene objects and props |
| Fruit collection | Interactable objects, triggers, or supported scripted interactions |
| Machine operation | Interaction points and state transitions |
| Coins and stock | Server-side/player state where supported |
| Fruit unlock milestones | Progress variables and unlock events |
| Tasks and rewards | Objective/progress tracking and validated rewards |
| HUD progress sticker | Custom HUD elements if supported in the editor version |
| Customer service | NPC/interactive-object behavior if supported |
| Multiplayer factory ownership | Per-player state and isolation, subject to supported APIs |

Never assume ordinary browser JavaScript or Three.js code can be pasted into Craftland scripts. Use only API names and script patterns confirmed in the official documentation/editor.

## 11. Build and test sequence

1. Open Craftland Studio and select a suitable template.
2. Create a compact test map with a spawn point, fruit collection object, one machine, and one sales counter.
3. Verify player interaction and supported script events.
4. Verify whether player-specific coins and fruit counts can be stored and updated.
5. Test a single production transaction: consume fruit, wait/process, create output, sell output, award coins.
6. Test the HUD progress sticker and one task.
7. Check multiplayer isolation if the chosen mode supports it.
8. Measure scene/resource usage before expanding the layout.
9. Only then duplicate the layout and add the remaining fruit types, machines, stalls, and decorations.
10. Test the complete map in Craftland Studio before publishing and sharing its map code.

## 12. Acceptance checklist

- [ ] Player can collect the starting fruit.
- [ ] Collection respects equipment capacity.
- [ ] Production consumes the correct fruit amount.
- [ ] Production creates the correct output amount.
- [ ] Sales deduct stock and award the correct coins.
- [ ] The next-fruit HUD shows accurate progress.
- [ ] Fruit unlocks at each 100,000-fruit milestone.
- [ ] Tasks track progress and pay rewards only once per task cycle.
- [ ] Costs and running expenses prevent effortless unlimited expansion.
- [ ] Multiplayer players cannot alter another player's business state.
- [ ] Map remains within Craftland's current object/resource limits.
