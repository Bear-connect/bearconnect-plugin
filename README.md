# Bearconnect for AI apps

Run your LinkedIn outreach from Claude, ChatGPT, Codex, Gemini CLI, VS Code or Cursor. This plugin
connects your AI app to Bearconnect and teaches it how to use Bearconnect well: finding leads,
building campaign sequences, tracking results, triaging replies, setting up reply rules and drafting
posts.

It bundles:

- **The Bearconnect connection**: `https://mcp.bearconnect.io/mcp`. You sign in with your
  Bearconnect account, pick one workspace, and choose whether the app may only read or may also act.
- **Skills**: how to work with Bearconnect, build a sequence step by step, set up reply rules,
  analyse results, run a weekly report, triage the inbox and check a campaign.
- **Agents** (Claude Code): a read-only analyst, a sequence designer and an inbox assistant.

Tools that send, launch or publish on LinkedIn are marked as such, so your AI app can ask you before
it runs them. Bearconnect's servers do the work; this repository holds only the plugin's
instructions and settings.

## What this plugin runs, sends and fetches

- **Runs nothing on your computer.** There are no scripts, hooks or local servers; only text
  instructions and the address of Bearconnect's server.
- **Connects to one server**, `https://mcp.bearconnect.io/mcp`, after you sign in at
  `https://prod-api.bearconnect.io` and approve the app on `https://bearconnect.io`.
- **Sends** what each request needs, such as a lead's name, a campaign's settings or the text of a
  message, and only for the one workspace you chose.
- **Receives** your workspace's leads, campaigns, conversations, posts and results. If the app asks
  for your email, it receives the address you sign in with, and the approval screen says so.

How Bearconnect handles this data: [privacy policy](https://bearconnect.io/privacy-policy).

## Install

| App                        | How                                                                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Claude Code                | `claude plugin marketplace add Bear-connect/bearconnect-plugin`, then `claude plugin install bearconnect@bearconnect`                   |
| Codex                      | `codex plugin marketplace add Bear-connect/bearconnect-plugin`, then `codex plugin add bearconnect@bearconnect`                         |
| Gemini CLI                 | `gemini extensions install https://github.com/Bear-connect/bearconnect-plugin`, then `/mcp auth bearconnect` in `gemini`                |
| VS Code                    | Turn on `chat.plugins.enabled`, run **Chat: Install Plugin from Source** and enter `https://github.com/Bear-connect/bearconnect-plugin` |
| Claude, ChatGPT and Cursor | Add the server address `https://mcp.bearconnect.io/mcp`, as [the setup guide](https://developers.bearconnect.io/docs/mcp-connect) shows       |

Then ask, for example: "How did my LinkedIn outreach do this week?"

## Before you connect

Your Bearconnect organization needs an active subscription, and its owner must allow connected apps
in **Settings → Connected Apps**. Full setup steps, tools and troubleshooting:
[developers.bearconnect.io](https://developers.bearconnect.io/docs/mcp-overview).

## Support

[developers.bearconnect.io/docs/support](https://developers.bearconnect.io/docs/support)
