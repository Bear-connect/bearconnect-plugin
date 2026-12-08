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

Every action that changes something, such as sending a message or launching a campaign, asks you
first. Bearconnect's servers do the work; this repository holds only the plugin's instructions and
settings.

## Install

| App                | How                                                                                                                   |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Claude Code        | `claude plugin marketplace add Bear-connect/bearconnect-plugin`, then `claude plugin install bearconnect@bearconnect` |
| Codex              | `codex plugin marketplace add Bear-connect/bearconnect-plugin`, then `codex plugin add bearconnect@bearconnect`       |
| Gemini CLI         | `gemini extensions install https://github.com/Bear-connect/bearconnect-plugin`, then `/mcp auth bearconnect`          |
| VS Code            | Run **Chat: Install Plugin from Source** and enter `Bear-connect/bearconnect-plugin`                                  |
| Cursor             | Install Bearconnect from the marketplace, or add the server address in your MCP settings                              |
| Claude and ChatGPT | Add Bearconnect from the app's connector or plugin directory                                                          |

Then ask, for example: "How did my LinkedIn outreach do this week?"

## Before you connect

Your Bearconnect organization needs an active subscription, and its owner must allow connected apps
in **Settings → Connected Apps**. Full setup steps, tools and troubleshooting:
[docs.bearconnect.io](https://docs.bearconnect.io/docs/mcp-overview).

## Support

[docs.bearconnect.io/docs/support](https://docs.bearconnect.io/docs/support)
