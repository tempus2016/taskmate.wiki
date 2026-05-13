TaskMate creates the following entities in Home Assistant.

> **Architecture note:** The overview sensor's attributes have been split across companion sensors (`sensor.taskmate_chores`, `sensor.taskmate_rewards`, etc.) to stay under the 16KB recorder limit. Cards use the `__taskmate_attrs` helper to transparently merge data from all sensors.

---

## sensor.taskmate_overview

The main overview sensor. Carries scalar stats and the compact per-child summary.

| Property | Value |
|----------|-------|
| State | Number of children |
| Icon | `mdi:clipboard-check-multiple` |

### Top-Level Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `total_children` | int | Number of children |
| `total_chores` | int | Number of defined chores |
| `total_rewards` | int | Number of defined rewards |
| `total_points_available` | int | Sum of all children's current points |
| `total_chores_completed` | int | Sum of all-time chore completions across all children |
| `total_completions_all_time` | int | Lifetime chore completion records |
| `total_pending_completions` | int | Chore completions awaiting approval |
| `points_name` | string | Currency name (e.g. "Stars") |
| `points_icon` | string | Currency MDI icon (e.g. "mdi:star") |
| `today_day_of_week` | string | Current day in HA timezone (e.g. "monday") |
| `weekend_multiplier` | float | Current weekend multiplier setting |
| `streak_reset_mode` | string | "reset" or "pause" |
| `streak_milestones_enabled` | bool | Whether streak milestone bonuses are on |
| `streak_milestones` | string | Current milestone configuration string |
| `perfect_week_enabled` | bool | Whether perfect week bonus is on |
| `perfect_week_bonus` | int | Perfect week bonus points value |
 
### `children` Array
 
Each entry in the `children` array:
 
| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Child's unique ID |
| `name` | string | Child's display name |
| `avatar` | string | MDI icon |
| `points` | int | Current gross points balance (after pool deposits deducted) |
| `pending_points` | int | Points held by pending chore approvals |
| `committed_points` | int | Points reserved by pending reward claims |
| `spendable_balance` | int | `points − committed_points` — what the child can spend or deposit now |
| `allocated_points` | int | Total points deposited across all reward pools |
| `total_points_earned` | int | All-time points earned |
| `total_chores_completed` | int | All-time completions |
| `current_streak` | int | Current consecutive day streak |
| `best_streak` | int | Best streak ever |
| `pending_points` | int | Points held by pending approvals |
| `committed_points` | int | Points reserved by pending reward claims |
| `chore_order` | list | Custom chore display order |
| `last_completion_date` | string | ISO date of last completion |
| `streak_paused` | bool | Whether streak is paused |
| `streak_milestones_achieved` | list | Milestone day counts already awarded this streak |
| `awarded_perfect_weeks` | list | Monday ISO dates of awarded perfect weeks |
 
> **Note:** The following arrays (`chores`, `rewards`, `todays_completions`, `recent_completions`, `recent_transactions`, `pending_completions`, `pending_reward_claims`) are served by companion sensors (see below). Cards merge them transparently via the `__taskmate_attrs` helper.

### `chores` Array

Each entry in the `chores` array (from `sensor.taskmate_chores`):
 
| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Chore's unique ID |
| `name` | string | Display name |
| `description` | string | Optional description |
| `points` | int | Points awarded on completion |
| `time_category` | string | morning / afternoon / evening / night / anytime |
| `daily_limit` | int | Max completions per day |
| `assigned_to` | list | List of child IDs (empty = all children) |
| `completion_sound` | string | Sound name |
| `due_days` | list | Scheduled days (empty = any day) |
| `requires_approval` | bool | Whether parent approval is needed (omitted when `true` — default) |
| `assignment_mode` | string | `everyone` / `alternating` / `random` / `balanced` |
| `assignment_current_child_id` | string | Child ID assigned today (for alternating/random/balanced modes; omitted when empty) |
| `enabled` | bool | Whether the chore is active (`false` for soft-disabled one-shot chores) |
| `disabled_for` | list | Child IDs for whom this chore is individually disabled |
| `created_date` | string | ISO date for one-shot chore expiry (e.g. `"2026-04-16"`) |
| `task_type` | string | `standard` or `timed` |
| `timed_rate_points` | int | Points per rate window (timed chores only) |
| `timed_rate_minutes` | int | Rate window in minutes (timed chores only) |
| `timed_max_daily_minutes` | int | Daily cap in minutes; 0 = unlimited (timed chores only) |
| `bonus_subtasks` | list | Embedded bonus subtasks — each has `id`, `name`, `points`, `description` |
| `require_availability` | bool | Whether to skip unavailable children in rotation |
| `publish_calendar_entities` | list | HA calendar entity IDs to publish assignments to |

 
### `rewards` Array
 
Each entry in the `rewards` array:
 
| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Reward's unique ID |
| `name` | string | Display name |
| `description` | string | Optional description |
| `cost` | int | Fixed point cost set by the parent |
| `icon` | string | MDI icon |
| `assigned_to` | list | Child IDs (empty = all children) |
| `is_jackpot` | bool | Whether this is a pooled jackpot reward |
| `pool_enabled` | bool | Whether this reward uses savings-jar (pool) semantics |
| `calculated_costs` | dict | Per-child cost `{child_id: cost}` |
| `pool_allocations` | dict | Per-child pool deposits `{child_id: points}` |
| `jackpot_pool_total` | int\|null | Combined pool total for jackpot rewards; `null` otherwise |
| `quantity` | int\|null | Remaining stock (null = unlimited) |
| `expires_at` | string\|null | ISO date expiry deadline (null = never) |
| `is_sold_out` | bool | `true` when quantity has reached 0 |
| `is_expired` | bool | `true` when past the expiry date |
| `is_available` | bool | `true` when not sold out and not expired |
| `days_until_expiry` | int\|null | Days remaining until expiry (null if no expiry set) |
 
### `todays_completions` Array
 
Completions from today (both approved and pending):
 
| Field | Type | Description |
|-------|------|-------------|
| `completion_id` | string | Unique completion ID |
| `chore_id` | string | Chore ID |
| `child_id` | string | Child ID |
| `child_name` | string | Child display name |
| `chore_name` | string | Chore display name |
| `points` | int | Points value |
| `approved` | bool | Whether approved |
| `completed_at` | string | ISO datetime |
 
### `recent_completions` Array

Up to 35 most recent completions across all time (capped to stay under the 16KB recorder limit).
 
Same fields as `todays_completions`.
 
### `pending_completions` Array
 
Unapproved chore completions waiting for parent action:
 
| Field | Type | Description |
|-------|------|-------------|
| `completion_id` | string | Unique completion ID |
| `chore_id` | string | Chore ID |
| `child_id` | string | Child ID |
| `child_name` | string | Child display name |
| `chore_name` | string | Chore display name |
| `points` | int | Points value |
| `time_category` | string | Time of day |
| `completed_at` | string | ISO datetime |
 
### `pending_reward_claims` Array
 
Unapproved reward claims waiting for parent action:
 
| Field | Type | Description |
|-------|------|-------------|
| `claim_id` | string | Unique claim ID |
| `reward_id` | string | Reward ID |
| `child_id` | string | Child ID |
| `child_name` | string | Child display name |
| `reward_name` | string | Reward display name |
| `cost` | int | Points cost at time of claim |
| `claimed_at` | string | ISO datetime |
 
### `recent_transactions` Array

Up to 20 most recent points transactions and reward claim events:
 
| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Transaction ID |
| `child_id` | string | Child ID |
| `points` | int | Points value (positive = add, negative = remove) |
| `reason` | string | Reason description |
| `created_at` | string | ISO datetime |

### `active_timed_sessions` Array

Active or paused timed task sessions:

| Field | Type | Description |
|-------|------|-------------|
| `chore_id` | string | Chore ID |
| `child_id` | string | Child ID |
| `state` | string | `running` or `paused` |
| `total_seconds_today` | int | Cumulative elapsed seconds today |
| `current_segment_start` | string\|null | ISO datetime of current running segment start |
 
---
 
## sensor.pending_approvals
 
Numeric count of total pending items.
 
| Property | Value |
|----------|-------|
| State | Integer — total pending items |
| State class | `measurement` |
| Icon | `mdi:clipboard-clock` |
 
### Attributes
 
| Attribute | Type | Description |
|-----------|------|-------------|
| `pending_chore_completions` | int | Count of chores awaiting approval |
| `pending_reward_claims` | int | Count of reward claims awaiting approval |
| `chore_completions` | list | Full details of pending chore completions |
| `reward_claims` | list | Full details of pending reward claims |
 
**`chore_completions` entries:**
 
| Field | Description |
|-------|-------------|
| `completion_id` | Completion ID (use with `approve_chore` / `reject_chore`) |
| `type` | Always `"chore"` |
| `child_name` | Child display name |
| `child_id` | Child ID |
| `chore_name` | Chore display name |
| `chore_id` | Chore ID |
| `points` | Points value |
| `time_category` | Time of day |
| `completed_at` | ISO datetime |
 
**`reward_claims` entries:**
 
| Field | Description |
|-------|-------------|
| `claim_id` | Claim ID (use with `approve_reward` / `reject_reward`) |
| `type` | Always `"reward"` |
| `child_name` | Child display name |
| `child_id` | Child ID |
| `reward_name` | Reward display name |
| `reward_id` | Reward ID |
| `cost` | Points cost |
| `claimed_at` | ISO datetime |
 
---

## sensor.taskmate_chores

Chore definitions and today's completions.

| Property | Value |
|----------|-------|
| State | Number of defined chores |
| Icon | `mdi:format-list-checks` |

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `chores` | list | Full chore definitions (see `chores` array above) |
| `todays_completions` | list | Completions logged today (see `todays_completions` array above) |

