Welcome to the TaskMate documentation. TaskMate is a Home Assistant integration that turns household chores into a gamified reward system for children.

![TaskMate cards in all six design styles](images/design-styles.png)

---

## Getting Started

| Topic | Description |
|-------|-------------|
| [Installation](Installation) | How to install via HACS or manually |
| [Getting Started](Getting-Started) | First-time setup walkthrough |
| [Admin Panel](Admin-Panel) | Web-based management dashboard in the HA sidebar |
| [Children](Children) | Managing children, levels, and avatars |
| [Settings](Settings) | All configurable settings in one place |

## Chores

| Topic | Description |
|-------|-------------|
| [Chores](Chores) | Creating and configuring chores |
| [Chore Scheduling](Chore-Scheduling) | Specific days, recurring, one-shot, rotation, and first-come modes |
| [Mandatory Chores](Mandatory-Chores) | Must-do chores with parent-reviewed late penalties |
| [Difficulty Tiers](Difficulty-Tiers) | Easy / medium / hard tiers with a points multiplier |
| [Timed Tasks](Timed-Tasks) | Duration-based chores with start/pause/stop timers |
| [Weekly Targets](Weekly-Targets) | "Three times this week, any day" quotas on a chore |
| [Task Groups](Task-Groups) | Coordinate rotation chores with sticky or spread policies |
| [Bonus Subtasks](Bonus-Subtasks) | Optional extra-credit tasks within a chore |
| [Photo Proof](Photo-Proof) | Require a photo as evidence before approval |
| [Open-Ended Chores](Open-Ended-Chores) | A placeholder the child describes themselves, priced by you at approval |
| [Chore Swaps](Chore-Swaps) | Siblings swap a chore with parent approval |
| [Chore Dependencies](Chore-Dependencies) | Lock a chore until its prerequisite chores are approved that day |
| [To-Do Lists](To-Do-Lists) | Each child's due chores as a native HA To-do list entity |
| [Vacation Mode](Vacation-Mode) | Pause chores and freeze streaks during time off |
| [Calendar](Calendar) | Per-child HA calendar entities, plus an ICS subscription feed |
| [Dynamic Chore Visibility](Dynamic-Chore-Visibility) | Show/hide chores based on HA entity state |
| [Weather-Aware Chores](Weather-Aware-Chores) | Hide outdoor chores when the weather is unsuitable |
| [Reactive Chores](Reactive-Chores) | Automation-raised chores with a deadline and a speed bonus |
| [Scheduled Config Changes](Scheduled-Config-Changes) | Queue an edit to take effect on a future date |
| [Chore Roulette](Chore-Roulette) | Spin for a random outstanding chore with a points multiplier |

## Points, Rewards & Economy

| Topic | Description |
|-------|-------------|
| [Rewards](Rewards) | Fixed costs, jackpots, spending caps, auto-restock, and claim flow |
| [Managing Rewards](Managing-Rewards) | Parent/admin reward workflow |
| [Pool Mode (Savings Jars)](Pool-Mode-(Savings-Jars)) | Dedicated savings pools for long-term reward goals |
| [Bonus Points](Bonus-Points) | Weekend multiplier, streaks, perfect week |
| [Bonuses](Bonuses) | Reusable point awards for positive behaviour |
| [Penalties](Penalties) | Named point deductions for unwanted behaviour |
| [Points Economy](Points-Economy) | Savings interest, points decay, surprise bonus, negative-balance policy, and undo |
| [Gifting Points](Gifting-Points) | Parent-controlled child-to-child point transfers |
| [Allowance](Allowance) | Convert points into a real-money allowance with a payout ledger |
| [Family Goals](Family-Goals) | A shared co-op target the whole family works toward together |
| [Timed Unlock Rewards](Timed-Unlock-Rewards) | Spend points to unlock a device for a while, on a parent allowlist |
| [Time-Locked Rewards](Time-Locked-Rewards) | Limit a reward to certain days or hours, without hiding it the rest of the week |
| [External Lock-Screen Shops](External-Lock-Screen-Shops) | Let a kiosk or parental-control system present the shop, safely |

## Gamification

| Topic | Description |
|-------|-------------|
| [Levels & XP](Levels-and-XP) | Lifetime-earned-points progression and level-ups |
| [Achievement Badges](Achievement-Badges) | Milestone badges with tiers, AND/OR criteria, and point bonuses |
| [Quests](Quests) | Multi-step chore chains with a completion bonus |
| [Challenges](Challenges) | Daily and weekly targets that reset automatically |
| [Avatars](Avatars) | Unlockable avatars gated by level, points, or streak |
| [Celebrations](Celebrations) | Tiered celebration moments for big achievements |
| [Leaderboard Seasons](Leaderboard-Seasons) | Monthly leaderboard reset with a recorded champion |

## Notifications & Admin

