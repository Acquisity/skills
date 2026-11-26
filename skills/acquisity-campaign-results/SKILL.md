---
name: acquisity-campaign-results
description: "Check how Acquisity cold email campaigns are doing: sends, opens, replies, which leads replied, and what to change next. Use when someone asks how their outreach is going or who replied."
---

# Report on Acquisity cold email results

## Connect

Use the Acquisity MCP server at https://api.acquisity.ai/mcp (Streamable HTTP). The person signs in with OAuth and picks one workspace, or every workspace where they're an owner, admin or member, and Read-only or Full access. In Claude Code: `claude mcp add --transport http acquisity https://api.acquisity.ai/mcp`.

Start every session with `list_workspaces` and pass its `id` as `workspaceId` to every other tool.

## Steps

1. `list_campaigns` (active campaigns by default) and pick the ones the person cares about.
2. `get_campaign_metrics` for each: sent, opened, replied, interested (positive) replies. Report the interested reply rate, not just counts.
3. `list_campaign_leads` filtered by status to find who replied, then `get_campaign_lead` for details.
4. For a full list, `export_campaign_leads` returns CSV pages.
5. To hear about new positive replies as they happen, `create_webhook` with an HTTPS endpoint (needs `webhooks:write`; store the secret it returns once).

## Reading the numbers

- Cold Email Agent tests message variants and judges them after about 100 sends each. Don't call a variant a winner before that.
- Judge on interested reply rate, not total reply rate, because out-of-office, unsubscribe and "not interested" replies don't count. For the whole campaign, divide interested replies (`totalOpportunities`) by people contacted (`newLeadsContactedCount`), not by emails sent.
- Typical interested reply rates differ by method, so compare like with like: Podcast 1 to 2%, Interview 0.5 to 1.5%, AI Business Audit 0.5 to 1%, Direct 0.3 to 0.8%.
- The campaign's Healthy and Winner targets judge each email version on its own sends. Read them with `get_campaign_agent_settings` (`thresholds.healthyPositiveReplyRate` and `thresholds.winnerPositiveReplyRate`). `null` means the method default applies: Healthy 1% and Winner 2% for Podcast and Interview, and Healthy 0.5% and Winner 1% for Direct and AI Business Audit.
- Judge the whole campaign on people contacted, against its method's bar: Podcast 1%, Interview 0.5%, Direct and AI Business Audit 0.3%. Don't call it failing while it's at or above the bar. From 700 people contacted, a campaign below the bar can be called failing.
- Before 700, it can fail early only from 500 contacted, once it's at least 7 days old, and only if it couldn't reach the bar by 700 even if everyone else contacted replied at 3 times the bar (Acquisity calls this "Failing early"). Otherwise it's too early to call.
- AI SDR answers replies and books calls automatically, so check the CRM before following up by hand.

## Changing a campaign

- `pause_campaign` stops sending. Ask first.
- To try a new angle, `duplicate_campaign` into a draft, change it, then follow the launch steps in the acquisity-cold-email-campaign skill.