---

## sensor.taskmate_chore_availability

Per-chore per-child availability matrix. Split from the chores sensor to keep payloads compact.

| Property | Value |
|----------|-------|
| State | Count of available chore/child combinations |
| Icon | `mdi:calendar-check` |

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `chore_availability` | dict | `{chore_id: {child_id: bool}}` — whether each chore is available for each child today |

---

## sensor.taskmate_rewards

Rewards catalogue, pending claims, and pool allocations.

| Property | Value |
|----------|-------|
| State | Number of defined rewards |
| Icon | `mdi:gift-outline` |

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `rewards` | list | Full reward definitions (see `rewards` array above) |
| `pending_reward_claims` | list | Pending reward claims (see `pending_reward_claims` array above) |
| `pool_allocations` | list | Raw pool allocation records |

---

## sensor.taskmate_activity

Recent completion and transaction history.

| Property | Value |
|----------|-------|
| State | Total number of all-time completions |
| Icon | `mdi:history` |

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `recent_completions` | list | Up to 35 most recent completions (see `recent_completions` array above) |
| `recent_transactions` | list | Up to 20 most recent point adjustments and reward events (see `recent_transactions` array above) |

---

## sensor.taskmate_incentives

Penalties and bonuses catalogue.

| Property | Value |
|----------|-------|
| State | Total number of penalties + bonuses |
| Icon | `mdi:scale-balance` |

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `penalties` | list | Penalty definitions — each has `id`, `name`, `points`, `description`, `icon`, `assigned_to` |
| `bonuses` | list | Bonus definitions — each has `id`, `name`, `points`, `description`, `icon`, `assigned_to` |
| `task_groups` | list | Task group definitions — each has `id`, `name`, `policy`, `chore_ids` |

---

## Per-Child Sensors

Each child gets two sensors:

**`sensor.{child_name}_points`** — State: current gross points balance. State class: `total`.

| Attribute | Type | Description |
|-----------|------|-------------|
| `child_id` | string | Child ID |
| `child_name` | string | Display name |
| `avatar` | string | MDI icon |
| `total_points_earned` | int | Lifetime points earned |
| `total_chores_completed` | int | Lifetime completions |
| `current_streak` | int | Current consecutive day streak |
| `best_streak` | int | Best streak ever |
| `career_score` | int | Long-term score (`total_points_earned − total_penalties_received`) |

**`sensor.{child_name}_stats`** — State: total chores completed. State class: `total`.

| Attribute | Type | Description |
|-----------|------|-------------|
| `child_id` | string | Child ID |
| `child_name` | string | Display name |
| `avatar` | string | MDI icon |
| `points` | int | Current points balance |
| `total_points_earned` | int | Lifetime points earned |
| `total_chores_completed` | int | Lifetime completions |
| `current_streak` | int | Current streak |
| `best_streak` | int | Best streak |
| `career_score` | int | Long-term score |
| `total_penalties_received` | int | Lifetime penalties applied |
| `assigned_chores` | list | Chores assigned to this child today (each has `id`, `name`, `points`, `time_category`) |
| `chore_order` | list | Custom chore display order |

---

## Per-Child Badge Sensors

**`sensor.taskmate_badges_{child_slug}`** — State: count of earned badges.

| Attribute | Type | Description |
|-----------|------|-------------|
| `earned` | list | Array of earned badge objects, each with `badge_id`, `name`, `tier`, `icon`, `earned_at`, `source` (`auto`/`manual`/`silent`), `point_bonus` |
| `available` | list | Array of all available badges with `badge_id`, `name`, `tier`, `progress_pct`, `criteria` |
| `total_badges` | int | Total number of badges in the system (earned + locked) |

See [Achievement Badges](Achievement-Badges) for full details.

---

## binary_sensor.taskmate_has_pending_approvals
 
Simple on/off sensor for use in automations and notifications.
 
| Property | Value |
|----------|-------|
| `on` | There are pending chore completions **or** reward claims |
| `off` | Nothing pending |
| Icon (on) | `mdi:bell-alert` |
| Icon (off) | `mdi:bell-check` |
| Device class | None |
 
### Attributes
 
| Attribute | Type | Description |
|-----------|------|-------------|
| `pending_chore_completions` | int | Count of chores pending |
| `pending_reward_claims` | int | Count of reward claims pending |
| `total_pending` | int | Combined total |
 
---
 
## Button Entities
 
One button entity per child/chore combination and per child/reward combination:
 
| Entity | Action |
|--------|--------|
| `button.{child}_complete_{chore}` | Complete the chore for the child |
| `button.{child}_claim_{reward}` | Claim the reward for the child |
 
The reward claim button is only `available` (not greyed out) when the child has enough points.
 
---
 
## Sensor Update Frequency
 
The coordinator polls every **30 seconds**. All entities update together. Completions, approvals, and point changes trigger an immediate refresh.