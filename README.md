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

## What you can ask your AI to do in Buildertrend

These are real jobs Buildertrend users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Buildertrend account.

### Leads and CRM

#### How do I get new leads from HubSpot into Buildertrend with all the fields, not just name, phone and email?

Yes. Buildertrend's HubSpot integration is switched on in Company Settings, and users report it carries only basic contact fields. With Cotlet, your agent reads each new HubSpot lead and creates a Buildertrend lead opportunity with every field you choose. Nothing is created until you say yes.

Ask your agent: "Take today's new HubSpot leads and create a Buildertrend lead opportunity for each with name, phone, email, address and project type."

As an API endpoint: Yes. Save the lead copy as an endpoint in Cotlet and call it every hour from n8n, Make or Zapier.

#### How do I send leads from my website contact form straight into Buildertrend without iframes or retyping them?

Yes. Buildertrend has no Zapier app and its API is in early access. With Cotlet, your agent reads the lead email from your form and adds it as a lead opportunity in your signed-in Buildertrend account. Nothing is created until you say yes.

Ask your agent: "Read today's website form emails and add each person to Buildertrend as a lead opportunity with phone, address and what they asked for."

As an API endpoint: Yes. Save the lead entry as an endpoint in Cotlet and call it from n8n, Make or Zapier whenever a form email arrives.

#### How do I move my Buildertrend contacts, jobs and leads into HubSpot or another CRM?

Yes. With Cotlet, your agent reads the contacts, jobs and lead opportunities in your signed-in Buildertrend account and adds them to HubSpot or another CRM, both signed in in your Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Read my Buildertrend contacts and lead opportunities and add each one to HubSpot with name, phone, email and job. Show me five first."

As an API endpoint: Yes. Save the contact read as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier.

### Accounting and payroll

#### How do I connect Buildertrend to QuickBooks Online so partial payments and bills do not end up as double entry?

Yes. Buildertrend has its own two-way QuickBooks Online integration for jobs, clients, bills and invoices. With Cotlet, an automation in the cloud checks Buildertrend and QuickBooks side by side every day and voids the bills or payments entered twice. Nothing is voided until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Compare this month's Buildertrend bills and payments with QuickBooks Online and list any that appear twice or only in one."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

#### How do I connect Buildertrend to Xero so cost codes map to the right products and services and job costing ties to my P&L?

Yes. Buildertrend has its own Xero integration. With Cotlet, your agent compares your cost codes in Buildertrend with the products and services in Xero and fixes the codes that map to the wrong item or to none. Nothing is changed until you say yes. Then it does the whole list itself.

Ask your agent: "List my Buildertrend cost codes and the Xero product or service each one maps to, and flag codes with no match."

#### Can AI check my Buildertrend job cost against QuickBooks every month and list what does not match?

Yes. With Cotlet, your agent reads job cost in your signed-in Buildertrend account and the same job in QuickBooks Online, and lists the cost codes where the totals differ.

Ask your agent: "Compare job cost by cost code in Buildertrend with QuickBooks for the Hill Street job and list every difference."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### Can AI read a vendor bill or invoice and enter it in Buildertrend with the right cost code?

Yes. Buildertrend extracts data from bills and invoices with its built-in AI, inside the product only. With Cotlet, ChatGPT or Claude reads a bill from your inbox and enters it in your Buildertrend account with the cost code you set. Nothing is saved until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read this vendor invoice PDF and enter it as a bill in Buildertrend with the best cost code. Show me before saving."

#### How do I get Buildertrend time clock hours into ADP or Gusto payroll without fixing entries by hand every pay period?

Yes. Buildertrend lists Gusto as its only payroll integration. With Cotlet, your agent reads each person's Time Clock hours in Buildertrend and enters them in ADP or Gusto, signed in in the same Cloud Browser. Nothing changes until you say yes.

Ask your agent: "Take this pay period's Buildertrend time clock hours per person and fill them into Gusto. Stop before submitting."

As an API endpoint: Yes. Save the hours read as an endpoint in Cotlet that returns JSON per person, and pass it to payroll from n8n or Make.

### Client updates and approvals

#### Can AI write my weekly client update from the daily logs and photos in Buildertrend, and send it for me to approve?

Yes. Buildertrend drafts Client Updates from logs and photos on its own, inside the product. With Cotlet, an automation writes the weekly update in your tone from each job's logs and photos and sends it every week. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read this week's daily logs and photos for the Hill Street job and write a short client update for me to approve."

As an API endpoint: Yes. Save the weekly read as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get the drafts.

#### Can an AI agent chase clients whose change orders or selections have not been approved in Buildertrend?

Yes. With Cotlet, your agent lists the change orders and selections in your Buildertrend account still waiting for the client and drafts a polite reminder for each. Nothing is sent until you say yes.

Ask your agent: "List Buildertrend change orders and selections waiting for client approval for more than 5 days and draft a reminder for each client."

As an API endpoint: Yes. Save the waiting list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Does Buildertrend connect to Zapier or Make, and how do I trigger something when a change order is approved or a daily log is posted?

Yes. Buildertrend has no Zapier or Make app and no webhooks a builder can turn on. With Cotlet, an automation in the cloud checks your signed-in Buildertrend account every 15 minutes for newly approved change orders and new daily logs, and tells you or starts the next step. It is not instant.

