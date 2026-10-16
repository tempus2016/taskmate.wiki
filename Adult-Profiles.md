> **📖 The TaskMate docs have moved to [tempus2016.github.io/taskmate](https://tempus2016.github.io/taskmate/).** This wiki is no longer updated; [read this page on the new site](https://tempus2016.github.io/taskmate/Adult-Profiles/).

Plenty of parents want to track their own chores too, to set an example or just to keep the house fair. An **adult profile** is a TaskMate profile for a grown-up: their jobs count straight away with no approval, and they stay off the kids' dashboards unless you ask for them.

![An adult profile on the Children page, with the Adult tag](images/adult-profile-card.png)

> **New in v6.4.0**

---

## Making a Profile an Adult

**TaskMate panel → Children → + Add child** (or **Edit** on an existing profile) → switch on **Adult profile**

![The Adult profile switch in the child dialog](images/adult-profile-dialog.png)

The profile card then carries an **Adult** tag. Everything else about the profile works as it does for a child: chores are assigned the same way, points, levels, streaks and badges all build up, and rewards can be claimed.

You can switch a profile between adult and child at any time.

---

## Chores Count Straight Away

When an adult marks one of their own chores done, it is approved at once and the points are paid, even on a chore that needs approval. Nobody has to sign off a grown-up's washing-up.

- **Photos and notes are still asked for.** If a chore needs [photo proof](Photo-Proof), or is [open-ended](Open-Ended-Chores) and needs a description, the adult still provides it. It's then approved straight away rather than waiting for review.
- **Bonus sub-tasks and [timed tasks](Timed-Tasks)** are approved straight away too, including a timer that's closed off overnight.
- **[Teamwork chores](Teamwork-Chores) and [bounties](Bounty-Board) keep their usual rules.** A team still has to fill up, and a finished bounty still goes to the approval queue.
- **Children are unchanged.** Their completions still wait for a parent wherever the chore asks for approval.

---

## Adults on the Cards

Kids' dashboards are about the kids, so cards that show the whole family leave adult profiles out by default. A child doesn't need to see Dad at the top of the [leaderboard](Leaderboard-Seasons), or Mum's balance in the points list.

To include them, turn on **Show adults** in the card editor, or set it in YAML:

```yaml
type: custom:taskmate-leaderboard-card
entity: sensor.taskmate_overview
show_adults: true
```

Adults are then listed after the children. The **Show adults** switch only appears in a card's editor once your family has an adult profile, so nothing changes for families without one. On the Chore Board, set it in YAML.

**A card set to one `child_id` is never filtered.** Give an adult a card of their own by pointing it at their profile, exactly as you would for a child.

### Which cards

| Card | Without `show_adults` |
|------|-----------------------|
| [Leaderboard](Dashboard-Cards#leaderboard-card) | Adults aren't ranked |
| [Overview](Dashboard-Cards#overview-card) | No tile for adults |
| [Points](Dashboard-Cards#points-card) | Adults aren't in the list |
| [Points Display](Dashboard-Cards#points-display-card) | Adults aren't shown |
| [Points Graph](Dashboard-Cards#points-graph-card) | No line for adults |
| [Streak](Dashboard-Cards#streak-card) | Adults aren't shown |
| [Weekly](Dashboard-Cards#weekly-card) | Adults aren't shown |
| [Calendar](Dashboard-Cards#calendar-card) | Adults aren't shown |
| [Sticker Chart](Sticker-Chart-Card) | No chart for adults |
| [Reward Progress](Dashboard-Cards#reward-progress-card) | Adults aren't counted |
| [Parent Dashboard](Dashboard-Cards#parent-dashboard-card) | Adults are left out of the overview and points sections. Approvals and rotation still name everyone |
| [Kiosk](Kiosk-Mode) | Adults aren't on the picker |
| [Chore Board](Dashboard-Cards#chore-board-card) | No column for adults |
| [Rewards](Dashboard-Cards#rewards-card) | No tab for adults, and they're left off a reward's list of children. A [jackpot](Rewards) still shows an adult who has put points into it, so the total adds up |
| [Bonuses](Dashboard-Cards#bonuses-card) / [Penalties](Dashboard-Cards#penalties-card) | Adults aren't offered when applying one |
| [Bounty](Dashboard-Cards#bounty-card) | Adults aren't shown among who can claim an open bounty |

The **Kiosk** and **Chore Board** cards can also be given a list of children. An adult you pick in that list is always shown; the filter only applies when the card shows everyone.

Cards that belong to one child (the child card, routine, badges, wishlist, recap and auction cards) and the [Approvals card](Approvals-Card) aren't affected. The admin panel always shows everyone.

---

## In the Sensors

An adult's entry in `sensor.taskmate_overview`'s `children` list carries `is_adult: true`. The field is left out for children. See [Sensor Attributes](Sensor-Attributes#children-entries).

---

## Related

- [Children](Children) — adding and managing profiles
- [Parent Access](Parent-Access) — letting a second parent approve and manage day to day
- [Guest Child Profiles](Guest-Child-Profiles) — temporary profiles for visiting children
- [Dashboard Cards](Dashboard-Cards) — every card's options
