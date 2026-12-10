---
name: bearconnect-reply-rules
description: >
    Sets up, tests and tunes a Bearconnect campaign's reply rules, which answer leads' replies by
    themselves or suggest an answer for approval, and works through suggested replies waiting in the
    inbox. Use when the person wants replies handled automatically, wants to change how a campaign
    answers, or asks about suggested replies.
---

# Reply rules

A reply ends the lead's sequence. Reply rules keep the conversation moving: when a lead replies, the
campaign's rules are tried in order and the first that matches answers.

## How a rule works

- **Triggers** (at least one):
    - what the reply means, as Bearconnect reads it: INTERESTED, WANTS_TO_MEET, MEETING_BOOKED,
      MAYBE_LATER, WRONG_PERSON, POLITE_REPLY, WENT_COLD;
    - up to 20 keywords or phrases the reply contains;
    - any reply at all.
- **Message**: written text (up to 2,000 characters), or instructions for AI to write each answer
  (up to 1,000 characters), never both. Files and a voice note can go with it; upload them with
  `upload_file` first.
- **Mode**: "auto" answers by itself a few minutes after the reply; "ask" leaves a suggested reply
  for a person to send, edit or dismiss. A new rule with no mode answers by itself only when
  keywords alone trigger it and its text is written; otherwise it asks. Changing a rule keeps its
  mode, so when you widen an auto rule (to any reply, or to AI instructions), set the mode again on
  purpose.
- A reply that reads as asking to stop or not interested never triggers a rule.
- A campaign holds up to 20 rules. Order matters: the first match wins.

## Setting up rules

1. `list_reply_rules` for the campaign, to see what exists.
2. Agree the plan with the person: which replies to answer, the answer, and auto or ask. Start new
   rules in "ask" mode until the person trusts them.
3. `save_reply_rule` to create each rule. Put specific rules (a keyword, MEETING_BOOKED) before
   broad ones (any reply).
4. `test_reply_rules` with two or three realistic replies, including one that should match nothing.
   Each test counts against the workspace's AI limit, so test what matters.
5. Show the person which rule fired for each test, then switch on what they approve.

To change a rule, send only what changes, but a new `triggers` or `message` replaces the old one, so
include its attachments if they should stay. To stop a rule, set `enabled` to false. Deleting a rule
is done in the Bearconnect dashboard.

## Good rules

- One clear purpose each: book a call, send the deck, redirect the wrong person, park "maybe later".
- Written text for answers that never vary; AI instructions when the answer depends on what the lead
  said, with the facts it may use (calendar link, offer, tone, what never to promise).
- Never answer MAYBE_LATER or WENT_COLD by itself with a pitch; a soft check-in in "ask" mode is
  safer.

## Suggested replies

`read_conversation` lists the replies waiting for approval in that conversation, and the messages a
rule already sent by itself. Read the lead's message first, then `send_suggested_reply` (with new
text if it needs a change) or `dismiss_suggested_reply`. Suggestions expire after seven days.

## Your answer

Report what changed in one line per rule: its trigger, its answer in a few words, and its mode.
