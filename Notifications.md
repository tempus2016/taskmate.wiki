TaskMate has a full notification system with built-in notification types, per-recipient routing, custom scheduled notifications, actionable mobile callbacks, and bus events for power users.

---

## Overview

```
Event occurs (chore completed, streak at risk, bedtime, badge earned)
    │
    ├─ Check notification type is enabled (master toggle)
    ├─ Check recipient routing matrix
    ├─ Check time gate (if applicable)
    │
    ├─ Send persistent HA notification
    ├─ Send push notification (per recipient's notify service)
    ├─ Fire bus event (taskmate_* event)
    │
    └─ Actionable notifications include Approve/Reject buttons (mobile)
```

---

## Built-in Notification Types

TaskMate ships with 6 built-in notification types:

| Type | ID | Audience | Time-Gated | Actionable | Default |
|------|-----|----------|-----------|------------|---------|
| **Bedtime Reminder** | `bedtime_reminder` | Children | Yes (per-recipient time) | No | Off |
| **Streak at Risk** | `streak_at_risk` | Children | Yes (global cutoff) | No | Off |
| **All Chores Done** | `all_chores_done` | Both | No | No | Off |
| **Badge Earned** | `badge_earned` | Both | No | No | On |
| **Pending Chore Approval** | `pending_chore_approval` | Parents | No | Yes | On |
| **Pending Reward Claim** | `pending_reward_claim` | Parents | No | Yes | On |

### Bedtime Reminder

Sends a reminder to children who still have incomplete chores. Each recipient can have their own bedtime — e.g. 19:30 for younger children, 20:30 for older ones.

### Streak at Risk

Alerts children who haven't completed a chore today and are at risk of losing their streak. Uses a global cutoff time (configurable in the recipient matrix).

### All Chores Done

Fires immediately when a child finishes every chore assigned to them for the day.

### Badge Earned

Fires when a child earns a new achievement badge (auto or manual). See [Achievement Badges](Achievement-Badges).

### Pending Chore Approval

Sent to parent recipients when a child completes a chore that requires approval. Includes **Approve** and **Reject** action buttons on mobile.

### Pending Reward Claim

Sent to parent recipients when a child claims a reward. Includes **Approve** and **Reject** action buttons on mobile.

---

## Notification Messages

Each built-in type has a fixed message template:

| Type | Message |
|------|---------|
| Bedtime Reminder | `"{child_name}, you still have chores to do before bedtime."` |
| Streak at Risk | `"{child_name}, complete a chore today to keep your {streak}-day streak!"` |
| All Chores Done | `"{child_name} finished every chore today!"` |
| Badge Earned | `"{child_name} earned the {badge_name} badge!"` |
| Pending Chore Approval | `"{child_name} completed '{chore_name}' (+{points} {points_name}) — awaiting approval."` |
| Pending Reward Claim | `"{child_name} claimed '{reward_name}' ({cost} {points_name}) — awaiting approval."` |

---

## Actionable Notifications (Mobile)

The `pending_chore_approval` and `pending_reward_claim` types send actionable notifications via the HA Companion app. The notification includes two tap actions:

- **Approve** — approve the pending item directly from the notification
- **Reject** — reject the pending item

Action identifiers follow the format `TASKMATE_APPROVE_{entry_id}` and `TASKMATE_REJECT_{entry_id}`.

> **Requirement:** The HA Companion app must be installed on the parent's device and the notify service must be a `mobile_app` service.

---

## Recipients

TaskMate supports two types of notification recipients:

### Child Recipients

Each child in TaskMate is automatically a recipient. Their notify service can be configured in the admin panel's Notifications tab (e.g. `notify.mobile_app_noahs_tablet`). Children only receive notifications from types with audience `child` or `both`.

### Parent Recipients

Parents are added manually in the Notifications tab. Each parent recipient has:

| Field | Description |
|-------|-------------|
| **Name** | Display name (e.g. "Dad") |
| **Notify Service** | HA notify service (e.g. `notify.mobile_app_dads_phone`) |
| **Enabled** | Master on/off toggle |

Parents only receive notifications from types with audience `parent` or `both`.

---

## Recipient Routing Matrix

The routing matrix controls which recipients get which notification types. It is configured in the **Admin Panel → Notifications → Recipient Matrix**.

The matrix is a table with:
- **Rows** = notification types (6 built-in)
- **Columns** = recipients (all children + all parent recipients)
- **Cells** = enable/disable checkbox per type per recipient

