The penalty system is the flip side of rewards — deduct points from a child for unwanted behaviour without guessing an amount each time.

Penalties are named, reusable definitions (e.g. "Not going to bed — 10 points") that a parent can apply to any child in one tap.

---

## How It Works

1. **Create penalties** — give each one a name, a point value, and optionally an icon and description
2. **Apply a penalty** — open the Penalties Card, select the child, tap **Apply** next to the penalty
3. **Points are deducted immediately** and logged in the activity feed as `Penalty: <name>`

---

## Penalties Card

Add the card to your parent dashboard:

```yaml
type: custom:taskmate-penalties-card
entity: sensor.taskmate_overview
title: Penalties
header_color: "#e74c3c"
```

### Using the Card

- **Child selector tabs** appear at the top when there are multiple children — tap to switch
- Each penalty row shows its icon, name, and point cost in a red badge
- Tap **Apply** → points are deducted instantly, the tile briefly flashes red, and a toast confirms the action
- Tap the **pencil icon** (top-right) to enter **edit mode**:
  - **Add** a new penalty with the `+` button
  - **Edit** a penalty's name, points, icon, or description inline
  - **Delete** a penalty with the trash icon

---

## Managing Penalties via Services

Penalties can also be created and applied from automations, scripts, or Developer Tools.

### `taskmate.add_penalty`

Create a new penalty definition.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `name` | Yes | Display name shown on the card |
| `points` | Yes | Points to deduct when applied |
| `description` | No | Optional explanation shown in edit mode |
| `icon` | No | Any MDI icon slug (e.g. `mdi:bed-clock`) |

```yaml
service: taskmate.add_penalty
data:
  name: "Not going to bed"
  points: 10
  description: "Refused bedtime after two warnings"
  icon: mdi:bed-clock
```

---

### `taskmate.update_penalty`

Update an existing penalty. Only the fields you provide are changed.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `penalty_id` | Yes | ID of the penalty to update |
| `name` | No | New name |
| `points` | No | New point value |
| `description` | No | New description |
| `icon` | No | New MDI icon |

```yaml
service: taskmate.update_penalty
data:
  penalty_id: abc12345
  points: 15
```

---

### `taskmate.remove_penalty`

Delete a penalty definition.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `penalty_id` | Yes | ID of the penalty to delete |

```yaml
service: taskmate.remove_penalty
data:
  penalty_id: abc12345
```

---

### `taskmate.apply_penalty`

Apply a penalty to a child. Points are deducted immediately and logged.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `penalty_id` | Yes | ID of the penalty to apply |
| `child_id` | Yes | ID of the child to deduct from |

```yaml
service: taskmate.apply_penalty
data:
  penalty_id: abc12345
  child_id: a8c8376a
```

---

## Finding Penalty IDs

Penalty IDs are visible in `sensor.taskmate_overview` attributes under the `penalties` array:

1. Go to **Developer Tools → States**
2. Find `sensor.taskmate_overview`
3. Expand the attributes and look for `penalties`

---

## Activity Log

Every penalty application is logged in the activity feed with the entry type `penalty`:

- **Icon:** red shield
- **Label:** `Penalty: <name>`
- **Points:** shown as a negative value (e.g. `−10`)
- Visible in the **Activity Card** and the **Parent Dashboard → Overview** tab

---

## Tips

- **Keep penalties consistent** — having named penalties means the same misbehaviour always costs the same, which feels fairer to kids
- **Use descriptions** — add context like "After three warnings" so there's no ambiguity about when the penalty applies
- **Pair with the Parent Dashboard** — add the Penalties Card as a tab in your parent dashboard so it's always one tap away
- **Automation example** — apply a penalty automatically when a binary sensor triggers (e.g. a door sensor for a room that's off-limits):

```yaml
automation:
  trigger:
    platform: state
    entity_id: binary_sensor.bedroom_door
    to: "on"
  condition:
    condition: time
    after: "21:00:00"
  action:
    service: taskmate.apply_penalty
    data:
      penalty_id: abc12345
      child_id: a8c8376a
```