## Managing Children
 
Access via **Settings → Integrations → TaskMate → Configure → Manage Children**.
 
---
 
## Child Fields
 
| Field | Description |
|-------|-------------|
| **Name** | Display name shown on all cards |
| **Avatar** | MDI icon shown in the card header |
| **Availability Entity** | Optional HA entity (e.g. a `binary_sensor` or `input_boolean`). When the entity's state is not in the recognised "available" set, the child is treated as unavailable — chores with **Require Availability** enabled will skip them in rotation. |
| **Availability Inverted** | Flips the availability logic — when enabled, recognised "available" states (`on`, `home`, `available`, `present`, `true`) mean the child is **unavailable** instead. Useful for entities like `binary_sensor.child_at_school` where `on` means the child is away. |
| **Unavailability Entity** | Optional second HA entity for a busy/away state (e.g. a school calendar sensor). When this entity's state is in the "available" set, the child is treated as **busy**. Combined logic: `final_available = availability_ok AND NOT busy`. |
 
---
 
## Avatar Options
 
TaskMate includes a large selection of avatar icons grouped by theme:
 
| Category | Examples |
|----------|---------|
| Basic faces | `mdi:account-circle`, `mdi:face-man`, `mdi:face-woman` |
| Fun characters | `mdi:robot-happy`, `mdi:ninja`, `mdi:pirate`, `mdi:alien` |
| Animals | `mdi:unicorn`, `mdi:dragon`, `mdi:panda`, `mdi:fox`, `mdi:penguin`, `mdi:koala`, `mdi:dolphin`, `mdi:octopus` |
| Expressive | `mdi:emoticon-cool`, `mdi:emoticon-excited`, `mdi:emoticon-wink`, `mdi:star-face` |
| Gaming | `mdi:crown`, `mdi:trophy`, `mdi:rocket`, `mdi:sword`, `mdi:shield`, `mdi:lightning-bolt` |
| Space/Fantasy | `mdi:ghost`, `mdi:wizard-hat`, `mdi:ufo`, `mdi:dragon` |
| Nature | `mdi:mushroom`, `mdi:butterfly`, `mdi:flower-tulip`, `mdi:star-shooting` |
 
Any valid MDI icon can be entered manually if you want something not in the list.
 
---
 
## Child Data
 
Each child stores the following data internally:
 
| Field | Description |
|-------|-------------|
| `id` | Unique 8-character ID (auto-generated) |
| `name` | Display name |
| `avatar` | MDI icon string |
| `availability_entity` | Optional HA entity ID for availability tracking |
| `availability_inverted` | Whether availability logic is flipped |
| `unavailability_entity` | Optional second HA entity for busy state |
| `points` | Current available points balance |
| `total_points_earned` | All-time points earned (never decreases) |
| `total_chores_completed` | All-time chore completion count |
| `current_streak` | Current consecutive days streak |
| `best_streak` | Best streak ever achieved |
| `last_completion_date` | ISO date of most recent chore completion |
| `streak_paused` | Whether streak is paused (pause mode only) |
| `chore_order` | Custom chore display order for the child |
| `streak_milestones_achieved` | List of milestone day counts already rewarded |
| `awarded_perfect_weeks` | List of Monday dates for awarded perfect weeks |
| `career_score` | Long-term performance metric (`total_points_earned − total_penalties_received`) |
| `total_penalties_received` | Lifetime count of penalties applied |
 
---
 
## Editing a Child
 
1. **Manage Children** — select the child from the list
2. Change the name or avatar
3. Choose action: **Save Changes** or **Delete Child**
 
> **Warning:** Deleting a child is permanent. Their completion history, points, and streaks are removed. The chores they were assigned to are not deleted.
 
---
 
## Chore Order
 
The order chores appear on the Child Card can be customised per child using the **Reorder Card** or the `taskmate.set_chore_order` service. The order is stored on the child record, so each child can have a different chore display order.
 
---
 
## Points Balance
 
A child's `points` balance is their **spendable** balance — it decreases when a reward claim is approved. `total_points_earned` is a running lifetime total that only ever increases, used for leaderboard rankings.
 
Pending reward claims reserve points but do not deduct them until the parent approves.