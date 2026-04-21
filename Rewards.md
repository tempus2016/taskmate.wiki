# Rewards Card

The TaskMate Rewards Card displays available rewards as a vertical list with cost badges, progress bars, and claim/redeem buttons. Children use it to claim regular rewards or (from v3.0) deposit points into savings-jar rewards.

## Adding the card

In any Lovelace dashboard: **Edit → + Add Card → Custom: TaskMate Rewards Card**. The card editor uses native Home Assistant form components.

Or via YAML:

```yaml
type: custom:taskmate-rewards-card
entity: sensor.taskmate_overview
```

## Configuration

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `entity` | string | **required** | The TaskMate overview sensor, usually `sensor.taskmate_overview` |
| `title` | string | `"Rewards"` | Card title displayed in the header |
| `child_id` | string | _none_ | If set, only show rewards available to this child and enable per-child interactions (required for Pool Mode deposits) |
| `show_child_badges` | boolean | `true` | Show which children can claim each reward as small badges |
| `enable_pool_mode` | boolean | `false` | (v3.0+) Force all rewards on this card into Pool Mode, overriding per-reward flags |
| `header_color` | string | `#e67e22` | Card header background colour |

## Display

Each reward row shows:

- **Cost badge** (left): points icon + cost number
- **Reward name and optional description**
- **Progress bar** — for wallet rewards: child's points / cost. For pool rewards: allocated / cost.
- **Child badges** (if `show_child_badges: true` and not a jackpot): small chips showing which children this reward is assigned to
- **Quantity badge** (if limited stock): shows remaining count. Displays **Sold Out** when 0.
- **Expiry indicator** (if expiration date set): shows days remaining or **Expired**.
- **Action area** (right): Claim button (wallet) or deposit buttons `[+1] [+5] [+10]` (pool). When a pool fills, an animated green **Redeem** button replaces the deposits.

### Spendable balance banner (Pool Mode)

When any reward on the card is in pool mode and the card has a `child_id`, a banner above the rewards list shows the selected child's **Spendable** (what they can deposit right now) alongside their **gross balance**:

```
⭐ SPENDABLE              42 / 60 Points
```

## Examples

### Basic single-child card

```yaml
type: custom:taskmate-rewards-card
entity: sensor.taskmate_overview
child_id: 8a3b2c1d4e5f6789
```

### Force everything on this card into Pool Mode

```yaml
type: custom:taskmate-rewards-card
entity: sensor.taskmate_overview
child_id: 8a3b2c1d4e5f6789
enable_pool_mode: true
title: "Alice's Savings Goals"
```

### Shared card showing rewards for all children (view-only)

```yaml
type: custom:taskmate-rewards-card
entity: sensor.taskmate_overview
title: "Family Rewards"
```

Without a `child_id`, deposit buttons are disabled (children can't be attributed). Use a per-child setup for interactions.

## Pool Mode details

Pool Mode is controlled at two levels:

- **Per reward** (Settings → Manage Rewards → toggle "Pool Reward"). Rewards with the flag show deposit buttons; rewards without continue to show Claim.
- **Per card** (`enable_pool_mode: true`). Forces every reward on this specific card into Pool Mode regardless of the per-reward flag.

See [Pool Mode (Savings Jars)](Pool-Mode-(Savings-Jars)) for the full guide.

## Jackpot rewards

Rewards with **Is Jackpot** enabled pool points across all assigned children. In wallet mode the card shows a segmented bar with per-child colours. In pool mode the bar still segments by child but draws from each child's allocation; each assigned child's card shows their own deposit buttons.

## Related

- [Managing Rewards](Managing-Rewards) — create and edit rewards
- [Pool Mode (Savings Jars)](Pool-Mode-(Savings-Jars)) — the savings-jar feature
- [Services](Services) — underlying services the card calls
