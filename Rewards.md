# Rewards
 
## Managing Rewards
 
Access via **Settings → Integrations → TaskMate → Configure → Manage Rewards**.
 
---
 
## Reward Fields
 
| Field | Default | Description |
|-------|---------|-------------|
| **Name** | — | Display name shown on the rewards card |
| **Description** | `""` | Optional subtitle |
| **Cost** | `50` | Points cost — used if Override Point Value is on, otherwise calculated |
| **Icon** | `mdi:gift` | Icon shown on the rewards card |
| **Assigned To** | all | Which children can earn this reward — leave empty for all children |
| **Is Jackpot** | `false` | Pool points from all assigned children toward this reward |
| **Days to Goal** | `30` | Target number of days to earn this reward — used for dynamic pricing |
| **Override Point Value** | `false` | Use the manual Cost instead of calculating dynamically |
 
---
 
## Reward Types
 
### Dynamic Pricing (Default)
 
Leave **Override Point Value** off. Set **Days to Goal** — the number of days of consistent chore completion it should take to earn this reward.
 
TaskMate calculates the cost automatically:
 
```
Daily Expected Points = Sum of (chore.points × chore.completion_percentage / 100)
Reward Cost = Daily Expected Points × Days to Goal
```
 
This is calculated **per child** based on their assigned chores. Two children assigned the same reward will have different costs if they have different chores assigned to them.
 
**Example:**
- Child has two chores: "Homework" (5pts, 100%) and "Make Bed" (5pts, 100%)
- Daily expected = (5 × 1.0) + (5 × 1.0) = 10 pts/day
- Reward set to 14 days → cost = 10 × 14 = **140 points**
 
If you add a new chore or change point values, the reward cost recalculates automatically.
 
### Fixed Pricing
 
Enable **Override Point Value** and set a manual **Cost**. The cost will not change regardless of chores.
 
### Jackpot Rewards
 
Enable **Is Jackpot**. All assigned children's points pool together toward one shared goal.
 
- The rewards card shows a colour-coded contribution bar — each segment represents one child's contribution
- The breakdown shows each child's points contributed and their percentage of the target
- Any child can claim the jackpot reward once the pool reaches the goal
- Great for big family goals: holidays, day trips, expensive treats
 
---
 
## Reward Approval Flow
 
Claiming a reward is a two-step process to give parents control:
 
```
Child taps Claim
      ↓
Pending claim created
Points NOT deducted yet
      ↓
Parent sees claim in Parent Dashboard → Claims tab
      ↓
    Approve                    Reject
      ↓                          ↓
Points deducted           Claim cancelled
Reward granted            No points affected
```
 
After claiming, the rewards card shows **"Awaiting parent approval"** instead of the claim button.
 
The `binary_sensor.taskmate_has_pending_approvals` turns `on` when there are pending claims (as well as pending chore completions).
 
---
 
## Reward Icons
 
Available icons include:
 
`mdi:gift` `mdi:ice-cream` `mdi:pizza` `mdi:movie` `mdi:gamepad-variant` `mdi:tablet` `mdi:television` `mdi:bike` `mdi:currency-usd` `mdi:shopping` `mdi:party-popper` `mdi:swim` `mdi:sleep` `mdi:candy`
 
Any valid MDI icon can be entered manually.
 
---
 
## Smart Pricing in Practice
 
The key insight: **completion rate matters**.
 
| Child behaviour | Effect on reward cost |
|----------------|----------------------|
| Completes all chores every day | Earns reward in exactly `days_to_goal` days |
| Completes harder/extra chores | Earns reward faster |
| Skips difficult chores | Takes longer than `days_to_goal` |
| Only does easy chores | Falls behind the target pace |
 
Setting `completion_percentage_per_month` accurately on each chore is essential for the pricing to reflect reality. A chore done twice a week should be set to ~28%, not 100%.
 
---
 
## Reward IDs
 
Each reward has an auto-generated 8-character ID. To find it:
 
Developer Tools → States → `sensor.taskmate_overview` → expand attributes → look in the `rewards` array.
 
The ID is used in:
- The `reward_progress` card (`reward_id` config option)
- Service calls (`taskmate.claim_reward`, `taskmate.approve_reward`, `taskmate.reject_reward`)