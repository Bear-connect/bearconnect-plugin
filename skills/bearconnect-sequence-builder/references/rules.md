# Rules a sequence must follow

Bearconnect checks these on every save and again at launch. A save is refused only for problems it
adds; launch checks everything.

## Check before saving

- [ ] The first step is CONNECTION_REQUEST, VIEW_PROFILE or IF_CONNECTED.
- [ ] Every step follows a step allowed before it (table below).
- [ ] Every step has exactly one step before it: no loops, no shared END_FLOW, no links to missing
      steps.
- [ ] Once only: CONNECTION_REQUEST, FOLLOW, IF_CONNECTED, WITHDRAW_INVITE. At most 3 SEND_INMAIL.
- [ ] IF_CONNECTED is first, or straight after CONNECTION_REQUEST then TRACKER.
- [ ] IF_REPLY_RECEIVED is straight after SEND_MESSAGE then TRACKER, and its yes branch is END_FLOW.
- [ ] SEND_MESSAGE and ENDORSE_SKILLS never sit below the no branch of IF_CONNECTED.
- [ ] SEND_INMAIL sits below the no branch of IF_CONNECTED, on an account with InMail.
- [ ] WITHDRAW_INVITE has CONNECTION_REQUEST above it and is on the no branch of IF_CONNECTED.
- [ ] Every text with a variable has a fallback without variables; an InMail subject with a variable
      has a `fallbackSubject`.
- [ ] Every WAIT and TRACKER is 1 to 365 hours or days.
- [ ] Every branch ends at its own END_FLOW (needed to launch).

## What may follow each step

| Step                            | May be followed by                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------------------ |
| CONNECTION_REQUEST              | TRACKER, END_FLOW                                                                                      |
| SEND_MESSAGE                    | TRACKER, END_FLOW                                                                                      |
| TRACKER                         | IF_CONNECTED, IF_REPLY_RECEIVED, END_FLOW                                                              |
| WAIT                            | anything except WAIT or TRACKER                                                                        |
| IF_CONNECTED, IF_REPLY_RECEIVED | anything except another condition (and the branch limits below)                                        |
| VIEW_PROFILE                    | WAIT, END_FLOW, CONNECTION_REQUEST, FOLLOW, ENDORSE_SKILLS, LIKE_POST, SEND_MESSAGE, SEND_INMAIL       |
| FOLLOW                          | WAIT, END_FLOW, CONNECTION_REQUEST, VIEW_PROFILE, LIKE_POST, SEND_MESSAGE, SEND_INMAIL, ENDORSE_SKILLS |
| LIKE_POST, ENDORSE_SKILLS       | WAIT, TRACKER, END_FLOW, SEND_MESSAGE, FOLLOW                                                          |
| SEND_INMAIL                     | WAIT, TRACKER, END_FLOW, CONNECTION_REQUEST, VIEW_PROFILE, FOLLOW, LIKE_POST                           |
| WITHDRAW_INVITE                 | END_FLOW, WAIT, SEND_INMAIL                                                                            |

## Branch limits

| Branch                | Not allowed as its first step                             |
| --------------------- | --------------------------------------------------------- |
| IF_CONNECTED yes      | CONNECTION_REQUEST, SEND_INMAIL, WITHDRAW_INVITE, TRACKER |
| IF_CONNECTED no       | SEND_MESSAGE, ENDORSE_SKILLS (and not anywhere below)     |
| IF_REPLY_RECEIVED yes | anything but END_FLOW                                     |
| IF_REPLY_RECEIVED no  | SEND_INMAIL, CONNECTION_REQUEST, WITHDRAW_INVITE, TRACKER |

## When a save is refused

The refusal's `errors` name each step as `nodes.<index>`. Find that step in the list you sent, fix
the rule it breaks, and save again. Do not guess: re-read the step and the table above.
