# Buildertrend API integration and MCP server: connect Buildertrend to ChatGPT, Claude and any AI agent

Buildertrend API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Buildertrend account: jobs, schedules, daily logs, change orders, bids, budgets, bills and leads, on the same screens your login opens. No developer and no Buildertrend API key needed. Cotlet is independent and is not affiliated with Buildertrend.

**Does Buildertrend have an API or an MCP server?** Buildertrend's Open API is in early pre-release with a waitlist (developer.buildertrend.com, checked 22 Nov 2026). It lists jobs, templates, tasks, punch lists, leads and people, allows 60 requests a minute and no deletes, and needs early access on your Buildertrend account. Buildertrend has no MCP server and no ChatGPT or Claude app; its FAQ says its AI is built in. It has no Zapier or Make app. Its marketplace connects QuickBooks, Xero, Sage Intacct, Gusto, HubSpot, Salesforce and Pipedrive.

## What builders and remodelers ask their AI to do in Buildertrend

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Job cost against QuickBooks | "Compare each job's costs in Buildertrend with the QuickBooks job detail for last month and list what does not match." | Monthly |
| Bills without double entry | "Enter these 6 supplier invoices as bills on the right jobs and cost codes. Show me before you save." | When invoices come in |
| Job cost for the draw | "Export job cost to date by cost code for the Elm Ave job to Excel for my AIA draw." | Monthly |
| Data for your dashboard | "List open jobs with contract price, invoiced, paid and remaining." | Your own endpoint, called from Power BI, Looker Studio or Google Sheets |
| Leads from your website or HubSpot | "Add the new leads from my website form as lead opportunities, with all fields, and skip duplicates." | Your own endpoint, called from your form tool or HubSpot |
| Weekly report in your inbox | "List past-due schedule items and open change orders per job." | Weekly |
| End-of-day summary | "Turn today's daily logs from all active jobs into one email for me." | Daily |
| Client update | "Write this week's update for the Oak St client from the daily logs and photos. I approve before it goes." | Weekly |
| Change order chase | "List change orders and selections still waiting for the client and draft a reminder for each. Send nothing yet." | Weekly |
| Estimate from a spreadsheet | "Build the estimate for the Lee bathroom from this takeoff spreadsheet, with cost codes." | Per bid |
| Time clock to payroll | "Total last week's time clock hours per employee and job for payroll." | Weekly |
| Leaving Buildertrend | "Download every job's documents, daily logs, change orders and financials, job by job, before I cancel." | Once |

Your AI asks you before it sends anything to clients or subs, or changes a schedule, a bill or a change order. Payments stay in your hands: Cotlet refuses payments.

## Your own Buildertrend API, built with Cotlet

Buildertrend's Open API is waitlist-only, in early pre-release. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, Power BI or Looker Studio, HubSpot, n8n, Make, Zapier, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `jobs-list` | jobs with status, client, contract price, invoiced and paid |
| `job-costs` | budget, actual cost and variance per cost code for a job |
| `bills-and-pos` | bills and purchase orders for a period, with job, cost code and amount |
| `open-change-orders` | change orders waiting for the client, with amounts |
| `past-due-items` | schedule items past their date, by job |
| `daily-logs` | daily logs of a date across jobs, with notes |
| `time-clock-hours` | hours per employee and job for a period |
| `new-lead` | adds a lead opportunity from your form or CRM (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/jobs-list \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=buildertrend

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Buildertrend once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Buildertrend tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"buildertrend":{"command":"uvx","args":["buildertrend-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t buildertrend-mcp .
docker run -i --rm -e COTLET_API_KEY buildertrend-mcp
```

Tools: `buildertrend_guide`, `buildertrend_status`, `buildertrend_open`, `buildertrend_read`, `buildertrend_click`, `buildertrend_type`, `buildertrend_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install buildertrend-mcp        # or run it once: uvx buildertrend-mcp connect
buildertrend-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 buildertrend_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 buildertrend_agent.py status    # is Buildertrend ready in your Cotlet.dev account
python3 buildertrend_agent.py guide     # Buildertrend screens and sign-in link
python3 buildertrend_agent.py read      # open Buildertrend, read the page, close the browser
python3 buildertrend_agent.py tools     # list Cotlet.dev tools
python3 buildertrend_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from Buildertrend builders
**Does Buildertrend have an API?**

Yes, but early. Buildertrend's Open API is in pre-release with a waitlist (checked 22 Nov 2026) and needs early access on your account. It lists jobs, templates, tasks, punch lists, leads and people. With Cotlet you build your own endpoints today, in your signed-in account, for the screens your login opens.

**Is there a Buildertrend MCP server or ChatGPT app?**

Not from Buildertrend: its FAQ says its AI is built in. Cotlet is an unofficial MCP server that works in the ChatGPT and Claude apps and in any MCP client.

**Does Buildertrend work with Zapier or Make?**

Buildertrend has no Zapier or Make app (checked 22 Nov 2026). Build your own endpoints with Cotlet and call them from Zapier, Make or n8n, for example when you check for approved change orders or new daily logs.

**Can AI check my Buildertrend job cost against QuickBooks?**

Yes. Your AI compares each job's costs in Buildertrend with the QuickBooks job detail and lists what does not match, so you fix it before month end.

**How do I get Buildertrend data into Power BI or Google Sheets?**

Build a `jobs-list` or `job-costs` endpoint with Cotlet and call it from Google Sheets, Power BI or Looker Studio on a schedule.

**Can AI enter vendor bills in Buildertrend with the right cost code?**

Yes. It reads supplier invoices and enters them as bills on the right jobs and cost codes, after you check them.

**How do I get leads from my website or HubSpot into Buildertrend?**

Buildertrend has a lead form and a HubSpot connection in its marketplace. For other forms, or to keep every field, build a `new-lead` endpoint and call it from your form tool, HubSpot or n8n.

**Can AI write my weekly client update from the daily logs?**

Yes. It reads the week's daily logs and photos for the job and drafts the update. It goes to the client only after you approve it.

**How do I export everything from Buildertrend before I cancel?**

Buildertrend exports job by job. Your AI goes through every job for you and downloads the documents, daily logs, change orders and financials your login can open.

**Can I import an estimate or schedule from Excel or Google Sheets?**

Yes. Your AI enters the lines of your spreadsheet into the estimate or schedule, with cost codes and dates, and shows you before saving.

## Find it on

- [Buildertrend MCP server on Cotlet.dev](https://cotlet.dev/integrations/buildertrend-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=buildertrend&utm_content=find)
- [Buildertrend API with Cotlet](https://cotlet.dev/integrations/api/buildertrend?utm_source=github&utm_medium=readme&utm_campaign=buildertrend&utm_content=find)
- [Does Buildertrend have an API or MCP server?](https://cotlet.dev/api-mcp-status/buildertrend?utm_source=github&utm_medium=readme&utm_campaign=buildertrend&utm_content=find)
- [PyPI package buildertrend-mcp](https://pypi.org/project/buildertrend-mcp/)

## More construction apps on Cotlet

- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Tradify MCP](https://github.com/cotlet-connect/tradify-mcp)
- [Joist MCP](https://github.com/cotlet-connect/joist-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
