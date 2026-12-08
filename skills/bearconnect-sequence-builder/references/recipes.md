# Sequence patterns

Each pattern follows every rule in [rules.md](rules.md). Waits are starting points; adjust them to
the audience. The "standard" template uses 20 working days for acceptance and one working day before
each message.

## 1. Cold outreach with an InMail for people who don't accept

Invite, wait for acceptance, then two messages that stop at a reply. If the invite is not accepted,
withdraw it and send one InMail (needs InMail on the account; without it, end after withdrawing).

```json
{
    "rootNodeId": "invite",
    "nodes": [
        {
            "id": "invite",
            "type": "CONNECTION_REQUEST",
            "nextNodeId": "await-accept",
            "config": {
                "connectionNotes": [
                    {
                        "content": "Hi {{firstName}}, I work with teams like {{companyName}} on outreach. Happy to connect."
                    }
                ],
                "fallbackMessage": "Hi, I work with teams like yours on outreach. Happy to connect."
            }
        },
        {
            "id": "await-accept",
            "type": "TRACKER",
            "nextNodeId": "connected",
            "config": {
                "trackingEvent": { "parameters": { "duration": 14, "durationType": "days" } }
            }
        },
        {
            "id": "connected",
            "type": "IF_CONNECTED",
            "trueNodeId": "pause",
            "falseNodeId": "withdraw",
            "config": {}
        },
        {
            "id": "pause",
            "type": "WAIT",
            "nextNodeId": "message-1",
            "config": { "duration": 1, "durationType": "days" }
        },
        {
            "id": "message-1",
            "type": "SEND_MESSAGE",
            "nextNodeId": "await-reply",
            "config": {
                "messages": [
                    {
                        "content": "Thanks for connecting, {{firstName}}. Would a 15-minute call next week be useful?"
                    }
                ],
                "fallbackMessage": "Thanks for connecting. Would a 15-minute call next week be useful?"
            }
        },
        {
            "id": "await-reply",
            "type": "TRACKER",
            "nextNodeId": "replied",
            "config": {
                "trackingEvent": { "parameters": { "duration": 3, "durationType": "days" } }
            }
        },
        {
            "id": "replied",
            "type": "IF_REPLY_RECEIVED",
            "trueNodeId": "end-replied",
            "falseNodeId": "message-2",
            "config": {}
        },
        {
            "id": "message-2",
            "type": "SEND_MESSAGE",
            "nextNodeId": "end-no-reply",
            "config": {
                "messages": [
                    { "content": "One more idea: here is a two-minute overview. Worth a look?" }
                ]
            }
        },
        { "id": "withdraw", "type": "WITHDRAW_INVITE", "nextNodeId": "wait-inmail", "config": {} },
        {
            "id": "wait-inmail",
            "type": "WAIT",
            "nextNodeId": "inmail",
            "config": { "duration": 2, "durationType": "days" }
        },
        {
            "id": "inmail",
            "type": "SEND_INMAIL",
            "nextNodeId": "end-inmail",
            "config": {
                "messages": [
                    {
                        "subject": "Quick question",
                        "content": "Hi {{firstName}}, I tried to connect earlier. Would a short call be useful?"
                    }
                ],
                "fallbackMessage": "Hi, I tried to connect earlier. Would a short call be useful?"
            }
        },
        { "id": "end-replied", "type": "END_FLOW", "config": {} },
        { "id": "end-no-reply", "type": "END_FLOW", "config": {} },
        { "id": "end-inmail", "type": "END_FLOW", "config": {} }
    ]
}
```

## 2. Warm up first

For audiences where acceptance is hard. The "warm_up_first" template:

1. VIEW_PROFILE
2. WAIT 1 day
3. FOLLOW
4. WAIT 1 day
5. CONNECTION_REQUEST, then the rest of pattern 1 or the standard template.

## 3. Engage, then endorse after connecting

1. VIEW_PROFILE
2. LIKE_POST
3. WAIT 1 day
4. CONNECTION_REQUEST
5. TRACKER (acceptance)
6. IF_CONNECTED
    - yes: ENDORSE_SKILLS, WAIT 1 day, SEND_MESSAGE, TRACKER (reply), IF_REPLY_RECEIVED (yes:
      END_FLOW; no: a follow-up SEND_MESSAGE, then END_FLOW)
    - no: WITHDRAW_INVITE, END_FLOW

## 4. People already connected

For a My Connections campaign or a list of existing connections. The "if_connected" template:

1. IF_CONNECTED (first step)
    - yes: SEND_MESSAGE, TRACKER 2 days (reply), IF_REPLY_RECEIVED
        - yes: END_FLOW
        - no: SEND_MESSAGE (follow-up), TRACKER 2 days, IF_REPLY_RECEIVED (yes: END_FLOW; no: last
          SEND_MESSAGE, then END_FLOW)
    - no: END_FLOW

Attach an event invite, a guide or a short video to a message with `upload_file` first.

## Choosing between them

| Situation                                              | Pattern                                                 |
| ------------------------------------------------------ | ------------------------------------------------------- |
| Free account, cold audience                            | 2, with an empty invite note and a strong first message |
| Premium account, cold audience                         | 1, with a short personal note                           |
| Account with InMail, decision-makers who rarely accept | 1                                                       |
| Existing customers or connections                      | 4                                                       |
| Engaged audience that posts often                      | 3                                                       |

## Replies

A reply ends the lead's sequence, so set up reply rules for the campaign to answer common replies,
or to suggest an answer for approval: see the bearconnect-reply-rules skill.