| Topic | Description |
|-------|-------------|
| [Notifications](Notifications) | Built-in alerts, scheduled notifications, actionable callbacks, and bus events |
| [Quiet Hours](Quiet-Hours) | Per-child do-not-disturb windows that suppress notifications |
| [Reminder Escalation](Reminder-Escalation) | Nudge → reminder → parent alert for an unfinished mandatory chore |
| [Weekly Digest](Weekly-Digest) | A weekly summary sent to parents, plus a monthly report |
| [Admin Audit Log](Admin-Audit-Log) | Who changed what, and when |
| [Multi-Parent Approval Routing](Multi-Parent-Approval-Routing) | Route approvals to whoever is home, or round-robin |
| [Insights](Insights) | Fairness, friction, week-ahead and health reports |
| [Parent Access](Parent-Access) | Give a second parent day-to-day control without HA admin rights |
| [Backup & Restore](Backup-and-Restore) | Export and import your TaskMate configuration |

## Reference

| Topic | Description |
|-------|-------------|
| [Dashboard Cards](Dashboard-Cards) | All 21 Lovelace cards |
| [Routine Mode](Routine-Mode) | Guided one-task-at-a-time flow for morning and bedtime |
| [Pre-Reader Mode](Pre-Reader-Mode) | Picture-only child card for children who can't read yet |
| [Card Design Styles](Card-Design-Styles) | Per-card visual themes: Classic, Playroom, Console, Clean Pro, Accessible |
| [Read Aloud](Read-Aloud) | Speak a child's outstanding chores to a media player |
| [Template Packs](Template-Packs) | Export and import shareable chore-template packs |
| [Printable Weekly Chart](Printable-Weekly-Chart) | A fridge-ready A4 chore chart |
| [Completion Sounds](Completion-Sounds) | Built-in effects, plus your own uploaded clips picked per chore |
| [Guest Child Profiles](Guest-Child-Profiles) | Temporary profiles for visitors that expire on their own |
| [Configuration Entities](Configuration-Entities) | Key settings exposed as HA number/select entities |
| [Voice Assistants](Voice-Assistants) | Ask Assist about chores and points with conversation intents |
| [Services](Services) | All callable services with examples |
| [Sensor Reference](Sensor-Reference) | All entities and their attributes |
| [Sensor Attributes](Sensor-Attributes) | The overview and per-child sensor attributes in detail |
| [Approvals Card](Approvals-Card) | The parent sign-off card for chores and reward claims |
| [Visibility Configuration Guide](Visibility-Configuration-Guide) | Configuring dynamic chore visibility end to end |
| [Visibility Operators Reference](Visibility-Operators-Reference) | Every visibility operator, with examples |
| [Automations](Automations) | Bus events, blueprint pack, internal tasks, and example automations |
| [Localization](Localization) | Supported languages and translation |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |
| [FAQ](FAQ) | Frequently asked questions |

---

## How TaskMate Works

```
Child completes chore → Parent approves (optional) → Points awarded
                                                           ↓
                                               Child claims reward
                                                           ↓
                                               Parent approves claim
                                                           ↓
                                                   Reward granted
```

All data is stored locally in Home Assistant. Nothing is sent to external services.

---

## Key Concepts

**Points** — The currency children earn by completing chores. You choose the name (Stars, Coins, Bucks) and icon during setup.

**Chores** — Tasks assigned to one or more children. Can require parent approval before points are awarded, and can carry a [difficulty tier](Difficulty-Tiers) that multiplies their value.

**Rewards** — Goals children save up for. You set a fixed point cost — children work toward it at their own pace.

**Streaks** — How many consecutive days a child has completed at least one chore. Bonus points are awarded at configurable milestones.

**Jackpot Rewards** — Special rewards where all assigned children's points pool together toward a shared goal.

**Timed Tasks** — Chores where points are earned based on duration. Children start, pause, and stop a timer; points are calculated from elapsed time.

**Task Groups** — Coordinate related rotation-mode chores so they're assigned to the same child (sticky) or spread across different children (spread).

**Levels & XP** — Every point a child has ever earned counts as XP; XP turns into levels automatically, so progress only ever goes up. See [Levels & XP](Levels-and-XP).

**Achievement Badges** — Milestone-based recognition with four tiers (Bronze, Silver, Gold, Platinum). Built-in badges plus custom badges with multi-criterion AND/OR rules.

**Quests & Challenges** — [Quests](Quests) chain several chores into a single goal with a bonus; [Challenges](Challenges) set recurring daily/weekly targets that reset each period.

**Bonus Subtasks** — Optional extra-credit tasks within a chore that unlock after the parent chore is completed.

**Allowance** — Convert a child's points into a real-money allowance at a fixed rate, recorded in a payout ledger. See [Allowance](Allowance).

**Family Goals** — A single shared target the whole family contributes to; when their combined points reach it, everyone earns the reward. See [Family Goals](Family-Goals).

**Chore Dependencies** — A chore can stay locked until its prerequisite chores are approved that day, letting you build ordered chains. See [Chore Dependencies](Chore-Dependencies).

**Insights** — Four on-demand reports that read your setup back to you: who is actually doing the work, which chores never get done, what's coming next week, and whether anything is misconfigured. See [Insights](Insights).

---

## Version
Current: **5.8.0**  
Requires: Home Assistant 2024.7+  
License: MIT
