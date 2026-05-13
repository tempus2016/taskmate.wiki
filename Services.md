TaskMate exposes a set of Home Assistant services for automations, scripts, and custom frontend integrations.

Every service is in the `taskmate.*` namespace and accepts parameters via the standard `service_data` / `data` key.

## Dynamic Selectors (v3.7.0+)

All entity ID fields (`child_id`, `chore_id`, `reward_id`, `penalty_id`, `bonus_id`, `group_id`) show as **dropdown selectors** in the HA automation editor and Developer Tools → Services. The dropdown lists entity names as labels with the hex IDs as values, so you can pick "Noah" instead of typing `ef19c56175c14bd9`.

- Dropdowns refresh automatically every 30 seconds as entities are added or removed
- `custom_value` mode is enabled — you can still type a raw hex ID if you prefer
- Services without entity ID fields (e.g. `preview_sound`, `add_chore`) are unaffected
- Uses Home Assistant's native select widget — no custom styling

> **Tip:** If you need to find an ID outside the automation editor, enable the [Show IDs toggle](Admin-Panel#show-ids-v370) in the admin panel.

---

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

### `taskmate.skip_chore`
Skip today's assigned child in a rotation-mode chore and reassign to the next child in the pool.

| Field | Required | Description |
| --- | --- | --- |
| `chore_id` | ✅ | ID of the chore |

Only works for non-`everyone` assignment modes with a pool of 2+ children. The skip is ephemeral — applies only today and resets at midnight. Maximum skips per day = pool size − 1. Sticky group followers cannot be skipped individually.

### `taskmate.set_chore_manual_start`
Override the rotation to start with a specific child.

| Field | Required | Description |
| --- | --- | --- |
| `chore_id` | ✅ | ID of the chore |
| `child_id` | ✅ | ID of the child to assign |

For `alternating` mode: reorders the rotation so the chosen child is first and resets the anchor to today. For `random`/`balanced` modes: overrides today's cached assignment only — the deterministic algorithm resumes tomorrow. Clears any active skip state.

### `taskmate.complete_bonus_subtask`
Complete a bonus subtask within a parent chore.

| Field | Required | Description |
| --- | --- | --- |
| `chore_id` | ✅ | ID of the parent chore |
| `bonus_subtask_id` | ✅ | ID of the bonus subtask |
| `child_id` | ✅ | ID of the child |

The parent chore must already be completed by the same child today. The subtask cannot already be completed by that child today. See [Bonus Subtasks](Bonus-Subtasks).

## Timed task services

### `taskmate.start_timed_task`
Start or resume a timed task timer.

| Field | Required | Description |
| --- | --- | --- |
| `chore_id` | ✅ | ID of the timed chore |
| `child_id` | ✅ | ID of the child |

Starts a new session or resumes a paused one. Checks the daily cap before starting.

### `taskmate.pause_timed_task`
Pause a running timed task timer.

| Field | Required | Description |
| --- | --- | --- |
| `chore_id` | ✅ | ID of the timed chore |
| `child_id` | ✅ | ID of the child |

Closes the current time segment and marks the session as paused. Resume with `start_timed_task`.

### `taskmate.stop_timed_task`
Stop a timed task and submit for approval.

| Field | Required | Description |
| --- | --- | --- |
| `chore_id` | ✅ | ID of the timed chore |
| `child_id` | ✅ | ID of the child |

Creates a completion record. Points are calculated as `floor(total_seconds / (rate_minutes × 60)) × rate_points`, clamped to the daily cap if set. See [Timed Tasks](Timed-Tasks).

## Task group services

### `taskmate.add_task_group`
Create a task group to coordinate rotation-mode chore assignments.

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `name` | ✅ | — | Group display name |
| `policy` | ✅ | `sticky` | `sticky` (same child) or `spread` (different children) |
| `chore_ids` |  | `[]` | Ordered list of chore IDs |

```yaml
service: taskmate.add_task_group
data:
  name: "Dinner Duties"
  policy: sticky
  chore_ids:
    - abc12345
    - def67890
```

### `taskmate.update_task_group`
Update an existing task group. Only supplied fields are changed.

| Field | Required | Description |
| --- | --- | --- |
| `group_id` | ✅ | ID of the group to update |
| `name` |  | New name |
| `policy` |  | New policy |
| `chore_ids` |  | New ordered chore list |

### `taskmate.remove_task_group`
Delete a task group. Chores revert to independent rotation.

| Field | Required | Description |
| --- | --- | --- |
| `group_id` | ✅ | ID of the group to remove |

See [Task Groups](Task-Groups) for full details on sticky and spread policies.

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

## Badge services

### `taskmate.add_badge`
Create a custom badge with optional criteria and point bonus.

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `name` | ✅ | — | Badge display name |
| `description` | | `""` | Description text |
| `icon` | | `mdi:medal` | MDI icon |
| `tier` | | `bronze` | `bronze`, `silver`, `gold`, or `platinum` |
| `point_bonus` | | `0` | Bonus points awarded when earned |
| `criteria` | | `[]` | List of `{metric, operator, value}` objects — AND-evaluated |
| `assigned_to` | | all children | List of child IDs (empty = all) |
| `notify_on_earn` | | `true` | Fire notifications when earned |

```yaml
service: taskmate.add_badge
data:
  name: "Super Reader"
  description: "Complete 50 chores and maintain a 7-day streak"
  icon: mdi:book-open-variant
  tier: gold
  point_bonus: 25
  criteria:
    - { metric: total_chores, operator: ">=", value: 50 }
    - { metric: current_streak, operator: ">=", value: 7 }
```

### `taskmate.update_badge`
Update an existing badge. Only supplied fields are changed. Built-in badges allow editing `point_bonus`, `tier`, `assigned_to`, `notify_on_earn`, and `enabled` — criteria, name, description, and icon are frozen.

| Field | Required | Description |
| --- | --- | --- |
| `badge_id` | ✅ | ID of the badge to update |
| `name` | | New name (custom only) |
| `description` | | New description (custom only) |
| `icon` | | New icon (custom only) |
| `tier` | | New tier |
| `point_bonus` | | New point bonus |
| `criteria` | | New criteria list (custom only) |
| `assigned_to` | | New child ID list |
| `notify_on_earn` | | New notification setting |

### `taskmate.remove_badge`
Delete a custom badge. Built-in badges cannot be removed — disable them via `update_badge` instead.

| Field | Required | Description |
| --- | --- | --- |
| `badge_id` | ✅ | ID of the badge to remove |

### `taskmate.award_badge_manually`
Manually award a badge to a child, bypassing criteria evaluation. Credits point bonus and fires notification if `notify_on_earn` is true.

| Field | Required | Description |
| --- | --- | --- |
| `badge_id` | ✅ | ID of the badge to award |
| `child_id` | ✅ | ID of the child |

### `taskmate.revoke_badge`
Revoke a previously awarded badge. Automatically reverses any point bonus that was credited.

| Field | Required | Description |
| --- | --- | --- |
| `awarded_badge_id` | ✅ | ID of the awarded badge record (from the admin panel's Award History tab or the badge sensor's `earned` array) |

### `taskmate.rebuild_badges`
Re-evaluate all badges across all children silently. Awards any newly-qualifying badges without notifications or point bonuses. No parameters.

See [Achievement Badges](Achievement-Badges) for full details.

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
- Updates the child's `career_score` (`total_points_earned − total_penalties_received`)

### `allocate_points_to_pool`
- Immediately deducts points from the child's spendable balance
- Creates a negative `PointsTransaction` for audit
- Amount is silently capped at the lowest of: requested points, spendable balance, pool remaining capacity

## Related

- [Sensor Attributes](Sensor-Attributes) — where to find IDs for automations
- [Pool Mode (Savings Jars)](Pool-Mode-(Savings-Jars)) — feature context for the pool service
