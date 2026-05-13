## Managing Chores
 
Access via **Settings → Integrations → TaskMate → Configure → Manage Chores**.
 
You can add chores one at a time or in bulk (multiple chores with the same settings in one step).
 
---
 
## Chore Fields
 
| Field | Default | Description |
|-------|---------|-------------|
| **Name** | — | Display name shown on the child card |
| **Description** | `""` | Optional subtitle shown below the name when enabled on the card |
| **Points** | `10` | Stars earned when the chore is completed and approved |
| **Time of Day** | `anytime` | Groups the chore into a time slot — controls which child card instance shows it |
| **Scheduling Mode** | `specific_days` | `specific_days` — appear on selected days. `recurring` — rolling recurrence window. `one_shot` — single-use task, valid for one day only. See [Chore Scheduling](Chore-Scheduling). |
| **Due Days** | none | Days of the week this chore is scheduled — see below |
| **Assigned To** | all children | Which children this chore belongs to — leave empty for all |
| **Requires Approval** | `true` | If on, completion is pending until a parent approves it |
| **Daily Limit** | `1` | How many times per day this chore can be completed |
| **Completion Sound** | `coin` | Sound played when ticked off on the child card |
| **Claim Allowance** | `0` min | Grace period (in minutes) after the time window ends during which the chore can still be completed |
| **Assignment Mode** | `everyone` | How the chore is distributed among assigned children — see [Assignment Modes](#assignment-modes) below |
| **Require Availability** | `false` | Skip children whose availability entity indicates they are unavailable |
| **Calendar Entities** | none | HA calendar entities to publish this chore's assignments to — see [Calendar Integration](#calendar-integration) below |
| **Task Type** | `standard` | `standard` (tick-off) or `timed` (duration-based with start/pause/stop) — see [Timed Tasks](Timed-Tasks) |
| **Timed Rate Points** | `10` | Points per rate window (timed chores only) |
| **Timed Rate Minutes** | `5` | Rate window size in minutes (timed chores only) |
| **Daily Cap (minutes)** | `0` | Max daily duration for timed chores. `0` = unlimited |
| **Bonus Subtasks** | none | Optional extra-credit tasks within this chore — see [Bonus Subtasks](Bonus-Subtasks) |
 
---
 
## Time of Day
 
| Value | When to use |
|-------|------------|
| `morning` | Chores done before school / after waking |
| `afternoon` | After school chores |
| `evening` | Before dinner / homework |
| `night` | Bedtime routine |
| `anytime` | No time restriction — always shown |
 
The child card can be configured to show only chores matching a specific time category. You can have multiple child cards on the same dashboard for different times of day.
 
---
 
## Due Days
 
Optionally restrict a chore to specific days of the week. Valid values:
 
`monday` `tuesday` `wednesday` `thursday` `friday` `saturday` `sunday`
 
**Example:** A homework chore that only applies Monday–Friday.
 
How the child card handles chores not due today is controlled by the `due_days_mode` card config:
 
| Mode | Behaviour |
|------|-----------|
| `hide` | Chores not due today are hidden entirely (default) |
| `dim` | Chores not due today are shown greyed out and non-interactive |
| `show` | All chores shown regardless of schedule |
 
> **Note:** Due days are currently set via the config flow. A dedicated UI for due day selection is planned.
 
---
 
## Assigned To

By default, chores are assigned to **all children** — including any children you add later. To assign a chore to specific children only, select the child names during chore creation/editing.

When assigned to specific children, only those children will see the chore on their child card. New children added after the chore was created will **not** automatically see it unless you edit the chore to include them.
 
---
 
## Requires Approval
 
When `requires_approval` is on:
 
1. Child taps the chore on the child card
2. The chore shows as completed (ticked) but grayed out
3. The child's `pending_points` balance increases
4. The parent sees the completion in the Approvals card / Parent Dashboard
5. **Approve** → points move from pending to the child's balance
6. **Reject** → completion removed, no points awarded
 
When `requires_approval` is off:
- Points are awarded immediately on completion
 
---
 
## Daily Limit
 
Controls how many times a chore can be completed in a single day. Useful for:
- Chores that can be done multiple times (e.g. "Drink a glass of water" × 5)
- Preventing accidental double-completions
 
The child card shows `(0/5)` style progress when `daily_limit > 1`.

---

## Assignment Modes

Controls how a chore is distributed when assigned to multiple children.

| Mode | Behaviour |
|------|-----------|
| `everyone` | All assigned children see the chore every day (default) |
| `alternating` | Round-robin through assigned children, one child per day. Uses the rotation anchor date to determine whose turn it is. |
| `random` | Deterministic per-day random pick from the assigned pool. Stable within a day — refreshing won't change the pick. Each chore rolls independently. |
| `balanced` | Splits today's balanced-mode chores evenly across the pool so no single child gets swamped. |
| `unassigned` | Not auto-assigned to any child. The chore is hidden from child cards — a parent must complete it on behalf of a child via a service call or the admin panel. Use for parent-only or optional tasks. |

For `alternating` and `random` modes, an **Assignment Rotation Anchor** date is used as the starting reference point for the rotation/randomisation algorithm.

> **Note:** When a child's availability entity is unavailable and **Require Availability** is on, they are skipped in the rotation.

### Manual Start Override

Use `taskmate.set_chore_manual_start` to force the rotation to start with a specific child:

- **Alternating mode:** Reorders the rotation so the chosen child is first and resets the anchor to today
- **Random/Balanced modes:** Overrides today's assignment only — the deterministic algorithm takes over tomorrow

### Skip Today's Child

Use `taskmate.skip_chore` to skip today's assigned child and move to the next in the rotation:

- Only works for non-`everyone` modes with a pool of 2+ children
- The skip is ephemeral — it applies only today and resets at midnight
- Maximum skips per day = pool size − 1

### Task Groups

Related rotation chores can be coordinated using [Task Groups](Task-Groups) with sticky (same child) or spread (different children) policies.

### Real-time reassignment

For chores using `alternating`, `random`, or `balanced` modes with **Require Availability** enabled, TaskMate monitors the availability entity in real time. When a child's availability state changes (e.g. they leave the house and a presence sensor flips to `off`), TaskMate automatically reassigns the chore to the next available child in the pool.

- Reassignment only applies to chores that have **not** already been completed today — a chore a child has already ticked off will not move
- In `everyone` mode, availability is resolved at display time instead — unavailable children simply don't see the chore on their card
- Reassignment happens silently with no notification. The chore will appear on the newly assigned child's dashboard on next refresh (within 30 seconds)

**Recognised "available" states:** `on`, `home`, `available`, `present`, `true`. Any other state is treated as unavailable.

---

## Claim Allowance

The claim allowance is a grace period (in minutes) after the chore's time window ends. For example, if a chore is set to `morning` and the claim allowance is `15`, the child has 15 extra minutes past the morning window to complete it.

Default: `0` (no grace period).

> **Note:** This field is stored in the chore configuration but is not yet enforced by the backend. It is reserved for a future update.

---

## Calendar Integration

Chores can be published to one or more Home Assistant calendar entities. When configured:

- All-day events are created for each assigned child on their scheduled days
- Events are projected ahead by the configured number of days (default: **14 days**, configurable 1–90 in Settings)
- Calendar entries are idempotent — duplicates are prevented automatically
- Old entries are cleaned up before each projection

To configure: select one or more calendar entities in the chore's **Calendar Entities** field. Set the projection horizon in **Settings → Calendar Projection Days**.

---

## Completion Sound
 
Each chore can have its own sound that plays when it's ticked off on the child card. This overrides the card's `default_sound` setting.
 
Available sounds: `none`, `coin`, `levelup`, `fanfare`, `chime`, `powerup`, `undo`, `fart1`–`fart10`, `fart_random`
 
See [Completion Sounds](Dashboard-Cards#completion-sounds) for descriptions of each sound.
 
---
 
## Bulk Adding Chores
 
Use **Add Multiple Chores** to create several chores at once with the same settings. Enter chore names one per line or comma-separated:
 
```
Make Bed
Brush Teeth
Tidy Bedroom
Put Shoes Away
```
 
All created chores will share the same points, time of day, assignment, and other settings. You can edit them individually afterwards.

> **Note:** Bulk add does not support **Assignment Mode**, **Rotation Anchor**, **Require Availability**, or **Calendar Entities**. These must be configured individually after creation by editing each chore.
 
---
 
## Chore IDs
 
Each chore has an auto-generated 8-character ID (e.g. `b3f9a12c`). This ID is used in:
- Service calls (`taskmate.complete_chore`)
- The `assigned_to` field in child records
- Chore order lists
 
To find a chore's ID: Developer Tools → States → `sensor.taskmate_overview` → expand attributes → look in the `chores` array.