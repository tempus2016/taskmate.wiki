TaskMate exposes a set of Home Assistant services for automations, scripts, and custom frontend integrations.

Every service is in the `taskmate.*` namespace and accepts parameters via the standard `service_data` / `data` key.

## Chore services

### `taskmate.complete_chore`
Mark a chore as completed by a child.

| Field | Required | Description |
| --- | --- | --- |
| `chore_id` | ✅ | ID of the chore |
| `child_id` | ✅ | ID of the child |

### `taskmate.approve_chore`
Approve a completed chore and award points.

| Field | Required | Description |
| --- | --- | --- |
| `completion_id` | ✅ | ID of the pending chore completion |

### `taskmate.reject_chore`
Reject a completed chore. No points awarded.

| Field | Required | Description |
| --- | --- | --- |
| `completion_id` | ✅ | ID of the pending chore completion |

### `taskmate.add_chore`
Create a chore dynamically (for automations).

| Field | Required | Description |
| --- | --- | --- |
| `name` | ✅ | Chore title |
| `description` |  | Optional details |
| `points` |  | Point value (default 10) |
| `assigned_to` |  | List of child IDs (empty = all) |
| `time_category` |  | `morning` / `afternoon` / `evening` / `night` / `anytime` |
| `one_shot` |  | Single-day auto-expiring chore (boolean) |
| `requires_approval` |  | Parent approval required (boolean, default true) |

## Reward services

### `taskmate.claim_reward`
A child claims a reward. Creates a pending claim awaiting parent approval.

For **wallet-mode** rewards: child's balance must cover the cost.
For **pool-mode** rewards: the child's pool allocation must equal or exceed the cost (i.e. the pool is full).

| Field | Required | Description |
| --- | --- | --- |
| `reward_id` | ✅ | ID of the reward |
| `child_id` | ✅ | ID of the claiming child |

### `taskmate.approve_reward`
Approve a pending reward claim. For wallet rewards, deducts cost from the child's balance. For pool rewards, clears the allocation (points were already deducted at deposit time).

| Field | Required | Description |
| --- | --- | --- |
| `claim_id` | ✅ | ID of the pending reward claim |

### `taskmate.reject_reward`
Reject a pending reward claim. For wallet rewards, no action (points were never deducted). For pool rewards, allocation stays in place — child can Redeem again.

| Field | Required | Description |
| --- | --- | --- |
| `claim_id` | ✅ | ID of the pending reward claim |

### `taskmate.allocate_points_to_pool` (v3.0+)
Move points from a child's spendable balance into a specific reward's pool.

Allocations are **locked** — there is no matching withdraw service. The requested amount is silently capped at whichever is lowest:
- The requested `points`
- The child's current spendable balance
- The pool's remaining capacity (`reward.cost − already_allocated`)

Logs a negative `PointsTransaction` for audit.

| Field | Required | Description |
| --- | --- | --- |
| `child_id` | ✅ | ID of the child making the deposit |
| `reward_id` | ✅ | ID of the reward pool |
| `points` | ✅ | Points to allocate (integer ≥ 1) |

**Example:**
```yaml
service: taskmate.allocate_points_to_pool
data:
  child_id: 8a3b2c1d4e5f6789
  reward_id: 1f2e3d4c5b6a7890
  points: 5
```

**Errors:**
- `ValueError: No spendable points available` — child has no uncommitted points
- `ValueError: Pool for reward 'X' is already full`
- `ValueError: Points to allocate must be at least 1`

## Points services

### `taskmate.add_points`
Add bonus points to a child.

| Field | Required | Description |
| --- | --- | --- |
| `child_id` | ✅ | ID of the child |
| `points` | ✅ | Points to add |
| `reason` |  | Optional reason logged to activity |

### `taskmate.remove_points`
Remove points from a child.

| Field | Required | Description |
| --- | --- | --- |
| `child_id` | ✅ | ID of the child |
| `points` | ✅ | Points to remove |
| `reason` |  | Optional reason |

## Penalty services

### `taskmate.add_penalty`
Create a reusable penalty definition.

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `name` | ✅ | — | Penalty name |
| `points` | ✅ | — | Points to deduct when applied (1–10000) |
| `description` | | `""` | Optional description |
| `icon` | | `mdi:alert-circle-outline` | MDI icon |
| `assigned_to` | | all children | List of child IDs this penalty applies to |

### `taskmate.update_penalty`
Update an existing penalty. Only supplied fields are changed.