Additional per-type settings in the matrix:
- **Bedtime Reminder**: per-recipient time input (each child can have a different bedtime)
- **Streak at Risk**: global cutoff time input (one time for all recipients)

Cells that don't apply (e.g. a child column for a parent-audience type) show a dash and are not interactive.

### Master Toggle

Each notification type has a **master enable/disable** toggle. When disabled, the notification does not fire for any recipient regardless of individual routing.

---

## Custom Notifications

Parents can create their own scheduled notifications for anything not covered by the built-in types.

### Custom Notification Fields

| Field | Description |
|-------|-------------|
| **Name** | Display name (e.g. "Homework Reminder") |
| **Message Template** | Text with `{child_name}` and `{time}` placeholders |
| **Time** | Scheduled dispatch time in `HH:MM` format |
| **Day Mask** | Which days of the week this notification fires (Mon–Sun toggles) |
| **Recipients** | Which children and/or parents receive it |
| **Enabled** | On/off toggle |

### Creating a Custom Notification

1. Open the **Admin Panel → Notifications tab**
2. Scroll to the **Custom Notifications** section
3. Click **Add Custom Notification**
4. Fill in the name, message template, time, days, and recipients
5. Save

### Example Use Cases

- **"Pack your bag!"** — 19:00 on school nights (Mon–Thu) to children
- **"Lunch boxes?"** — 07:00 on weekdays to a parent
- **"Weekend chore time!"** — 10:00 on Sat/Sun to all children

---

## Bus Events

Every notification fires a Home Assistant bus event, even if the master toggle is off (in which case the `recipients` list will be empty). Power users can use these in their own automations.

### Built-in Event Names

| Event | Fired When |
|-------|------------|
| `taskmate_bedtime_reminder` | Bedtime reminder dispatched |
| `taskmate_streak_at_risk` | Streak at risk alert dispatched |
| `taskmate_all_chores_done` | Child finished all chores |
| `taskmate_badge_earned` | Badge awarded to a child |
| `taskmate_pending_chore_approval` | Chore completion awaiting approval |
| `taskmate_pending_reward_claim` | Reward claim awaiting approval |
| `taskmate_custom_notification` | Custom notification dispatched |

### Event Data

Built-in events include all context keys for the notification type (e.g. `child_name`, `chore_name`, `points`) plus `recipients` — a list of recipient IDs that were actually sent to.

Custom notification events include:
- `id` — custom notification ID
- `name` — custom notification name
- `recipients` — list of recipient IDs

### Automation Example

```yaml
alias: Log chore approvals to Discord
triggers:
  - trigger: event
    event_type: taskmate_pending_chore_approval
actions:
  - action: notify.discord_webhook
    data:
      message: >
        {{ trigger.event.data.child_name }} completed
        '{{ trigger.event.data.chore_name }}'
        (+{{ trigger.event.data.points }} {{ trigger.event.data.points_name }})
```

---

## Persistent Notifications

Regardless of routing configuration, TaskMate always creates a **persistent notification** in Home Assistant for pending chore approvals and pending reward claims. These appear in the notification bell in the HA sidebar and are automatically dismissed once you approve or reject the item.

---

## Binary Sensor

`binary_sensor.taskmate_has_pending_approvals` turns `on` when there are unapproved chore completions or reward claims. Use it in your own automations for fully custom notification logic.

**Attributes:**
- `pending_chore_completions` — count of pending chore approvals
- `pending_reward_claims` — count of pending reward claims
- `total_pending` — combined total

---

## Migration from Pre-v3.9.0

If you previously used the single **Notification Service** setting in the config flow, that setting still works but is now supplemented by the full notification system. For the best experience:

1. Open the **Admin Panel → Notifications tab**
2. Add yourself as a Parent Recipient with your notify service
3. Configure the routing matrix to your preferences
4. The old Notification Service setting in the config flow continues to work as a fallback

---

## Multiple Parents / Devices

Unlike the old single-service setting, the v3.9.0 notification system natively supports multiple parents:

1. Add each parent as a **Parent Recipient** in the Notifications tab
2. Set each parent's `notify_service` to their device (e.g. `notify.mobile_app_dads_phone`, `notify.mobile_app_mums_phone`)
3. Enable/disable specific notification types per parent in the routing matrix

---

## Related

- [Admin Panel](Admin-Panel) — where to configure notifications
- [Achievement Badges](Achievement-Badges) — badge_earned notifications
- [Automations](Automations) — more notification automation examples
- [Services](Services) — underlying services
- [Settings](Settings) — legacy notification service setting
