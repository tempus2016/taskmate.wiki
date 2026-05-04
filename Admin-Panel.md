The Admin Panel is a web-based management dashboard accessible from the Home Assistant sidebar. It provides a single interface for managing all TaskMate configuration without navigating through the standard HA integration settings.

---

## Accessing the Panel

After installing TaskMate, a **TaskMate** entry appears in the HA sidebar with the icon `mdi:checkbox-marked-circle-plus-outline`.

Click it to open the panel at `/taskmate-admin`.

> **Note:** The panel requires an **admin** HA user. Non-admin users will not see the sidebar entry.

---

## What You Can Do

The admin panel provides full management for every aspect of TaskMate:

### Child Management
- Add new children with name and avatar
- Edit existing children (name, avatar, availability entities)
- Remove children
- View child stats (points, streaks, completions)

### Chore Management
- Create chores with all configuration options
- Edit any chore field including assignment mode, scheduling, visibility, and bonus subtasks
- Configure timed task settings (rate, cap)
- Delete chores
- Reorder chores per child

### Reward Management
- Create rewards with cost, icon, and assignment
- Toggle pool mode (savings jar) per reward
- Configure jackpot rewards
- Set quantity limits and expiration dates
- Delete rewards

### Penalty & Bonus Management
- Create, edit, and delete penalty/bonus definitions
- Apply penalties and bonuses to children directly

### Task Group Management
- Create task groups with sticky or spread policy
- Select which chores belong to each group
- Edit and delete groups

### Settings
- Configure all global settings:
  - Points currency name and icon
  - Weekend multiplier
  - Streak reset mode and milestones
  - Perfect week bonus
  - Notification service
  - Calendar projection days
  - History retention
  - Time-of-day boundaries (morning/afternoon/evening/night windows)

### Approval Workflows
- Approve or reject pending chore completions
- Approve or reject pending reward claims

---

## Real-Time Updates

The admin panel communicates via WebSocket, so changes are reflected immediately without page refreshes. Any changes made in the panel are instantly visible on dashboard cards.

---

## Internationalisation

The admin panel is fully translated in all supported languages:

| Language | Code |
|----------|------|
| English | `en` |
| English (GB) | `en-GB` |
| French | `fr` |
| German | `de` |
| Norwegian Bokmål | `nb` |
| Norwegian Nynorsk | `nn` |
| Portuguese | `pt` |
| Portuguese (Brazil) | `pt-BR` |

The panel follows your Home Assistant language setting automatically.

---

## Panel vs Config Flow

You can manage TaskMate through either the admin panel or the standard config flow (Settings → Integrations → TaskMate → Configure). Both interfaces modify the same data.

| Feature | Admin Panel | Config Flow |
|---------|-------------|-------------|
| Child CRUD | Yes | Yes |
| Chore CRUD | Yes | Yes |
| Reward CRUD | Yes | Yes |
| Penalty/Bonus CRUD | Yes | Yes |
| Task Groups | Yes | No |
| Settings | Yes | Yes |
| Approvals | Yes | No |
| Timed task config | Yes | Yes |
| Time-of-day boundaries | Yes | No |

The admin panel is generally more convenient for day-to-day management, while the config flow is useful for initial setup.

---

## Related

- [Getting Started](Getting-Started) — initial setup
- [Settings](Settings) — all configurable settings
- [Services](Services) — the WebSocket API the panel uses internally
