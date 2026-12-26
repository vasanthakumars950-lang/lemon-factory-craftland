# Game Design — Lemon Factory Craftland

## 1. Game concept

Players build a lemon-juice business around a huge lemon field. The long-term collection milestone is **100 million lemons**. Players collect resources, operate production, serve customers, develop staff, and expand their own factories.

## 2. Modes and competition

- Solo play.
- Multiplayer play.
- Each player has a separate factory and business progression.
- Competition can use leaderboards and comparable business milestones; one player's factory does not consume another player's stock.

## 3. Lemon collection

Collection methods:
1. Hands.
2. Baskets.
3. Trolley.
4. Auto lemon excavator.

The excavator supports automatic and player-controlled operation. Manual operation includes driving and controlling the digging arm. Each load holds **1,000 lemons** and can be unloaded manually or automatically.

Collected lemons are routed directly to juice machines rather than being placed in a separate warehouse. A central feeding/conveyor system branches to multiple machines. Players may choose manual routing or automatic distribution.

## 4. Juice production

Machine product tiers:
- Basic lemon juice.
- Fresh lemonade.
- Cold juice.
- Mega juice.
- Ultimate juice.

Upgrade dimensions:
- Processing speed.
- Processing capacity.
- Juice value and quality.
- Machine automation.

Production should be represented with clear input/output quantities and server-validated rewards.

## 5. Customers and shop

Customers spawn according to a configurable customer spawn rate. Upgrades can increase customer throughput and sales capacity.

Customer flow:
1. Spawn automatically.
2. Enter the shop and queue.
3. Order a juice variety.
4. Wait while the order is prepared.
5. Purchase the drink.
6. Give a satisfaction rating based on service and quality.

Customer satisfaction influences reputation, prices, and future sales. Customer patience and waiting-time improvements can be upgraded.

## 6. Staff

Roles:
- Lemon collector.
- Processing worker.
- Cashier.
- Supervisor / management role (planned role; confirm final scope during implementation).

Staff are hired for a fixed agreed salary. Salary is deducted at regular intervals. Staff gain EXP from working time and completed tasks. EXP improves skill levels and promotion rank.

Promotion ranks:
- Beginner.
- Skilled.
- Expert.
- Master.
- Professional.

Promotion is automatic when the required EXP threshold is reached. Rank progression improves skill effectiveness and salary tier. Salary is not randomly increased; progression is tied to earned EXP and promotion. If the player reduces an employee's agreed salary, that employee resigns immediately. A resigned employee may be rehired later and retains their skills, EXP, rank, and salary-tier profile.

Recruitment market:
- Random new workers.
- Fixed workers with different starting skills and experience.
- Previously resigned workers available for rehire.

Employees have individual skill levels across relevant work categories. Players may reassign workers, but a worker performs best in roles matching their skills. Training uses both coins and staff EXP.

Starting employee capacity: **20 per player**. Capacity upgrades use coins and business XP.

## 7. Economy and progression

Rewards include:
- Coins.
- Player/business XP.
- Staff EXP.
- Special rewards.
- Machine and facility unlocks.

Costs include:
- Hiring salaries.
- Staff training.
- Machine upgrades.
- Factory expansion.
- Customer and capacity upgrades.

All currency changes and reward grants must be validated by authoritative game logic.

## 8. Factory expansion

Players can upgrade existing factory buildings and construct additional buildings. Final building categories remain to be confirmed.

## 9. UI principles

Keep management controls readable and simple:
- Lemon total and progress to 100 million.
- Coins and XP.
- Machine status and production counts.
- Customer queue and satisfaction.
- Staff roster, role, skill, EXP, rank, and salary.
- Upgrade and expansion controls.

## 10. Design decisions still open

- Final list of building categories.
- Exact machine processing rates and upgrade costs.
- Customer spawn limits and satisfaction formulas.
- Staff EXP thresholds, salary tiers, and training costs.
- Map layout, object budget, and visual scale after a Craftland prototype is tested.
