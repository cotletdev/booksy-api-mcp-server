# Booksy API integration and MCP server: connect Booksy to ChatGPT and Claude

<!-- mcp-name: dev.cotlet/booksy -->

**Yes, ChatGPT, Claude and other AI agents can work in your Booksy account.** That includes Cursor, Codex, OpenClaw and any MCP client, plus automations in n8n, Make and Zapier. Ask in plain words, and the AI reads your calendar and open slots, finds clients who have not been back, moves bookings when someone is off, answers reviews and compares revenue per staff member. It shows you what it will do first and sends nothing to other people until you say so.

As of November 2026, this repo is the missing piece: 28 Booksy tools for AI assistants and scripts.

## What you can ask

> *What does tomorrow look like? List the appointments and any gaps longer than an hour.*
>
> *Tom is off on Friday. Move his bookings to whoever is free at about the same time, and show me the plan first.*
>
> *Compare last week's revenue per staff member with the week before.*
>
> *Which clients have not been in for 60 days and have nothing booked?*

## Two ways to get it

| | [Ready to use, at Cotlet](https://cotlet.dev/integrations/booksy-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=two-ways) | Run it yourself, this repo |
|---|---|---|
| For | salon, barber and beauty business owners | developers |
| Setup | sign in to Booksy once, about 5 minutes, nothing to install | Python and a terminal |
| Works in | ChatGPT and Claude apps, on your phone too, Cursor, Codex, OpenClaw, any MCP client, n8n, Make, Zapier, your own API endpoints (Custom API) | Claude Code, Claude Desktop, Cursor, Codex on your computer |
| Runs | 24/7, your computer can be off | while your computer is on |
| Price | 7 days free, no card | free |

Cotlet is best for salon, barber and beauty business owners who want ChatGPT, Claude or another AI agent to work in Booksy for them, with nothing to install.

**[Start free at cotlet.dev →](https://cotlet.dev/signup?app=booksy&utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=top-button)**

## What barbers, salon owners and beauty pros ask their AI to do in Booksy

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Tomorrow's confirmations | "List tomorrow's appointments with client phone numbers and draft a WhatsApp confirmation for each. Send nothing yet." | Daily |
| Empty slots tomorrow | "Which slots are empty tomorrow per barber, and which regular clients could take them?" | Daily |
| Clients who stopped booking | "Find clients who have not rebooked in 6 weeks and draft a message for each." | Weekly |
| No-shows and deposits | "List this month's no-shows and failed cancellation fees, and the clients I should ask for a deposit." | Monthly |
| Boost clients to dispute | "List this month's Boost charges and mark the clients who were already mine, so I can claim them back." | Monthly |
| Review requests | "List today's checked-out clients and draft a Google review request for each." | Daily |
| Staff commission for payroll | "Download last week's sales per staff member with commission and tips for payroll." | Weekly |
| Income for your accountant | "Export this month's income, fees and tips to a spreadsheet for my accountant." | Monthly |
| Bulk price change | "Raise all fade services by $5 and show me the new prices before you save." | When prices change |
| Appointments in a spreadsheet | "Put each day's appointments in my Google Sheet." | Your own endpoint, called from Google Sheets |
| Client list out | "Export my full client list with phone numbers and visit history to a spreadsheet." | When you need it, or before you switch |

Your AI asks you before it sends, books or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Booksy API, built with Cotlet (hosted)

Booksy gives business owners no API key: its API is for partners only. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, WhatsApp tools, QuickBooks, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `appointments-for-day` | appointments for a date with client, phone, service and staff |
| `open-slots` | empty slots per staff member for a date |
| `lapsed-clients` | clients with no booking for the weeks you name |
| `no-shows` | no-shows and late cancellations with the fee status |
| `boost-clients` | Boost-charged clients for a period, with their first visit |
| `block-time` | blocks a time on a staff member's calendar (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/appointments-for-day \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=booksy

## Find it on Cotlet.dev

- [Booksy MCP server on Cotlet.dev](https://cotlet.dev/integrations/booksy-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=old-repo)
- [Booksy API with Cotlet](https://cotlet.dev/integrations/api/booksy?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=old-repo)
- [Does Booksy have an API or MCP server?](https://cotlet.dev/api-mcp-status/booksy?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=old-repo)

## What you can ask your AI to do in Booksy

These are real jobs Booksy users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Booksy account.

### Calendar and open slots

#### Can ChatGPT or Claude read my Booksy calendar and tell me which slots are empty tomorrow?

Yes. With Cotlet, ChatGPT or Claude opens your signed-in Booksy calendar, lists the empty slots for each staff member tomorrow and shows the regular clients who usually book those times.

Ask your agent: "List tomorrow's empty slots in my Booksy calendar for each barber, and the regulars who usually book those times."

As an API endpoint: Yes. Save the open-slots check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to get the list in Slack or email.

#### How do I stop clients booking awkward gaps in my Booksy calendar?

Partly. Booksy's help centre only covers preparing your calendar to avoid double bookings and gaps. With Cotlet, your agent reads the calendar, lists the short gaps that cannot fit a service and proposes which appointments to move. Nothing changes until you say yes.

Ask your agent: "Find gaps in next week's Booksy calendar too short for any of my services and propose which appointments to move to close them."

#### Can an AI agent move or cancel a client appointment in Booksy and tell the client?

Yes. With Cotlet, your agent finds the client's appointment in your signed-in Booksy calendar, moves it to a free slot or cancels it, and drafts the message to the client. Nothing changes until you say yes.

Ask your agent: "Move Jay R.'s Thursday appointment in Booksy to the next free slot with Marco and draft a short message to Jay. Wait for my OK."

#### Can an AI agent answer client messages and book appointments for me in Booksy?

Partly. Booksy's AI Receptionist for phone calls is in early access, and its ChatGPT plugin is for clients. With Cotlet, your agent checks open slots in your own Booksy calendar and books a client, and drafts the reply. Nothing changes until you say yes.

Ask your agent: "A client asks for a skin fade on Saturday morning. Find a free slot with Marco in Booksy, book it and draft my reply. Wait for my OK."

As an API endpoint: Yes. Save the open-slots check as an endpoint in Cotlet and call it from your own chat or voice agent in n8n or Make before it offers a time.

#### How do I sync my Booksy calendar two ways with Google Calendar so I never get double booked?

Partly. Booksy's help centre documents importing an external calendar, and shows no two-way sync. With Cotlet, your agent copies your Booksy appointments into Google Calendar and lists clashes with your other events, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Add next week's Booksy appointments to my Google Calendar and list any clash with events already there."

As an API endpoint: Yes. Save the appointments read as an endpoint in Cotlet and call it every morning from n8n or Make to update Google Calendar.

### Clients and rebooking

#### Can AI find Booksy clients who have not rebooked in 6 weeks and send them a message?

Yes. With Cotlet, your agent lists the clients in Booksy with no visit and nothing booked for the weeks you choose, and drafts a message for each. Booksy has Message Blasts in Marketing, and nothing is sent until you say yes.

Ask your agent: "Find Booksy clients with no visit in 6 weeks and nothing booked, and draft a short rebooking message for each."

As an API endpoint: Yes. Save the lapsed-client list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I get my Booksy clients a confirmation message on WhatsApp every morning without typing each one?

Partly. Booksy sends its own reminders 24 hours before by text, and has a WhatsApp shortcut on the client card for one chat at a time. With Cotlet, your agent lists the day's appointments with client phones and drafts each message. Cotlet does not send WhatsApp itself, and nothing goes out until you say yes.

Ask your agent: "List tomorrow's Booksy appointments with client name, phone and time, and write a confirmation message for each that I can send on WhatsApp."

As an API endpoint: Yes. Save tomorrow's appointment list as an endpoint in Cotlet and call it every evening from n8n or Make to feed your WhatsApp tool.

#### How do I send a Google review request automatically after every Booksy checkout?

Partly. Booksy's help centre shows no automatic Google review request. With Cotlet, your agent lists the clients checked out today and drafts a review request with your Google link for each. Cotlet does not send texts itself, and nothing goes out until you say yes.

Ask your agent: "List today's checked-out Booksy clients and draft a short Google review request for each, with my review link."

As an API endpoint: Yes. Save today's finished appointments as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### How do I connect Booksy to my own website so clients can book from my page and from my Instagram link?

Partly. Booksy gives you a booking widget code under the Your Website tile and an Instagram Book now button. With Cotlet, your agent opens those screens in your signed-in Booksy account, reads the code and link and lists the steps to paste them. Nothing changes until you say yes.

Ask your agent: "Open the Your Website tile in my Booksy account and give me the widget code and the Instagram booking link with the steps to add them."

### No-shows, deposits and Boost

#### Can AI check my Booksy no-shows and tell me which clients I should ask for a deposit?

Yes. With Cotlet, your agent reads past appointments in your signed-in Booksy account, counts no-shows and late cancellations per client and lists who should pay a deposit.

Ask your agent: "From the last 6 months of Booksy appointments, list clients with 2 or more no-shows or late cancellations and the dates."

As an API endpoint: Yes. Save the no-show count as an endpoint in Cotlet and call it monthly from n8n, Make or a script.

#### How do I automate no-show fees and deposits in Booksy and what do I do when the charge fails?

Partly. Booksy has No-Show Protection under Payments & Checkout, with Deposits or Cancellation Fees and an auto-charge option. With Cotlet, your agent checks the settings and lists failed charges and the clients behind them. Cotlet does not charge or pay, and nothing changes until you say yes.

Ask your agent: "Open No-Show Protection in my Booksy settings, tell me what is switched on and list clients whose last fee or deposit did not go through."

#### Can an AI agent see which Booksy Boost clients were really mine so I can claim the refund?

Yes. Booksy lets you claim a Boost client, and the commission is refunded within 14 business days. With Cotlet, your agent lists the month's Boost clients and marks those who visited you before, so you know which to claim. Nothing is claimed until you say yes.

Ask your agent: "List this month's Booksy Boost clients and mark each who had an appointment with me before their Boost booking."

As an API endpoint: Yes. Save the Boost check as an endpoint in Cotlet and call it monthly from n8n, Make or a script.

### Reports, money and payroll

#### How do I download my Booksy reports and staff commission for payroll?

Yes. Booksy's Reports page lets you pick a period and download a report by hand. With Cotlet, your agent runs the reports for you and gives you sales, commission and tips per staff member as one sheet for payroll.

Ask your agent: "Download last week's Booksy sales per staff member with commission and tips and put them in one sheet for payroll."

As an API endpoint: Yes. Save the weekly commission read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I connect Booksy to QuickBooks or send my income to my accountant?

Yes. Booksy's help centre shows no accounting integration. With Cotlet, your agent reads the month's income from your Booksy reports and enters it in QuickBooks, or sends your accountant a sheet, both signed in in your Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Take last month's income from my Booksy reports and enter it in QuickBooks as sales by day. Show me the figures first."

As an API endpoint: Yes. Save the monthly income read as an endpoint in Cotlet and call it on the first of each month from n8n or Make.

#### How do I bulk change prices or services in Booksy without editing them one by one?

Yes. With Cotlet, your agent opens each service in your signed-in Booksy account and makes the same change, such as a price rise or a new duration. Nothing changes until you say yes to the list.

Ask your agent: "Raise every Booksy service price by 5 percent and round to the nearest dollar. Show me the list of old and new prices first."

### Exports and imports

#### How do I export my full Booksy client list to Excel or CSV when support says to email them?

Yes. Booksy's help centre says to email Support for a copy of the client list. With Cotlet, your agent reads the Clients pages in your signed-in Booksy account and gives you name, phone, email and last visit as a CSV.

Ask your agent: "Read all my Booksy clients and give me one CSV with name, phone, email and last visit."

As an API endpoint: Yes. Save the client read as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to keep a copy in Google Sheets.

#### How do I import my clients from another platform (CSV or Excel) into Booksy?

Partly. Booksy lets you import multiple clients from an Excel file using its template. With Cotlet, your agent can also add clients one by one from your sheet and skip those already in Booksy. Nothing is created until you say yes.

Ask your agent: "Add the clients in this CSV to Booksy with name, phone and email, and skip anyone already there. Show me the first five first."

#### How do I back up my Booksy appointments and client history before I switch to another app?

Yes. With Cotlet, your agent goes through your signed-in Booksy account page by page: clients, past appointments and reports. It saves each list as a file you keep, so you can switch without losing your history.

Ask your agent: "Save my Booksy clients, past appointments and last year's reports as separate CSV files before I switch apps."

#### How do I send my Booksy appointments to Google Sheets every day?

Yes. Booksy has no Zapier or Make app. With Cotlet, your agent reads the day's appointments in your signed-in Booksy account and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Add today's Booksy appointments to my Google Sheet, one row each with time, client, service and barber."

As an API endpoint: Yes. Save the day's appointments read as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to fill the sheet.

## Run it yourself

A **Booksy API** and a **Booksy MCP server** you run on your own computer, in Python, on the session of your own Google Chrome. All 28 Booksy Biz tools we run in production at [Cotlet](https://cotlet.dev/integrations/booksy-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=intro): the calendar, open slots, time off, clients, services and staff, reviews, Message Blasts and Stats & Reports.

Booksy has no self-serve API for business owners and no official MCP server. This repo gives you both:

- **MCP server** for Claude Code, Claude Desktop, Cursor, Codex and any MCP client, over stdio or HTTP. [Setup](#mcp-server)
- **REST API** on `http://127.0.0.1:8787/api/v1/booksy`, with OpenAPI docs at `/docs`. [Setup](#rest-api-local-this-repo)
- **Python**: `call("list_appointments", {"from": "2026-10-27", "to": "2026-10-27"})`, plus 9 ready scripts in [`examples/`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/).

Free for your own use, your own business included ([license](#license)).

[![Booksy MCP server](https://img.shields.io/badge/Booksy%20MCP-28%20tools-6d4aef)](#all-28-tools)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-141318)](#requirements)
[![License: Elastic 2.0](https://img.shields.io/badge/license-Elastic%202.0-141318)](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/LICENSE)
[![MCP Badge](https://lobehub.com/badge/mcp/cotletdev-booksy-api-mcp-server)](https://lobehub.com/mcp/cotletdev-booksy-api-mcp-server)

Also on Odel: https://odel.app/modules/cotlet/booksy and mcpbeat: https://mcpbeat.com/mcp-servers/cotlet/booksy/

```bash
uv tool install booksy-api-mcp                  # or: pip install booksy-api-mcp
booksy-mcp connect                                 # reads your Booksy Biz session from Chrome
booksy-mcp call list_services
claude mcp add booksy -- uvx booksy-api-mcp mcp
```

## Contents

- [Questions from Booksy users](#questions-from-booksy-users)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install](#install)
- [Connect your Chrome](#connect-your-chrome)
- [MCP server](#mcp-server)
- [REST API](#rest-api-local-this-repo)
- [Python and the example scripts](#python-and-the-example-scripts)
- [All 28 tools](#all-28-tools)
- [Configuration](#configuration)
- [Security and your Booksy account](#security-and-your-booksy-account)
- [Errors](#errors)
- [Self-hosted or hosted](#self-hosted-or-hosted)
- [FAQ](#faq)
- [License](#license)

## Questions from Booksy users

**Does Booksy have an API or a Zapier app?**

Booksy's API is for partners only, and Booksy has no Zapier or Make app (checked 23 Nov 2026). With Cotlet you build your own endpoints in your signed-in Booksy Biz account and call them from Google Sheets, Zapier, Make or n8n.

**Is the Booksy app in ChatGPT for business owners?**

No. Booksy's ChatGPT app is for clients who want to book. Cotlet lets your own ChatGPT or Claude work in your Booksy Biz account for you.

**Can AI send my Booksy clients a confirmation every morning?**

Your AI lists tomorrow's appointments with phone numbers and drafts each confirmation. You send them, or your own endpoint hands them to your WhatsApp tool.

**Can AI tell me which Booksy Boost clients were really mine?**

Yes. It lists the month's Boost charges and marks the clients who visited you before, so you know which charges to dispute.

**Can AI find Booksy clients who stopped booking?**

Yes. It lists clients with no booking for the weeks you choose and drafts a message for each. Nothing goes out until you say yes.

**How do I export my Booksy client list without emailing support?**

Your AI reads your clients with phone numbers and visit history from the screens your login opens and saves them to a spreadsheet.

**Can I get a Booksy API key?**
Not from Booksy for your own account. With Cotlet you get your own API key that works with your Booksy account, for scripts, n8n, Make, Zapier or any HTTP client. This repo needs no key: it runs on your computer, on your own Booksy session.

**How do I connect Booksy to ChatGPT?**
Sign up at [cotlet.dev](https://cotlet.dev/signup?app=booksy&utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=faq-chatgpt), sign in to Booksy once in your Cloud Browser there, and add Cotlet to ChatGPT, following the steps in your account. Then ask ChatGPT about your Booksy like you would ask an assistant. ChatGPT needs a server on the internet, so this repo alone, running on your computer, does not connect to ChatGPT.

**Can ChatGPT manage my Booksy calendar?**
Yes, with Cotlet. It lists tomorrow's appointments and gaps, finds open slots, blocks time off and plans moves when a staff member is off. It shows you the plan before it changes anything.

**Can AI bring back Booksy clients who stopped booking?**
Yes, with Cotlet. It finds clients who have not been in for a while and have nothing booked, so you can send them a Message Blast or a personal note.

**Can I automate Booksy with Zapier, Make or n8n?**
We could not confirm a Booksy Zapier app. With Cotlet, n8n, Make and Zapier can read appointments and clients and send Message Blasts, for example to copy new bookings into a Google Sheet.

**Can I use it from my phone?**
Yes, with Cotlet: once it is set up, the ChatGPT and Claude apps on your phone can use Booksy for you.

**Do I need to be technical?**
For Cotlet, no: you sign in to Booksy and add Cotlet to ChatGPT or Claude, with step-by-step instructions in your account. This repo is for people who are fine with Python and a terminal.

**Is my Booksy account safe?**
Yes. Neither Cotlet nor this repo sees or stores your Booksy password. You sign in yourself, the way you always do, and the AI works on that signed-in session. Anything that reaches other people asks for your OK first: in Cotlet by default, here through your MCP client.

**Is it free?**
This repo is free, also in your own business. Cotlet is free for 7 days with no card, then one-time credit packs from $29, no subscription. [Pricing](https://cotlet.dev/pricing?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=faq-price).

**I manage Booksy for several accounts or clients. Does that work?**
Yes, with Cotlet. Each Booksy login gets its own connection. Write to [contact@cotlet.dev](mailto:contact@cotlet.dev) and tell us how many accounts you manage.

## How it works

```text
AI agent (MCP) / script (REST, Python) ──▶ booksy-mcp on your computer ──your Booksy session──▶ <country>.booksy.com
                                                   ▲
                         booksy-mcp connect ───────┘ reads it once from your Chrome (DevTools Protocol)
```

1. You sign in to Booksy Biz in your own Chrome at [booksy.com/pro](https://booksy.com/pro/en-us/onboarding/Login), the way you always do.
2. `booksy-mcp connect` attaches to that Chrome through the Chrome DevTools Protocol and reads your session. Booksy does not keep it in a cookie. The panel stores it in the localStorage of its `web-gateway.booksy.com` frame, so `connect` reads that storage, the booksy.com cookies and the panel's country, and saves them to `~/.config/booksy-api-mcp/session.json`, readable by your user only. It never sees or stores your password.
3. Every tool call is a request to the API the Booksy Biz web panel calls (`<country>.booksy.com/core/v2`, so `us.booksy.com` for a US business and `pl.booksy.com` for a Polish one), sent with [curl_cffi](https://github.com/lexiforest/curl_cffi), which copies Chrome's TLS fingerprint. No headless browser runs.

When Booksy signs you out, the server reads the session from Chrome again, if Chrome is open with remote debugging on.

## Requirements

- Python 3.11 or newer.
- Google Chrome 144 or newer, signed in to Booksy Biz. Any Chrome or Chromium works with a [debugging port](#option-b-a-chrome-with-a-debugging-port).
- macOS, Linux or Windows.
- A Booksy Biz owner account. Some reports, such as Staff Members, need Booksy Biz Pro. Booksy sends one-time Message Blasts on a paid plan only, not during the free trial.

## Install

From [PyPI](https://pypi.org/project/booksy-api-mcp/):

```bash
uv tool install booksy-api-mcp       # or: pipx install booksy-api-mcp, or: pip install booksy-api-mcp
booksy-mcp --version
```

MCP clients can also run it with no install: `uvx booksy-api-mcp mcp`.

From source:

```bash
git clone https://github.com/cotletdev/booksy-api-mcp-server.git
cd booksy-api-mcp-server
python3 -m venv .venv
. .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -e .
booksy-mcp --version
```

With [uv](https://docs.astral.sh/uv/): `uv venv && uv pip install -e .`, then `uv run booksy-mcp ...`.

Setting it up with an AI agent (Claude Code, Codex, Cursor)? Open it in this folder and ask it to set up the repo: [`AGENTS.md`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/AGENTS.md) tells it every step, and it asks you only for the steps in Chrome.

To update: `uv tool upgrade booksy-api-mcp` (or `pip install -U booksy-api-mcp`), from source `git pull && pip install -e .`. We copy every change of the hosted Booksy tools into this repo.

## Connect your Chrome

### Option A: your everyday Chrome (recommended)

1. Open `chrome://inspect/#remote-debugging` in Chrome and switch **remote debugging** on. Chrome then accepts DevTools connections from programs on this computer, and asks you before each one.
2. Make sure you are signed in to Booksy Biz at [booksy.com/pro](https://booksy.com/pro/en-us/onboarding/Login). Keep a tab of the panel open, because `connect` reads the session in it. With no Booksy tab open, it opens one in the background and closes it again.
3. Run:

   ```bash
   booksy-mcp connect
   ```

4. Chrome asks whether to allow the connection. Click **Allow**.

```text
Saved 41 Booksy cookies and 50 localStorage keys to /Users/you/.config/booksy-api-mcp/session.json
Signed in to Booksy as Maria Lopez (Studio Maria)
```

You can switch remote debugging off again afterwards. Leave it on if you want the server to pick up a new session by itself after Booksy signs you out.

`connect` looks for Chrome's `DevToolsActivePort` file in the default profile folder. For Chrome Beta, Canary or a custom profile folder, pass `--profile-dir "<folder>"`.

### Option B: a Chrome with a debugging port

Chrome does not open a debugging port on your default profile, so start a separate one, sign in to Booksy Biz there once, and connect to it:

```bash
# macOS
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9222 --user-data-dir="$HOME/.chrome-booksy"
# Linux
google-chrome --remote-debugging-port=9222 --user-data-dir="$HOME/.chrome-booksy"
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%USERPROFILE%\.chrome-booksy"

booksy-mcp connect --cdp http://127.0.0.1:9222
```

`--cdp` also takes a `ws://` DevTools URL, for example of a Chrome on another machine reached over an SSH tunnel.

There is no option to paste a cookie by hand, since Booksy has no session cookie. A server with no Chrome can use a `session.json` copied from a machine where `connect` ran.

Check the session at any time:

```bash
booksy-mcp status
```

## MCP server

The MCP server lists every tool with its input schema, a description written for agents, and hints. Read tools are marked read-only, and tools that reach clients (bookings, reschedules, cancellations, review replies, blasts) are marked so your client asks before running them.

### Claude Code

```bash
claude mcp add booksy -- uvx booksy-api-mcp mcp
# read only:
claude mcp add booksy -- uvx booksy-api-mcp mcp --read-only
```

### Claude Desktop

`~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "booksy": {
      "command": "uvx",
      "args": ["booksy-api-mcp", "mcp"]
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json`, the same block as Claude Desktop. A ready copy is in [`mcp.json`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/mcp.json).

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.booksy]
command = "uvx"
args = ["booksy-api-mcp", "mcp"]
```

### Over HTTP

`booksy-mcp serve` also serves MCP over streamable HTTP at `http://127.0.0.1:8787/mcp`, for clients that take a URL:

```bash
booksy-mcp serve
claude mcp add --transport http booksy http://127.0.0.1:8787/mcp
```

Then ask your agent things like:

> *What does tomorrow look like? List the appointments and any gaps longer than an hour.*
>
> *Tom is off on Friday. Move his bookings to whoever is free at about the same time, and show me the plan first.*
>
> *Compare last week's revenue per staff member with the week before.*
>
> *Which clients have not been in for 60 days and have nothing booked?*

## REST API (local, this repo)

```bash
booksy-mcp serve                   # http://127.0.0.1:8787, MCP at /mcp, docs at /docs
```

Each tool has its own route under `/api/v1/booksy`, the same paths as the hosted API at cotlet.dev, so code written against one works with the other. Path parts and the query string are arguments, and a JSON body adds the rest.

```bash
curl 'http://127.0.0.1:8787/api/v1/booksy/services'
curl 'http://127.0.0.1:8787/api/v1/booksy/appointments?from=2026-10-27&to=2026-10-31'
curl 'http://127.0.0.1:8787/api/v1/booksy/services/8307205/open-slots?date=2026-10-27'
curl -X POST http://127.0.0.1:8787/api/v1/booksy/staffs/882081/time-offs \
  -H 'Content-Type: application/json' \
  -d '{"start": "2026-11-02", "end": "2026-11-06", "reason": "vacation"}'
```

Any tool by name, body as its arguments:

```bash
curl -X POST http://127.0.0.1:8787/api/v1/booksy/tools/find_client -d '{"query": "nowak"}'
```

- `GET /api/v1/booksy/tools`: every tool with its route, input schema and an example answer.
- `GET /docs`: interactive OpenAPI docs, `GET /openapi.json` the schema, for n8n, Postman or a generated client.
- Answers are JSON. `list_clients` returns `next_cursor`; pass it back as `cursor` for the next page. Reviews and notifications take `page`.

The server listens on `127.0.0.1` only. To reach it from another device of yours, set a token, and every request then needs `Authorization: Bearer <token>`:

```bash
BOOKSY_MCP_TOKEN=$(openssl rand -hex 24) booksy-mcp serve --host 0.0.0.0
```

## Python and the example scripts

Straight from Python, no server needed:

```python
from booksy_api_mcp import call
from booksy_api_mcp.scripting import paginate, write_rows

services = call("list_services")["services"]
day = call("list_appointments", {"from": "2026-10-27", "to": "2026-10-27"})["appointments"]
clients = list(paginate("list_clients", {"not_visited_days": 60, "limit": 100}, "clients"))
write_rows(clients, "slipping-away.csv")
call("add_time_off", staff_id="882081", start="2026-11-02T13:00", end="2026-11-02T14:00", reason="Lunch")
```

Or one tool from the shell: `booksy-mcp call find_open_slots service_id=8307205 date=2026-10-27`, or with a JSON object. An ID stays text where the tool takes text.

Times are local to the business. A date-time without a zone is read in the business's time zone, and answers carry its offset.

Ready scripts in [`examples/`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/). Each prints JSON or a short list, takes `--out file.csv` or `--out file.json` where it makes sense, and `--help`:

| Script | What it does |
|---|---|
| [`tomorrows_appointments.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/tomorrows_appointments.py) | Tomorrow's appointments, one line each, and the open slots left for a service. `--date`, `--staff-id`. |
| [`reschedule_day.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/reschedule_day.py) | Moves one staff member's appointments on a day to colleagues free within an hour of the original time. Prints the plan; `--apply` moves them, asking each time. |
| [`block_time_off.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/block_time_off.py) | Adds whole days off or blocks hours on one day, or removes a time off. |
| [`export_clients.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/export_clients.py) | Clients to CSV or JSON: contact, note, visits, no-shows, revenue, last visit. `--search`, `--not-visited-days`. |
| [`lapsed_clients.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/lapsed_clients.py) | Clients not seen for N days, minus anyone booked in the next 30 days. |
| [`win_back_blast.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/win_back_blast.py) | One Message Blast to those lapsed clients, after it shows the reach and SMS cost and asks. |
| [`weekly_staff_report.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/weekly_staff_report.py) | Appointments and revenue per staff member, last week against the week before, big moves flagged. |
| [`unanswered_reviews.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/unanswered_reviews.py) | Reviews without a reply, lowest rating first; `--reply-to` posts a reply. |
| [`add_client.py`](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/examples/add_client.py) | Adds a client card with no invitation, or a note to an existing one. |

```bash
python examples/tomorrows_appointments.py --open-slots-for 8307205
python examples/reschedule_day.py --staff-id 882081 --date 2026-10-27
python examples/export_clients.py --not-visited-days 60 --out slipping-away.csv
```

On a schedule, cron on your own computer works while it is on: `0 19 * * * cd ~/booksy-api-mcp-server && .venv/bin/python examples/tomorrows_appointments.py`.

## All 28 tools

IDs come from the list tools: `service_id` from `list_services`, `staff_id` from `list_staff`, `client_id` from `list_clients` or `find_client`, `appointment_id` from `list_appointments`. `booksy-mcp tools` prints this list, `booksy-mcp tools --json` adds the input schemas.

### Calendar

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_appointments` | read | `GET /appointments` | Appointments in a date range with client, service, staff, time and status. |
| `get_appointment` | read | `GET /appointments/{appointment_id}` | One appointment: services, staff, times, price, client and notes. |
| `find_open_slots` | read | `GET /services/{service_id}/open-slots` | Free start times for a service on one day, from working hours, bookings, blocks and time off. |
| `create_appointment` | write | `POST /clients/{client_id}/appointments` | Book a client for one or more services at a start time; Booksy checks the slots first. |
| `reschedule_appointment` | write | `POST /appointments/{appointment_id}/reschedule` | Change an appointment: a new start time, another staff member, or other services. |
| `cancel_appointment` | write | `POST /appointments/{appointment_id}/cancel` | Cancel an appointment and free its time in the calendar. |

### Time off

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_time_off` | read | `GET /time-offs` | Staff time off and blocked hours in a date range. |
| `add_time_off` | write | `POST /staffs/{staff_id}/time-offs` | Block a staff member's calendar so no one can book it: whole days off or a few hours. |
| `remove_time_off` | write | `DELETE /staffs/{staff_id}/time-offs/{time_off_id}` | Remove time off or a blocked period so the time can be booked again. |

### Clients

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_clients` | read | `GET /clients` | Clients with contact details, visit counts and last visit, plus Booksy's client groups. |
| `find_client` | read | `GET /clients/search` | Client cards matching a name, email or phone. |
| `get_client` | read | `GET /clients/{client_id}` | One client card: contact details, private note, counts and visit history. |
| `add_client` | write | `POST /clients` | Add a client card to your client list. Needs a phone or an email. |
| `update_client` | write | `PATCH /clients/{client_id}` | Change a client card's name, phone, email, birthday or private note. |
| `add_client_note` | write | `POST /clients/{client_id}/notes` | Add a dated line to a client's private note, keeping what is there. |
| `delete_client` | write | `DELETE /clients/{client_id}` | Remove a client card from your client list. |

### Business setup

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_services` | read | `GET /services` | Your service menu with category, variants, duration, price and the staff who offer each. |
| `list_staff` | read | `GET /staff` | Staff members with their working hours for a week and the services they offer. |
| `get_business_hours` | read | `GET /business-hours` | Weekly opening hours, time zone and booking lead times of the business. |
| `get_business_profile` | read | `GET /business` | Your business's name, address, contact, opening hours, booking policy, rating and plan status. |
| `get_settings` | read | `GET /settings` | Text message allowance and usage, client message channels and your notification settings. |
| `list_notifications` | read | `GET /notifications` | Notifications from the panel's bell: new bookings, changes, cancellations, reviews. |

### Reviews

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_reviews` | read | `GET /reviews` | Client reviews of your business with rating, text, services, staff and your reply. |
| `reply_to_review` | write | `PUT /reviews/{review_id}/reply` | Post or change your public reply to a client's review. |

### Message Blasts

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_message_blasts` | read | `GET /message-blasts` | Message Blast templates (automated and one-time) and the blasts scheduled to go out. |
| `estimate_message_blast` | read | `GET /message-blasts/estimate` | Count who a Message Blast would reach and its SMS cost, without sending it. |
| `send_message_blast` | write | `POST /message-blasts` | Send one message to chosen clients by email, SMS or push notification. |

### Stats & Reports

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `get_report` | read | `GET /reports/{category}` | Numbers from Stats & Reports for a day, week, month or year, as JSON. |

Writes run Booksy's own dry run first, and send the client no notice unless you pass `notify_client`. New clients get no invitation. `send_message_blast` refuses an empty client list, because Booksy reads an empty list as every client.

Never built, on purpose: your Booksy sign-in, email, password and account deletion, and anything that moves money (subscription, payments, payouts, billing). Every request passes a guard that refuses those Booksy paths.

## Configuration

| Variable | Default | What it does |
|---|---|---|
| `BOOKSY_MCP_HOME` | `~/.config/booksy-api-mcp` | Folder of `session.json`. |
| `BOOKSY_PROXY` | | Proxy for every request to Booksy, e.g. `http://user:pass@host:port`. |
| `BOOKSY_MCP_READ_ONLY` | | `1` hides and refuses every tool that changes Booksy (same as `--read-only`). |
| `BOOKSY_MCP_TOKEN` | | Bearer token required by `serve`; needed to listen beyond `127.0.0.1`. |
| `BOOKSY_MCP_HOST`, `BOOKSY_MCP_PORT` | `127.0.0.1`, `8787` | Address of `serve`. |

## Security and your Booksy account

- **Your password never reaches this code.** Only the session the panel already keeps is read, and only that of booksy.com.
- **The session file is yours.** `session.json` is created with mode 0600 and holds your Booksy access token. Anyone who has it can act as you in Booksy Biz, so keep it out of git and shared folders.
- **Local by default.** `serve` binds to `127.0.0.1` and refuses another address without `BOOKSY_MCP_TOKEN`.
- **booksy.com only.** Requests and redirects outside booksy.com are refused.
- **Read-only mode.** `--read-only` or `BOOKSY_MCP_READ_ONLY=1` exposes the 17 read tools only.
- **Actions reach real people.** A booking, a move with `notify_client`, a cancellation, a review reply and a blast reach your clients. MCP clients ask before running them; a script does not, so try it on a test client of your own first.
- **Do not spam.** Blasts to people who did not agree break Booksy's rules and the law in many countries. You are responsible for what runs in your account.

## Errors

The REST API answers `{"error": "<code>", "message": "..."}`. The MCP server returns the same code and message as a tool error.

| Status | Code | What to do |
|---|---|---|
| 401 | `auth_required`, `auth_expired` | No session, or Booksy signed you out. Sign in to Booksy Biz in Chrome and run `booksy-mcp connect`. |
| 403 | `app_permission_denied` | Your Booksy plan or role cannot do this, e.g. a Pro report on Booksy Biz Lite. |
| 403 | `scope_denied` | The server runs read-only, or the request would change your Booksy account itself. |
| 403 | `target_blocked` | Booksy refused the request or showed a bot check. Open the panel in Chrome once, then retry. |
| 409 | `captcha_required` | Booksy asks for a CAPTCHA. Solve it in Chrome. |
| 422 | `invalid_input` | An argument is missing or wrong; the message names it. |
| 429 | `rate_limited` | Booksy is limiting the account. Wait a few minutes. |
| 502 | `target_error` | Booksy answered with an error, or changed its panel. `git pull` for the latest tools, or [open an issue](https://github.com/cotletdev/booksy-api-mcp-server/issues). |

## Self-hosted or hosted

| | This repo | [Cotlet, hosted](https://cotlet.dev/integrations/booksy-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=compare) |
|---|---|---|
| Tools | the same 28 | the same 28 |
| Runs | on your computer, while it is on | in the cloud, 24/7 |
| Booksy session | your Chrome, saved in a local file | your own Cloud Browser in the EU, profile encrypted with AES-256-GCM |
| When Booksy changes its panel | `git pull` once we have fixed it | fixed for you, every tool tested daily |
| Approvals | your MCP client asks per call | bookings, reschedules, replies and blasts wait for your OK, switchable per tool |
| Works with | MCP clients on your machine, local scripts | Claude.ai and ChatGPT connectors, n8n, Make, Zapier, any HTTP client through your own endpoints (Custom API) |
| Who may use it | you and your own business | you, teams, businesses, agencies |
| Price | free | free 7-day trial, no card; then one-time packs from $29 for 5,000 credits |

On the hosted version a successful call uses 10 credits for most tools, failed calls are free, and the Cloud Browser uses 50 credits a day while it has an app enabled for agents. [Full pricing](https://cotlet.dev/pricing).

## FAQ

**Is there a Booksy MCP server for Claude, ChatGPT or Cursor?**
Yes, this one runs on your machine: `booksy-mcp mcp` for Claude Code, Claude Desktop, Cursor and Codex. ChatGPT and Claude.ai connectors need a public HTTPS URL, which the [hosted Booksy MCP server](https://cotlet.dev/integrations/booksy-api-mcp-server) gives you.

**Is there a Booksy Zapier app?**
We could not confirm one. Owners who want bookings elsewhere forward Booksy confirmation emails to a Zapier email parser. That copies new bookings one way and cannot change anything in Booksy.

**Can I export my Booksy clients to CSV?**
Yes: `python examples/export_clients.py --out clients.csv`. Every client card with contact details, note, visits, no-shows, revenue and last visit, across all pages.

**Can it find free slots and book for me?**
`find_open_slots` gives the free starts for a service on a day, per staff member, each checked with Booksy's own dry run. `create_appointment` books one of them for a client, and the client hears about it only with `notify_client`.

**Can it send Message Blasts?**
Yes, `send_message_blast` by email, SMS or push, on a paid Booksy plan. Run `estimate_message_blast` first for the reach and the SMS cost. In the EU only clients who gave marketing consent get it.

**Does it work outside the US?**
Yes. Booksy runs a separate API per country, and the server picks it from your session: `us.booksy.com`, `pl.booksy.com`, `es.booksy.com` and so on.

**Why does it need my Chrome?**
To read your Booksy session without your password. Chrome is used once per sign-in, not for each call.

**What happens when Booksy signs me out?**
Calls fail with `auth_expired`. With Chrome remote debugging on, the server reads the new session on the next call (click Allow when Chrome asks). Otherwise run `booksy-mcp connect` again.

**Can it run on a VPS or in Docker?**
Technically yes, with a `session.json` copied from your computer. Booksy then sees your session from a datacenter IP, which looks less like you. For an always-on setup the hosted version keeps your session in your own Cloud Browser on a fixed IP.

**Will my Booksy account get banned?**
Requests carry Chrome's fingerprint and go out one at a time, as you would click. Nobody can promise a platform never acts. Keep to your normal use and do not blast people who did not agree.

**Can I use it for my salon or for my clients?**
For your own salon, yes, free. You may not offer it to others as a hosted or managed service. For client work, use [Cotlet](https://cotlet.dev?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=faq-clients) or write to [contact@cotlet.dev](mailto:contact@cotlet.dev).

**Is it open source?**
The source is public under the Elastic License 2.0: free to use and change, also in your own business, but not to resell as a hosted service.

**A tool broke or I need another one.**
[Open an issue](https://github.com/cotletdev/booksy-api-mcp-server/issues) with the tool name and the error message.

## License

[Elastic License 2.0](https://github.com/cotletdev/booksy-api-mcp-server/blob/main/LICENSE). In short:

- **Allowed:** using it for yourself and in your own business, free. Changing the code and sharing it under the same license.
- **Not allowed:** offering it to others as a hosted or managed service, removing the license notices, getting around its limits.

---

<p>
  <a href="https://cotlet.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.svg">
      <img src="https://raw.githubusercontent.com/cotletdev/booksy-api-mcp-server/main/assets/logo.svg" alt="Cotlet" width="120">
    </picture>
  </a>
</p>

Maintained by [Cotlet](https://cotlet.dev?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=footer) ([@cotletdev](https://x.com/cotletdev)). Booksy is a trademark of its owner. This project is unofficial and not affiliated with, endorsed or sponsored by Booksy.
