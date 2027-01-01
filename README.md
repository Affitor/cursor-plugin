# Affitor for Grok Bot and Cursor

Ask about your [Affitor](https://affitor.com) affiliate programs in chat: partners, commissions, earnings, payouts and billing.

This plugin connects your AI app to the Affitor MCP server at `https://mcp.affitor.com/mcp`. You sign in with your Affitor account and choose what the app may do. It can always read the programs you share. It can make changes only if you allow them. It can't pay anyone or withdraw money.

## What you can ask

**Brands** (program owners):
- "Which partners have driven the most sales since October 1?"
- "List my commissions with their status."
- "How is my program set up, and is the tracker installed?"
- "What is my Affitor bill this week?"

**Partners**:
- "Which programs have I joined?"
- "How much have I earned, and when is it paid?"
- "List my referral links."

## Install

In **Grok Bot**, open **Connect apps**, choose **Add a custom connector**, pick **Remote HTTPS** and enter `https://mcp.affitor.com/mcp`.

In **Cursor**, add the server in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "affitor": { "url": "https://mcp.affitor.com/mcp" }
  }
}
```

Then open **Cursor Settings** › **MCP** and click **Connect** next to Affitor.

## Choose what the app can do

After you sign in, Affitor asks for two choices before you click **Allow**:

- **Permissions:** **Full access**, or **Only select permissions…**. For read-only, pick **Only select permissions…** and leave every write unticked.
- **Programs:** all current and future programs, or only the ones you select (up to 50).

Check the permission choice before you allow: some apps start on **Full access**.

## Tools

| For | Read | Change, only if you allow it |
|---|---|---|
| Brands | `list_programs`, `get_program`, `list_partners`, `get_partner`, `list_applications`, `list_commissions`, `get_commission_summary`, `get_billing`, `check_tracking` | `update_program_listing`, `create_draft_program`, `set_commission_terms`, `publish_program`, `review_application` |
| Partners | `list_my_programs`, `list_my_links`, `get_my_earnings`, `list_my_commissions`, `list_my_payouts`, `get_my_payout_readiness`, `list_my_applications`, `search_marketplace_programs`, `get_marketplace_program`, `get_program_application_context`, `test_link` | `create_link`, `update_link`, `apply_to_program` |

Every connection, read-only ones included, can also have `my_access`, `reduce_access` and `disconnect` to check, narrow or end its own access, and `send_feedback` to send a message to the Affitor team. They can't change your programs.

Your app shows only the tools your account and permissions allow. Publishing a program makes it public, and reviewing an application can email the applicant. What each tool returns, the limits and the filters are in the [MCP guide](https://affitor.com/docs/ai/mcp).

## Disconnect

Brands: **Program settings** › **AI agents**. Partners: the account menu › **Integrations**. You can also ask the app to disconnect Affitor.

## Privacy and support

- Privacy policy: https://affitor.com/privacy
- Terms: https://affitor.com/terms
- Help: https://affitor.com/docs/help or hello@affitor.com

## License

MIT
