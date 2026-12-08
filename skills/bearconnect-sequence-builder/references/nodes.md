# Sequence steps

Every step has an `id` (unique in the sequence), a `type`, its links and a `config`. `rootNodeId`
names the first step. Actions, WAIT and TRACKER link to `nextNodeId`; conditions link to
`trueNodeId` (yes) and `falseNodeId` (no); END_FLOW has no links. `nextNodeId` may be null while a
draft is unfinished, but launch needs every branch to reach END_FLOW.

## CONNECTION_REQUEST

Sends the invite. Once per sequence. Can be the first step.

- `connectionNotes`: at most one `{ "content": "..." }`. Empty sends the invite without a note.
- `fallbackMessage`: the note used when a variable has no value.
- Premium accounts send the note, cut to 300 characters. Free accounts send no note.
- Must be followed by TRACKER (to wait for acceptance) or END_FLOW.

## TRACKER

Waits for something, up to a limit, then moves on.

- `trackingEvent.parameters.duration`: 1 to 365. `durationType`: "hours" or "days" (working days).
  Defaults to 1 day.
- After CONNECTION_REQUEST: waits for acceptance and moves on as soon as it happens.
- After SEND_MESSAGE: waits for a reply.
- After any other step: holds for the duration.
- Only a condition (IF_CONNECTED, IF_REPLY_RECEIVED) or END_FLOW may follow it.

## IF_CONNECTED

Branches on whether the lead is connected. Links only, `config: {}`. Once per sequence. Must be the
first step, or come straight after CONNECTION_REQUEST then TRACKER.

- Yes branch: connected. Not allowed next: CONNECTION_REQUEST, SEND_INMAIL, WITHDRAW_INVITE,
  TRACKER.
- No branch: not connected. SEND_MESSAGE and ENDORSE_SKILLS are not allowed anywhere below it.

## SEND_MESSAGE

Messages someone you are connected to.

- `messages`: at most one `{ "content": "..." }`. `fallbackMessage` for missing variables.
- `attachments`: files from `upload_file`, up to 9 and 20 MB, at most one video.
- `voiceNote`: one audio file of 60 seconds or less.
- Needs text or a fallback to launch.
- Must be followed by TRACKER (to wait for a reply) or END_FLOW.

## IF_REPLY_RECEIVED

Branches on a reply. Links only. Must come straight after SEND_MESSAGE then TRACKER, never after an
InMail.

- Yes branch: may only be END_FLOW. A reply hands the conversation to a person (or to the campaign's
  reply rules).
- No branch: not allowed next: SEND_INMAIL, CONNECTION_REQUEST, WITHDRAW_INVITE, TRACKER.

Any reply in the campaign's conversation ends that lead's sequence, wherever they are in it.

## WAIT

Pauses. `duration` 1 to 365, `durationType` "hours" or "days" (working days). Any step except WAIT
or TRACKER may follow it.

## VIEW_PROFILE, FOLLOW, LIKE_POST

Light-touch steps that make the person aware of you. `config: {}`.

- VIEW_PROFILE can be the first step.
- FOLLOW once per sequence.
- LIKE_POST likes a recent post.

## ENDORSE_SKILLS

Endorses a connection's skills. Only where the lead is connected.

- `endorsement.mode`: "top", "random" or "specific" (needs `endorsement.skills`).
- `endorsement.count`: 1 to 5, 3 by default.

## SEND_INMAIL

Messages someone you are not connected to, using InMail credits. Needs an account with InMail
access. At most 3 per sequence. Must sit below the no branch of IF_CONNECTED (other steps between
are fine). Skipped, spending nothing, if the lead has connected since.

- `messages`: at most one `{ "subject": "...", "content": "..." }`, with `fallbackSubject` and
  `fallbackMessage`.
- InMail replies are not tracked, so no IF_REPLY_RECEIVED after it.

## WITHDRAW_INVITE

Withdraws an invite that was not accepted. Once. Needs CONNECTION_REQUEST above it and must sit on
the no branch of IF_CONNECTED. Followed by END_FLOW, WAIT or SEND_INMAIL.

## END_FLOW

Ends a branch. `config: {}`, no links. Every branch needs its own END_FLOW step: two branches can
never share one, because every step has exactly one step before it.