| Field | Required | Description |
| --- | --- | --- |
| `penalty_id` | ✅ | ID of the penalty to update |
| `name` | | New name |
| `points` | | New points value (1–10000) |
| `description` | | New description |
| `icon` | | New MDI icon |
| `assigned_to` | | New child ID list |

### `taskmate.remove_penalty`
Delete a penalty definition.

| Field | Required | Description |
| --- | --- | --- |
| `penalty_id` | ✅ | ID of the penalty to remove |

### `taskmate.apply_penalty`
Apply a penalty to a child — deducts points and logs a `PointsTransaction` to the activity feed.

| Field | Required | Description |
| --- | --- | --- |
| `penalty_id` | ✅ | ID of the penalty to apply |
| `child_id` | ✅ | ID of the child |

> **Note:** A child's balance can go negative when a penalty is applied.

## Bonus services

### `taskmate.add_bonus`
Create a reusable bonus definition.

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `name` | ✅ | — | Bonus name |
| `points` | ✅ | — | Points to award when applied (1–10000) |
| `description` | | `""` | Optional description |
| `icon` | | `mdi:star-circle-outline` | MDI icon |
| `assigned_to` | | all children | List of child IDs this bonus applies to |

### `taskmate.update_bonus`
Update an existing bonus. Only supplied fields are changed.

| Field | Required | Description |
| --- | --- | --- |
| `bonus_id` | ✅ | ID of the bonus to update |
| `name` | | New name |
| `points` | | New points value (1–10000) |
| `description` | | New description |
| `icon` | | New MDI icon |
| `assigned_to` | | New child ID list |

### `taskmate.remove_bonus`
Delete a bonus definition.

| Field | Required | Description |
| --- | --- | --- |
| `bonus_id` | ✅ | ID of the bonus to remove |

### `taskmate.apply_bonus`
Apply a bonus to a child — awards points and logs a `PointsTransaction` to the activity feed.

| Field | Required | Description |
| --- | --- | --- |
| `bonus_id` | ✅ | ID of the bonus to apply |
| `child_id` | ✅ | ID of the child |

## Miscellaneous

### `taskmate.set_chore_order`
Set the per-child display order of chores.

| Field | Required | Description |
| --- | --- | --- |
| `child_id` | ✅ | ID of the child |
| `chore_order` | ✅ | Ordered list of chore IDs |

### `taskmate.preview_sound`
Preview a completion sound in the browser.

| Field | Required | Description |
| --- | --- | --- |
| `sound` | ✅ | Sound identifier (coin, levelup, fanfare, chime, powerup, etc.) |

## Service Side Effects

Several services trigger additional actions beyond their primary purpose:

### `approve_chore`
- Applies the **weekend multiplier** if the current day is Saturday or Sunday (see [Bonus Points](Bonus-Points))
- Checks and awards **streak milestone bonuses** if the child hits a configured milestone
- Records the child as a **perfect week candidate** (checked Monday at midnight)
- Updates the child's **current streak** and **best streak**
- Creates a `PointsTransaction` audit record
- Sends a **notification** (persistent + optional push) if a notify service is configured

### `reject_chore`
- **Decrements** the child's current streak by 1 (does not reset to 0)
- Does not award any points

### `approve_reward`
- For **wallet rewards**: deducts cost from the child's balance
- For **pool rewards**: clears the child's allocation (points were already deducted at deposit time)
- For **jackpot pool rewards**: each contributing child loses only their own deposited share
- Decrements the reward's **quantity** by 1 (if limited stock)

### `claim_reward`
- Sends a **notification** (persistent + optional push) for pending reward claims
- For **wallet rewards**: child's balance must cover the cost
- For **pool rewards**: child's allocation must equal or exceed the cost
- Blocked if the reward is **sold out** or **expired**

### `apply_penalty` / `apply_bonus`
- Creates a `PointsTransaction` record logged to the activity feed
- Penalty applications show with a red shield icon in the Activity Card

### `allocate_points_to_pool`
- Immediately deducts points from the child's spendable balance
- Creates a negative `PointsTransaction` for audit
- Amount is silently capped at the lowest of: requested points, spendable balance, pool remaining capacity

## Related

- [Sensor Attributes](Sensor-Attributes) — where to find IDs for automations
- [Pool Mode (Savings Jars)](Pool-Mode-(Savings-Jars)) — feature context for the pool service
