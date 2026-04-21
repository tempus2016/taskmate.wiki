Rewards are the things children earn points toward (movie night, an hour of screen time, a LEGO set…). They're created and edited from the TaskMate Settings menu.

## Where to find it

**Settings → Devices & Services → TaskMate → Configure → Manage Rewards**

The menu lists all existing rewards plus an **Add New Reward** option.

## Reward form fields

| Field | Required | Description |
| --- | --- | --- |
| **Name** | ✅ | Display name shown on cards |
| **Description** |  | Optional longer text shown under the name |
| **Points cost** | ✅ | Fixed number of points required to earn this reward |
| **Icon** |  | An MDI icon (dropdown picker) |
| **Assigned to** |  | Which children can earn this reward. Leave empty = all children |
| **Is Jackpot** |  | If enabled, pools points from all assigned children toward one shared reward |
| **Quantity** |  | Limited stock count. Each approved claim decreases it by 1. When it reaches 0 the reward shows as **Sold Out**. Leave empty for unlimited. |
| **Expiration Date** |  | ISO date after which the reward is no longer available. Expired rewards are hidden from claim buttons. Pool allocations for expired rewards are refunded automatically at midnight. Leave empty for no expiry. |
| **Pool Reward (Savings Jar)** |  | If enabled, children deposit points into this reward's dedicated pool rather than spending from their global balance. See below. |

### Pool Reward toggle (v3.0+)

The **"Pool Reward (Savings Jar)"** switch flips a single reward between two fundamentally different behaviours:

- **Off** (default, wallet mode): Classic behaviour. The child's balance must cover the full cost. Tapping Claim creates a pending claim; approval deducts the cost from the child's balance.
- **On** (pool mode): The reward shows `[+1] [+5] [+10]` deposit buttons. Children deposit points from their spendable balance; each deposit immediately reduces `child.points` and grows the allocation. When the allocation reaches the reward cost, a Redeem button appears.

You can flip the toggle on an existing reward at any time. If you turn it off after deposits have been made, those points stay allocated until the reward is claimed or deleted — there's no auto-refund.

See [Pool Mode (Savings Jars)](Pool-Mode-(Savings-Jars)) for full semantics.

## Editing an existing reward

Pick any reward from the menu to edit it. The form is identical to the Add form but pre-filled.

At the bottom, the **Action** selector offers:

- **Save** — persist your changes
- **Delete** — remove the reward

### What happens when you delete a reward

- All pending claims for that reward are removed
- All pool allocations for that reward are cleared (points are **not** refunded to children)
- The reward disappears from every rewards card

If a reward has active pool allocations and you want to cancel it gracefully, this is currently the escape hatch — delete and recreate.

## Jackpot + Pool

You can combine **Is Jackpot** and **Pool Reward** on the same reward. Behaviour:

- The pool total is the sum of all contributing children's allocations
- Each assigned child has their own `[+1] [+5] [+10]` buttons on their own card
- Any assigned child can tap Redeem when the combined pool fills
- On approval, each contributing child loses only their own share

## Tips

- **Price rewards so savings takes days, not weeks.** Short feedback loops keep kids engaged.
- **Mix pool and wallet rewards** so kids can satisfy an impulse (10pt candy) while working toward a goal (500pt LEGO).
- **Use jackpots sparingly** — they're powerful for family goals but harder for kids to grok.

## Related

- [Rewards Card](Rewards-Card) — display and interact
- [Pool Mode (Savings Jars)](Pool-Mode-(Savings-Jars)) — the savings-jar feature
- [Services](Services) — programmatic reward operations
