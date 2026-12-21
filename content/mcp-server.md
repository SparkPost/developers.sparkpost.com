# MCP Server

The SparkPost MCP server lets AI agents work in your SparkPost account over the
[Model Context Protocol](https://modelcontextprotocol.io/). They can send
transmissions, manage templates and sending domains, pull deliverability metrics,
and much more.

It is a remote server, so there is nothing to install and no API key to create.
Point a supported host at the endpoint for your account, sign in to SparkPost, and
approve the connection.

## Endpoints

| Account | MCP endpoint |
|---|---|
| **SparkPost** | `https://mcp.sparkpost.com/mcp` |
| **SparkPost EU** | `https://mcp.eu.sparkpost.com/mcp` |
| **SparkPost Enterprise** | `https://mcp.sparkpost.com/<tenant>/mcp` |
| **SparkPost EU Enterprise** | `https://mcp.eu.sparkpost.com/<tenant>/mcp` |

Use the endpoint that matches the region your account is in. An account on
[app.sparkpost.com](https://app.sparkpost.com) uses the SparkPost endpoint; an
account on [app.eu.sparkpost.com](https://app.eu.sparkpost.com) uses the SparkPost
EU endpoint.

Enterprise accounts use their own path. Your account manager can give you the
`<tenant>` value for your account.

<!-- Keep the Banner tags on their own lines. Inline, the banner parses as
     phrasing content and its <div> ends up inside a <p>. -->

<Banner status="info">
The server speaks Streamable HTTP. Most hosts need nothing but the endpoint URL and
work out the rest themselves.
</Banner>

## Connecting

The examples below use the SparkPost endpoint. For an EU or Enterprise account, use
your endpoint from the table above instead.

### Claude

In [Claude](https://claude.ai) on the web or in the desktop app, open **Settings →
Connectors → Add custom connector**, name it `SparkPost`, and paste the endpoint
URL for your account. Claude opens a SparkPost sign-in window; approve the
connection and the tools become available in your conversations.

### Claude Code

Add the server from your terminal:

```bash
claude mcp add --transport http sparkpost https://mcp.sparkpost.com/mcp
```

Then run `/mcp` inside Claude Code and choose to authenticate. Your browser opens for
SparkPost sign-in and consent.

`claude mcp list` now reports sparkpost as `! Needs authentication`.

Run `/mcp`.
Select **sparkpost** and press Enter.
Choose Authenticate. Your browser opens SparkPost's consent screen; review your permissions and approve.
The server then reads as connected and the tools work. To sign in again later, /mcp offers Re-authenticate; Clear authentication drops the stored token.

### Cursor

Add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sparkpost": {
      "url": "https://mcp.sparkpost.com/mcp"
    }
  }
}
```

Then open Cursor's MCP settings, find `sparkpost`, and follow the sign-in prompt.

### VS Code

Add the server to `.vscode/mcp.json` in your workspace, or to your user `mcp.json`:

```json
{
  "servers": {
    "sparkpost": {
      "type": "http",
      "url": "https://mcp.sparkpost.com/mcp"
    }
  }
}
```

The first time the server starts, VS Code asks you to trust it and then opens the
SparkPost sign-in.

### Codex

Add the server to `~/.codex/config.toml`:

```toml
[mcp_servers.sparkpost]
url = "https://mcp.sparkpost.com/mcp"
```

Then sign in from your terminal:

```bash
codex mcp login sparkpost
```

### ChatGPT

ChatGPT connects to custom MCP servers in developer mode.

1. Turn on developer mode in **Settings → Security and login**.
2. Open **Plugins**, select **+**, and create a developer-mode app.
3. Name it `SparkPost`, paste the endpoint URL, and choose **OAuth** as the
   authentication method.
4. Sign in to SparkPost and approve the connection.

To use it in a conversation, choose **Developer mode** from the **+** menu and select
SparkPost.

### Google Antigravity

Add the server to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "sparkpost": {
      "serverUrl": "https://mcp.sparkpost.com/mcp"
    }
  }
}
```

1. Navigate to **Settings → Customizations → Installed MCP Servers**.
2. Click **Refresh MCP Servers** if SparkPost is not available at first.
2. Click **Authenticate** next to the SparkPost server. Sign in and approve the connection.
3. Google will provide an authorization code in your browser. Paste the code back into the settings panel in Antigravity, and click **Submit**.


## Signing in

Authorization uses OAuth 2.1 with PKCE. The first time a host connects:

1. It sends you to SparkPost to sign in.
2. SparkPost shows a consent screen where you choose what the connection can do.
3. Approving it returns you to the host with the connection ready to use.

You sign in with your ordinary SparkPost credentials. No API key is created, and
none is pasted into the host.

## Permissions

You select the permissions a connection holds on the consent screen. You may grant
all of your own permissions, or any narrower subset of them.

A connection cannot be granted a permission you do not hold. The available set is
bounded by your role on the account.

## Tools

The server offers 124 tools in 23 families.

| Family | What it covers | Tools |
|---|---|---|
| Transmissions | Send email, and cancel a campaign's scheduled transmissions. | `transmissions_send`, `transmissions_delete` |
| Templates | Create, list, retrieve, update, delete, and preview templates, or preview content without storing it. | `templates_create`, `templates_list`, `templates_get`, `templates_update`, `templates_delete`, `templates_preview`, `templates_preview_inline` |
| Snippets (Labs) | Create, list, retrieve, update, and delete snippets. | `snippets_list`, `snippets_get`, `snippets_create`, `snippets_update`, `snippets_delete` |
| A/B testing | Create, schedule, update, cancel, and delete A/B tests and their drafts. | `ab_tests_list`, `ab_tests_get`, `ab_tests_create`, `ab_tests_update`, `ab_tests_cancel`, `ab_tests_delete`, `ab_tests_create_draft`, `ab_tests_get_draft`, `ab_tests_update_draft`, `ab_tests_delete_draft`, `ab_tests_schedule_draft` |
| Suppression list | Search and count the suppression list; retrieve, add, update, and remove entries. | `suppression_search`, `suppression_summary`, `suppression_get`, `suppression_upsert_bulk`, `suppression_upsert`, `suppression_delete` |
| Recipient lists | Create, list, retrieve, update, and delete recipient lists. | `recipient_lists_create`, `recipient_lists_list`, `recipient_lists_get`, `recipient_lists_update`, `recipient_lists_delete` |
| Recipient validation | Check one email address before sending to it. | `recipient_validation_single` |
| Sending domains | Create, list, retrieve, update, delete, and verify sending domains and their DKIM keys. | `sending_domains_create`, `sending_domains_list`, `sending_domains_get`, `sending_domains_update`, `sending_domains_delete`, `sending_domains_verify`, `sending_domains_dkim_keys_list`, `sending_domains_dkim_keys_create`, `sending_domains_dkim_keys_get`, `sending_domains_dkim_keys_update`, `sending_domains_dkim_keys_delete`, `sending_domains_dkim_keys_verify` |
| Sending IPs | List and retrieve sending IPs; move one to another IP pool or change its auto warmup. | `sending_ips_list`, `sending_ips_get`, `sending_ips_update` |
| Tracking domains | Create, list, retrieve, update, delete, and verify tracking domains, and manage their TLS certificates. | `tracking_domains_create`, `tracking_domains_list`, `tracking_domains_get`, `tracking_domains_update`, `tracking_domains_delete`, `tracking_domains_verify`, `tracking_domains_check_certificate`, `tracking_domains_enable_certificate` |
| Webhooks | Create, list, retrieve, update, delete, and validate webhooks; check batch delivery and the event types they carry. | `webhooks_create`, `webhooks_list`, `webhooks_get`, `webhooks_update`, `webhooks_delete`, `webhooks_validate`, `webhooks_batch_status`, `webhooks_events_documentation`, `webhooks_event_samples` |
| Inbound domains | Create, list, retrieve, and delete inbound domains. | `inbound_domains_create`, `inbound_domains_list`, `inbound_domains_get`, `inbound_domains_delete` |
| Relay webhooks | Create, list, retrieve, update, delete, and validate relay webhooks. | `relay_webhooks_create`, `relay_webhooks_list`, `relay_webhooks_get`, `relay_webhooks_update`, `relay_webhooks_delete`, `relay_webhooks_validate` |
| Metrics | Deliverability overall, over time, and broken down by a dimension; engagement by link, deliveries by attempt, inbox-rate benchmarks, and bounce, rejection, and delay reasons. | `metrics_deliverability_summary`, `metrics_deliverability_time_series`, `metrics_deliverability_breakdown`, `metrics_engagement_by_link`, `metrics_deliveries_by_attempt`, `metrics_inbox_rate_benchmark`, `metrics_bounce_reasons`, `metrics_rejection_reasons`, `metrics_bounce_reasons_by_domain`, `metrics_bounce_classification`, `metrics_rejection_reasons_by_domain`, `metrics_delay_reasons`, `metrics_delay_reasons_by_domain`, `metrics_list_filter_values` |
| Events | Search message events and Events Ingest batch outcomes, fetch sample events, and describe event fields. | `events_search_message`, `events_samples_message`, `events_search_ingest`, `events_documentation_message` |
| Events Ingest | Describe the fields an on-premises MTA sends to the Events Ingest API, with sample payloads. | `ingest_documentation`, `ingest_samples` |
| Subaccounts | List, count, create, retrieve, and update subaccounts. | `subaccounts_list`, `subaccounts_summary`, `subaccounts_create`, `subaccounts_get`, `subaccounts_update` |
| IP pools | Create, list, retrieve, update, and delete IP pools. | `ip_pools_create`, `ip_pools_list`, `ip_pools_get`, `ip_pools_update`, `ip_pools_delete` |
| Account | Retrieve the account, and change account-wide settings. | `account_get`, `account_update` |
| Usage | Retrieve usage for messaging and recipient validation in the current billing cycle. | `usage_get` |
| Users | List and retrieve users, and list pending invites. | `users_list`, `users_get`, `users_list_pending_invites` |
| Data privacy | Submit right-to-be-forgotten and opt-out requests. | `data_privacy_rtbf_request`, `data_privacy_opt_out_request` |
| Seeds | Retrieve seed addresses, and configure and check Automatic Inline Seeding. | `seeds_list`, `inline_seeds_config_get`, `inline_seeds_config_create`, `inline_seeds_config_update`, `inline_seeds_status_get`, `inline_seeds_options_get`, `inline_seeds_options_update` |

### Subaccounts

Tools for resources a subaccount can own, such as templates, sending domains,
suppressions, and A/B tests, take an optional `subaccount` input with the
subaccount's id. The call then reads or changes only that subaccount's resources,
and creates new ones in it. `0` means the primary account alone. Without it, reads
cover the primary account and every subaccount, and writes reach only the primary
account.

### Tools a connection cannot use yet

Some tools need a permission that the consent screen does not offer, so a connection
cannot call them yet:

- `account_update`, `users_list`, `users_get`, and `users_list_pending_invites` need
  permissions SparkPost grants only to API keys.
- `recipient_validation_single` needs a permission SparkPost grants only to API
  keys, on an account with Recipient Validation.
- `account_get` cannot be authorized by an Admin user. Users with any other role can
  authorize it.
- `seeds_list` needs the Deliverability product on the account, and the inline
  seeding tools need Deliverability or Inbox Tracker.
