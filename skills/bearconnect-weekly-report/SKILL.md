---
name: bearconnect-weekly-report
description: >
    Writes a short weekly Bearconnect outreach report for the last seven days compared with the
    seven days before. Use when the person asks for a weekly report, a recap of the week, or how
    outreach went this week.
---

# Weekly report

1. Work out the two periods: the last seven full days and the seven before, in the person's time
   zone if known, otherwise UTC. Say which you used.
2. `get_performance` for each period, then `by: "campaigns"` for the last seven days.
3. `list_campaigns` to see which campaigns ran, paused or finished.
4. `list_conversations` with unread only, to count replies waiting for a person.

Write, in this order and nothing more:

- **Headline**: one sentence on the week (invites, acceptance rate, replies) and the change from the
  week before.
- **Campaigns**: a table of the campaigns that ran: invites, acceptance rate, replies, reply rate.
- **Needs attention**: up to three items, for example a paused campaign, an account that
  disconnected, or unread replies.
- **Next step**: one recommendation, with the number behind it.

If a period has no activity, say so in one line instead of a table.
