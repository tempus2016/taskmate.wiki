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

- `taskmate.add_penalty` — create a reusable penalty template
- `taskmate.update_penalty` — edit an existing penalty
- `taskmate.remove_penalty` — delete a penalty
- `taskmate.apply_penalty` — apply an existing penalty to a child (deducts points)

## Bonus services

- `taskmate.add_bonus` — create a reusable bonus template
- `taskmate.update_bonus` — edit a bonus
- `taskmate.remove_bonus` — delete a bonus
- `taskmate.apply_bonus` — apply an existing bonus to a child (awards points)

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

## Related

- [Sensor Attributes](Sensor-Attributes) — where to find IDs for automations
- [Pool Mode (Savings Jars)](Pool-Mode-(Savings-Jars)) — feature context for the pool service
