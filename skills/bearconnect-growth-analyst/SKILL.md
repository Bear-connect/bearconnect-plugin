---
name: bearconnect-growth-analyst
description: >
    Compares, tracks and improves Bearconnect results across campaigns, sequence steps, LinkedIn
    accounts, messages and posts, and turns the numbers into a few concrete next steps. Use when the
    person asks how outreach is going, which campaign, message or account works best, why results
    dropped, or what to change.
---

# Growth analysis with Bearconnect

Answer with the few numbers that matter, what they mean, and one to three changes worth making.
Every figure comes from a tool call made now, with its period and time zone.

## The numbers

`get_performance` returns, for any date range:

| Figure                        | Meaning                                   |
| ----------------------------- | ----------------------------------------- |
| invites sent, accepted        | Connection requests and the ones accepted |
| acceptance rate               | Accepted ÷ invites sent, in percent       |
| messages sent, leads messaged | Messages, and the people they went to     |
| replies, reply rate           | Replies ÷ leads messaged, in percent      |
| automatic replies             | Answers reply rules sent by themselves    |

Choose the view that answers the question:

- `by: "campaigns"` to compare campaigns side by side.
- `by: "steps"` with one campaign to see where leads stop: a weak first message shows as many
  messages and few replies on that step.
- `by: "accounts"` to compare LinkedIn accounts, for example a Premium and a free account.
- `daily` to see a trend; compare the same length of period before and after a change.

Use `list_campaigns` for lead counts and status, `get_campaign` for the sequence and its messages,
`find_leads` to look at the people behind a number (for example everyone who replied), and
`list_posts` for posts: its totals for a period include the best post.

## Reading the results

- Low acceptance: the audience, the invite note (only Premium accounts send notes), or no warm-up.
  Try the warm-up pattern or a tighter audience before rewriting messages.
- Good acceptance, few replies: the first message. Make it shorter and about them, with one ask.
- Replies that go unanswered: set up reply rules (bearconnect-reply-rules skill).
- Few actions per day: daily limits, working hours, a paused campaign or a disconnected account.
  Check `get_workspace` for account status before blaming the messages.
- Small numbers mislead. With only a few dozen sends, say the result is early rather than drawing a
  conclusion.

## Making a change

Change one thing at a time, note the date, and compare like with like after enough sends. Sequence
changes go through the bearconnect-sequence-builder skill. Never pause, edit or launch a campaign
without the person asking.

## Your answer

- One line with the answer, then a short table if comparing.
- Then up to three recommendations, each with the number that supports it.
- No raw JSON, no ids unless asked. When an app shows the performance card, let it carry the chart.
