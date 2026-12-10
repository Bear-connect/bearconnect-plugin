---
name: bearconnect-campaign-checkup
description: >
    Checks one Bearconnect campaign end to end, including its sequence, messages, limits, working
    hours, reply rules, account and results, and lists what to fix. Use when the person asks to
    review, audit or check a campaign, or asks why a campaign is not performing.
---

# Campaign check-up

1. `get_campaign` for the sequence, messages, limits, working hours and status.
2. `get_workspace` with the campaign's LinkedIn account, for its status, Premium, InMail and limits.
3. `get_performance` with `by: "steps"` for the campaign.
4. `list_reply_rules` for the campaign.

Check, and report only what fails or could be better:

- **Can it run?** Status, account connected, limits above zero for what the sequence sends, working
  days set, every branch ending.
- **Sequence**: right pattern for the audience (bearconnect-sequence-builder skill), sensible waits,
  invite notes only on Premium accounts, InMail steps only with InMail.
- **Messages**: every variable has a fallback, short, one ask, follow-ups add something new.
- **Results**: where leads stop, by step.
- **Replies**: replies with no rule and no person answering them.

Write a short list: each finding in one line, its impact, and the fix. Offer to apply fixes one at a
time; never edit, pause or launch without the person asking.