Ask your agent: "Check Buildertrend for change orders approved today and daily logs posted today and list them with job and amount."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every hour from n8n, Make or Zapier to start your next step.

### Daily work and bids

#### Can AI turn the daily logs from all my active Buildertrend jobs into one end-of-day email?

Yes. With Cotlet, your agent reads today's daily logs across your active jobs in Buildertrend and writes one summary by job. It sends the email only after you approve. Nothing is sent until you say yes.

Ask your agent: "Read today's Buildertrend daily logs for all active jobs and write one end-of-day summary grouped by job."

As an API endpoint: Yes. Save the daily read as an endpoint in Cotlet and call it at 5 pm from n8n, Make or Zapier to email the summary.

#### Can an AI agent add tasks in Buildertrend from my field walk notes and photos?

Yes. With Cotlet, your agent reads your walk notes, finds the to-dos and adds each as a task on the right job in your signed-in Buildertrend account. Nothing is created until you say yes.

Ask your agent: "Read my walk notes for the Oak Street job and add each to-do as a Buildertrend task with a due date. Show me the list first."

As an API endpoint: Yes. Save the task entry as an endpoint in Cotlet and call it from n8n, Make or a script when you send notes.

#### Can an AI agent read the bid emails I get from subs and enter them in Buildertrend for me?

Yes. With Cotlet, your agent reads the bid emails in your inbox, pulls out the trade, price and scope and enters each as a bid in your signed-in Buildertrend account. Nothing is saved until you say yes.

Ask your agent: "Read this week's sub bid emails and enter each one in Buildertrend as a bid with trade, price and scope. Show me the list first."

#### Can I connect Buildertrend to ChatGPT or Claude so it can answer questions about my jobs, budgets and schedules?

Yes. Buildertrend has no official MCP server. With Cotlet, ChatGPT or Claude opens your signed-in Buildertrend account and answers from the screens: which jobs are behind, what a budget shows, what is on the schedule this week.

Ask your agent: "Which of my Buildertrend jobs have schedule items overdue this week, and what is each budget showing?"

As an API endpoint: Yes. Save a question you ask often as an endpoint in Cotlet and call it from n8n, Make or a script.

### Reports and dashboards

#### How do I get Buildertrend data into Power BI or Google Sheets for a dashboard, with no API access?

Yes. Buildertrend's API is in early access with a waitlist. With Cotlet, your agent reads reports such as WIP and Budgeted vs Projected in your signed-in account and adds the rows to a Google Sheet that Power BI can read.

Ask your agent: "Read my Buildertrend WIP report and add one row per job to my Google Sheet."

As an API endpoint: Yes. Save the report read as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to refresh the sheet.

#### How do I schedule a weekly export of a Buildertrend report so it lands in my inbox or a spreadsheet?

Yes. Buildertrend reports are customisable but you run each one by hand. With Cotlet, your agent runs the report in your signed-in account and puts the result in a spreadsheet or an email draft.

Ask your agent: "Run my Buildertrend Budgeted vs Projected report and give me the result as a CSV."

As an API endpoint: Yes. Save the report run as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to send it to your inbox.

#### How do I export Buildertrend job cost to date by cost code to Excel for my monthly AIA G702/G703 draw?

Yes. With Cotlet, your agent reads the job cost by cost code in your signed-in Buildertrend account and gives you a table or CSV to paste into your G702 and G703 draw. It does not fill the AIA forms itself.

Ask your agent: "Read job cost to date by cost code for the Hill Street job in Buildertrend and give me a CSV."

As an API endpoint: Yes. Save the job cost read as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier.

### Export and import

#### How do I export everything from Buildertrend (jobs, files, contacts, cost catalog) before I cancel?

Partly. Users report that Buildertrend support has no whole-account export, and a proposal's estimate worksheet downloads as CSV. With Cotlet, your agent goes job by job through your signed-in account and saves contacts, estimates and files to folders you keep. Anything the app shows no way to view or download stays behind.

Ask your agent: "Go through every Buildertrend job and save its estimate CSV, contacts and files into one folder per job."

#### How do I import an estimate from Google Sheets or Excel into Buildertrend?

Yes. Buildertrend has its own import for estimates, with a limit of 500 lines. With Cotlet, your agent reads your sheet and enters every line in the estimate in your signed-in account, so the limit does not apply. Nothing is saved until you say yes. Then it enters the whole estimate itself.

Ask your agent: "Take the lines in this Google Sheet and add them to the Hill Street estimate in Buildertrend with cost code and price. Show me the first ten first."

#### How do I import a project schedule from Excel into Buildertrend?

Yes. Buildertrend's schedule import is limited to 500 items. With Cotlet, your agent reads your spreadsheet and adds each schedule item with its dates in your signed-in account, however many there are. Nothing is created until you say yes. Then it adds the whole schedule itself.

Ask your agent: "Read this Excel schedule and add each item to the Oak Street schedule in Buildertrend with start and end dates. Show me the list first."

#### How do I bulk import cost codes and a cost catalog into Buildertrend?

Yes. Buildertrend has its own import with limits of 500 cost codes and 5,000 catalog items. With Cotlet, your agent adds every entry from your spreadsheet in your signed-in account and checks the result against your list. Nothing is created until you say yes. Then it adds the whole list itself.

Ask your agent: "Read this spreadsheet of cost codes and add each missing one to Buildertrend. Show me the list of missing codes first."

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
