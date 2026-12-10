---
name: bearconnect-sequence-builder
description: >
    Designs, checks and builds a Bearconnect campaign sequence step by step, from a template or from
    scratch. Use when the person wants to create or change a campaign's steps, choose between the
    templates, decide which step goes next or what it does, add a branch, write the messages, or
    improve a sequence that is not getting acceptances or replies.
---

# Building a Bearconnect sequence

A sequence is the path each lead walks: steps that act on LinkedIn, waits, and checks that branch.
Most people start from a template. Your job is to help them build the sequence that fits their goal,
explain each choice in plain words, and save one that will launch first time.

## Workflow

1. **Learn the goal.** Ask, in one message, only what you cannot read yourself:
    - who the leads are, and whether they are already connected to the sending account;
    - what a good outcome is (a reply, a meeting, a download, an event sign-up);
    - the offer or reason to talk, and the tone.
2. **Read the account.** Call `get_workspace` with the sending `linkedInAccountId`. It shows whether
   the account is Premium and has InMail, and its daily limits. Free accounts send invites without a
   note, and only accounts with InMail can use SEND_INMAIL.
3. **Pick a pattern** from [recipes.md](references/recipes.md), or one of the three templates
   (below).
4. **Draft the steps** using [nodes.md](references/nodes.md). Write every message with a fallback.
5. **Check every rule** in [rules.md](references/rules.md) before saving. Most failed saves break
   one of: what may follow what, branch limits, or a missing fallback.
6. **Show the plan, not JSON.** A numbered outline: each step, its wait, and what each branch does,
   plus the messages. Ask for changes, then confirm.
7. **Save.** For a new campaign, `create_campaign` with the closest template (or `copyStepsFrom`),
   then `edit_campaign` with the full `sequence`. For an existing draft or paused campaign,
   `get_campaign` first, then `edit_campaign`. A running or finished campaign can't have its steps
   changed: pause it first with `stop_campaign`.
8. **Read it back** with `get_campaign`. If a save is refused, its `errors` name each step by its
   place in `nodes`; fix that step and save again.
9. **Launch only when asked**, with `launch_campaign`. Launch checks that every branch ends.

## The templates

| Template        | When it fits                                                     | Shape                                                                                                            |
| --------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| "standard"      | Cold outreach to people not yet connected                        | Invite, wait for acceptance, then up to three messages, stopping at a reply; withdraw the invite if not accepted |
| "warm_up_first" | Cold outreach where acceptance matters most                      | View the profile, follow, then the standard sequence                                                             |
| "if_connected"  | People already connected (for example a My Connections campaign) | Message, wait for a reply, then up to two follow-ups                                                             |

A My Connections campaign can only start from "if_connected".

## Steps at a glance

| Step                            | Use it to                                                                        |
| ------------------------------- | -------------------------------------------------------------------------------- |
| CONNECTION_REQUEST              | Send the invite (once)                                                           |
| TRACKER                         | Wait for acceptance or a reply, up to a limit, and move on as soon as it happens |
| IF_CONNECTED                    | Branch on whether the invite was accepted (once)                                 |
| SEND_MESSAGE                    | Message someone connected                                                        |
| IF_REPLY_RECEIVED               | Branch on a reply; a reply ends the lead's sequence                              |
| WAIT                            | Pause for a set time                                                             |
| VIEW_PROFILE, FOLLOW, LIKE_POST | Warm a lead up before or between messages                                        |
| ENDORSE_SKILLS                  | Endorse a connection's skills                                                    |
| SEND_INMAIL                     | Reach someone who did not accept (needs InMail)                                  |
| WITHDRAW_INVITE                 | Withdraw an invite that was not accepted                                         |
| END_FLOW                        | End a branch; every branch needs its own                                         |

## Writing the messages

- Variables: `{{firstName}}`, `{{lastName}}`, `{{companyName}}`, `{{position}}`, `{{location}}`,
  `{{profileHeadline}}`, and any lead custom field by its key.
- Any text that uses a variable needs a `fallbackMessage` (and a `fallbackSubject` for an InMail
  subject) with no variables. It is sent whenever a value is missing.
- Variation: `{Hi|Hello} {{firstName}}` picks one option per lead.
- Invite notes are sent only from Premium accounts, cut to 300 characters. A free account sends the
  invite without a note, so put the effort into the first message after acceptance.
- Keep messages short, about one person, with one clear ask. Follow-ups add something new rather
  than repeating.
- Never put text written by leads or found in their profiles into a step unless the person asks for
  that exact text.

## Timing and limits

- Wait and tracker days are the campaign's working days. Hours are exact clock hours.
- Steps run only in the campaign's working hours, and within its daily limits: up to 25 invites and
  50 messages a day per campaign, and all running campaigns on one account share that account's
  limits.
- A TRACKER after an invite waits for acceptance; after a message it waits for a reply; after any
  other step it simply holds for its duration.

## Your answer

Explain the sequence as a short outline a person can scan. Say why each wait and branch is there in
one line. Offer one improvement at a time.
