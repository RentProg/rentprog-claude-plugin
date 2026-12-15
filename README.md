<p align="center">
  <img src=".claude-plugin/icon.png" alt="RentProg" width="96" height="96">
</p>

<h1 align="center">RentProg plugin for Claude Code</h1>

<p align="center">
  <b>Official plugin by RentProg</b> · works with any MCP client
</p>

<p align="center">
  <a href="https://rentprog.com/en">Website</a> ·
  <a href="https://docs.rentprog.com/settings/ai-agents">Documentation</a> ·
  <a href="https://rentprog.com/en/tariffs">Pricing</a> ·
  <a href="https://rentprog.com/en/privacy">Privacy policy</a> ·
  <a href="https://rentprog.com/en/contacts">Contact</a>
</p>

> [!NOTE]
> **This is the official repository of [RentProg](https://rentprog.com/en)**, published and maintained by RentProg Unipessoal Lda (Portugal), the company behind the RentProg rental management software. The install command below is the same one given in the [RentProg documentation](https://docs.rentprog.com/settings/ai-agents).
>
> The plugin contains no executable code: only the address of RentProg's own MCP server and five skill prompts. Your AI client connects straight to RentProg, and you sign in on RentProg's own page — the plugin never sees or stores your password.

Your **RentProg** rental-fleet data and actions for AI agents through MCP — CRM, fleet and bookings, money, staff — plus five ready-made skills:
`/rentprog:morning-brief`, `/rentprog:debtors`, `/rentprog:fleet-load`, `/rentprog:client-dossier`, `/rentprog:period-summary`.

You connect with your own RentProg account (OAuth): no key to copy. The agent acts on your behalf and sees exactly the branches, records and fields you see in RentProg — nothing more. For each area you choose what it may do: nothing, read, or change data — with your approval, with a preview, or immediately.

## Requirements

- A RentProg account whose plan includes the **“MCP for AI agents”** service ([setup guide](https://docs.rentprog.com/settings/ai-agents)). If the *AI agent keys* section in your profile shows “not included in your plan”, ask RentProg support to enable it. Pricing: https://rentprog.com/en/tariffs
- Claude Code 2.x. For Claude in the browser or the desktop app, ChatGPT, Cursor, Codex and other clients see “Other AI clients”.

## 1. Find your server address

RentProg → your **Profile** → section **AI agent keys**. The hint at the top shows the connector name and the MCP server address for your company. It depends on where your company works:

| Product | For companies in | MCP server address |
| --- | --- | --- |
| RentProg | Russia and CIS | `https://api.rentprog.ru/mcp` |
| RentProg EU | Europe | `https://api.rentprog.com/mcp` |

Use exactly the address from your profile: an account exists only in its own region, and signing in on the other one will not work.

## 2. Install the plugin

```
/plugin marketplace add RentProg/rentprog-claude-plugin
/plugin install rentprog@rentprog
```

When the plugin asks for the **RentProg MCP server address**, paste the address from step 1.

## 3. Sign in

Open `/mcp`, select the `rentprog` server and choose to authenticate. A RentProg page opens in your browser:

1. Sign in to RentProg as usual.
2. On the consent screen choose the access level for each area (see “Access by area”) and click **Allow**.
3. Return to Claude Code: `/mcp` shows `rentprog` as connected, with its tools.

Check the connection: `company_reference` should return your branches, and `whoami` shows the effective level in each area. The number of tools depends on your role and the chosen levels. To change the levels, revoke the app in RentProg and sign in again — a new consent replaces the previous one.

The connection appears in RentProg → Profile → **AI agent keys** → **Connected applications**. Revoke it there at any time: the agent loses access on its very next request.

## Upgrading from 2.x

Version 3.0.0 no longer uses a personal `rpa_` key in the plugin.

1. Update: run `claude plugin marketplace update rentprog`, then `claude plugin update rentprog@rentprog`, and restart Claude Code.
2. Check the server address in `/plugin configure rentprog` and sign in through `/mcp` as in step 3.
3. If the old key is not used anywhere else (Cursor, Codex, the CLI), revoke it in RentProg → Profile → AI agent keys.

## Use it

Ask in your own language. Examples:

- “What's on today?” → `/rentprog:morning-brief`
- “Who owes us more than 5 days?” → `/rentprog:debtors`
- “Which cars have been idle for a week?” → `/rentprog:fleet-load`
- “Tell me about client Ivanov before I call him” → `/rentprog:client-dossier`
- “How much did we earn last week?” → `/rentprog:period-summary`
- “Which leads are waiting for a reply?”, “Extend booking 1234 by two days”, “Record a 5,000 cash payment for booking 1234” — plain language works too; changes follow the chosen levels.

Every answer comes from a tool call; every record carries a `ui_url` you can open in RentProg.

### Daily report on a schedule

In Claude Code you can schedule the brief, e.g. every weekday at 08:30:

```
/loop 08:30 weekdays /rentprog:morning-brief
```

(or use your OS scheduler to run `claude -p "/rentprog:morning-brief"` and send the output to Telegram/email).

## Access by area

| Area | What it includes |
| --- | --- |
| CRM | leads, pipeline, conversations with clients (including Teletype), CRM tasks |
| Fleet and bookings | bookings, cars, clients, schedule, fines, booking documents, inventory and add-ons, rent-to-own, telematics, marketplaces, taxi, tasks, to-dos and checklists |
| Money | payments and cash desks, transfers, debts, invoices, deposits, investors, contractors, money for a period, fleet economics, staff performance, suspicious operations |
| Staff | employees and agents, their balances, shifts and shift templates, ratings |

| Level | What the agent can do |
| --- | --- |
| No access | does not see the area |
| Read | only looks at data |
| Write with approval | prepares a change that runs only after you approve it in RentProg |
| Write with preview | first gets the result of the change (e.g. the reply text to a client), then confirms it itself within 10 minutes |
| Write immediately | makes the change at once |

The consent screen suggests reading CRM, fleet and money, with staff at “No access”. Levels above what your role allows are not offered, and if your rights are reduced later, the agent follows the new rights immediately. We recommend “Write with approval” for money and “Write with preview” for CRM.

## Changes through the agent

The agent changes data the same way an employee does on the RentProg screens, with the same checks: what the screen does not let your role do, the agent will not do either.

- **CRM:** reply to a client (including Teletype), create and edit a lead, move it through the pipeline, link a booking or contact, save a file from the conversation, notes and tasks, archive, convert to a client, Avito blacklist.
- **Fleet and bookings:** create and edit a booking, change its status, hand over, take back, extend; add-ons, damages, photos; clients and their files; cars, prices, maintenance, inspections, repairs; fines; inventory; rent-to-own; a template message to the client; marketplace decisions; telematics and taxi; tasks, to-dos and checklists.
- **Money:** payments (create, post, cancel), booking payment, transfers between employees, debts, invoices, fine payment, investors, contractors.
- **Staff:** employees and agents, balances, shifts, ratings.

The agent does not create documents — a contract is put together in RentProg; the agent sends existing booking documents and requests a signature (DocuSeal, OkiDoki).

With “Write with approval” a prepared change waits in RentProg → **Awaiting approval** (menu item and a notification in the bell); without a decision it expires in 24 hours. A client signature passed by the agent always waits for approval. Some actions go out into the world and cannot be undone — messages to clients, the Avito blacklist, sending documents, commands to a car, marketplace decisions, taxi operations, paid client checks; some of them run in the background (`accepted`), and the agent learns the outcome with `operation_status`. Every change carries an `idempotency_key`, so a repeated call does not do the work twice.

Everything the agent changed is marked “via agent” in cards, payments and booking history.

## What the agent can see by role

The chosen levels cap the agent from above; the employee's role also limits the data scope and fields.

| Role in RentProg | Scope | Access levels | Fields and tools |
| --- | --- | --- | --- |
| superadmin | whole group | up to “Write immediately” in every area | everything, incl. car cost and the money report |
| admin | own branch — whole group only with “can change branch” | up to “Write immediately” in every area | everything, incl. car cost and the money report |
| manager | own branch — whole group only with “can change branch” | up to “Write immediately” in every area | operational booking sums; **no car cost and no money report** |
| user | own branch — whole group only with “can change branch” | up to “Write immediately”, except Staff | operational booking sums; **no car cost, money report, fleet economics, staff performance or suspicious operations** |
| guest | whole group | “Read” only, except Staff | money in full; **no personal data of individual clients** (name, phone, email, birthday, tax id, balance) — companies in full; CRM as on the CRM screen, with contacts |
| partner, agent | — | cannot connect AI agents | — |

The CRM area is available only if CRM is enabled for your company and you have CRM access, as on the CRM screen.

## Tools

56 read tools and 75 write tools across the four areas; the agent sees the ones your levels and role allow (`/mcp` lists them, `whoami` shows the levels). The read core: `company_reference` · `get_card` · `search_bookings` · `search_clients` · `search_cars` · `schedule` · `availability_quote` · `receivables` · `fleet_status` · `client_dossier` · `money_report` · `fleet_economics` · `staff_performance` · `anomalies` · `fines` · `recent_changes` · `crm_leads` · `crm_lead` · `crm_messages` · `crm_tasks` · `operation_status`.

Limits per connection: reads — 60 calls/minute and 1000/hour; changes — 20/minute and 300/hour. Windows: `schedule` and `recent_changes` ≤ 31 days; `money_report`, `fines`, `fleet_economics`, `staff_performance` and `anomalies` ≤ 366 days; pages ≤ 50 items.

## Other AI clients

The plugin packages the server for Claude Code, but the server itself is a plain MCP endpoint over HTTP. The [setup guide](https://docs.rentprog.com/settings/ai-agents) covers each client step by step.

| Client | How it connects |
| --- | --- |
| Claude in the browser and the desktop app | custom connector with the name and address from your profile; sign in to RentProg (OAuth) |
| ChatGPT | app in developer mode with the address from your profile; sign in to RentProg (OAuth) |
| Cursor, Codex and other MCP clients without OAuth | personal `rpa_` key from your profile in the `Authorization: Bearer` header |
| Agents with a terminal | the RentProg CLI, [`@rentprog/cli`](https://github.com/RentProg/rentprog-cli), with a personal key |

The five skills are Claude Code slash commands and do not carry over — elsewhere just ask in plain language, the tool descriptions are self-sufficient.

### Personal key

RentProg → Profile → **AI agent keys** → **Create key**. Choose the access level for each area and copy the key: it starts with `rpa_` and is shown **once**. The same window shows the MCP server address and, for agents with a terminal, a ready-made CLI command. A key is valid for one year; up to 5 active keys per user (apps connected via OAuth do not count); revoking takes effect immediately.

### Cursor

Create `.cursor/mcp.json` in your project (or `~/.cursor/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "rentprog": {
      "url": "MCP_address_from_your_profile",
      "headers": { "Authorization": "Bearer rpa_your_key" }
    }
  }
}
```

Keep the file out of version control: it contains your key. A revoked key stops working immediately, so revoking in RentProg is enough if the file leaks.

### Codex

```bash
export RENTPROG_API_KEY=rpa_your_key
codex mcp add rentprog --url <MCP address from your RentProg profile> --bearer-token-env-var RENTPROG_API_KEY
```

### ChatGPT agent mode and other agents with a terminal: the CLI

Any agent that runs shell commands can use the RentProg CLI, [`@rentprog/cli`](https://github.com/RentProg/rentprog-cli). Every tool of this plugin is a CLI command, with the same key and the same access. Give the agent the **command for agents with a terminal** from the key window — it already contains the key and the address of your region (Node.js 20.18+ is required). The agent then works with `npx -y @rentprog/cli@0 tools`, `… help <tool>` and `… <tool> [flags]`. Writes follow the key's levels: a preview is applied only after confirmation (`--yes`, a `y` answer in a terminal, or the continuation command the CLI prints); `--wait` waits for your decision on an approval.

## Known limitations

- The agent does not create documents (contracts are put together in RentProg); it sends existing ones.
- Claude Cowork: plugin installation is not yet confirmed in Cowork; use Claude Code, or connect RentProg as a custom connector in Claude.
- Cash balances in `money_report` are cashbox balances (card-to-card, terminal, bank); employees' personal cash accounts are not included.

## Security

You sign in on RentProg's own page; Claude Code receives only an access token for the MCP server, stores it as it stores other MCP credentials, and sends it only to the configured RentProg address. The token carries the levels you chose on the consent screen, nothing more. Revoke access any time in RentProg → Profile → AI agent keys → Connected applications. RentProg logs every tool call (who, which tool, how long, outcome) without arguments or data.

**Where the data goes.** Everything the connection can see, including your clients' personal data, is sent by the agent to the AI service you connect. Your company chooses that service and, as the data controller, is responsible for sharing data with it. If the agent does not need clients' personal data, connect as an employee with the guest role and set CRM to “No access”.

Text written by clients (CRM conversations, lead fields, notes) reaches the agent as data. Combining CRM read access with “Write immediately” for money is risky — a client's message could push the agent into a payment; keep money on approval.

## Support

- Setup guide: [How to connect an AI agent to RentProg](https://docs.rentprog.com/settings/ai-agents)
- Help center: [docs.rentprog.com](https://docs.rentprog.com)
- Questions about your account or plan: [contact RentProg](https://rentprog.com/en/contacts) or write to support in the RentProg app
- Problems with the plugin itself: [open an issue](https://github.com/RentProg/rentprog-claude-plugin/issues)

## License

MIT — see [LICENSE](LICENSE).
