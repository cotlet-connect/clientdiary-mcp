# Client Diary API integration and MCP server: connect Client Diary to ChatGPT, Claude and any AI agent

**Client Diary API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Client Diary account.** Client Diary has no official MCP server and no ChatGPT or Claude app, and we found no public API for owners; its docs show a Zapier add-on and the vendor says AI is planned through 2026 (checked 28 Nov 2026). Cotlet.dev connects your own signed-in Client Diary account to any AI agent, so you ask in plain words and the AI helps you win back clients who stopped booking, fill cancelled slots from the waitlist, check deposits, list unused gift vouchers and compare weekly sales.

## What you can ask

> List clients whose last visit was more than 10 weeks ago and who have no future booking, with the last service and the date, and draft a win back message for each. Send nothing yet.

> List next week's bookings with the deposit status and the clients who skipped a visit before, so I can ask them to pay first.

> A client cancelled Friday at 11. Who is on the waitlist for that service and day? Draft a message to the first two. Send nothing yet.

> Give me tomorrow's clients with the time, the service, the notes on the client card and any form not yet filled in.

> Give me last week's sales by service, by staff member and by payment type, compared with the week before.

## What owners of hair, beauty, makeup and tattoo studios and bridal artists who run their diary in Client Diary ask their AI to do in Client Diary

From owners of hair, beauty, makeup and tattoo studios and bridal artists who run their diary in Client Diary' posts on Reddit, forums, review sites and the Client Diary help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Clients who have not been back | "List clients whose last visit was more than 10 weeks ago and who have no future booking, with the last service and the date, and draft a win back message for each. Send nothing yet." | Weekly |
| Deposits and no shows | "List next week's bookings with the deposit status and the clients who skipped a visit before, so I can ask them to pay first." | When you ask |
| Who is on the waitlist when a slot opens | "A client cancelled Friday at 11. Who is on the waitlist for that service and day? Draft a message to the first two. Send nothing yet." | When you ask |
| Daily clients list for tomorrow | "Give me tomorrow's clients with the time, the service, the notes on the client card and any form not yet filled in." | Daily |
| Weekly numbers in one answer | "Give me last week's sales by service, by staff member and by payment type, compared with the week before." | Weekly |
| Gift vouchers sold and not used | "List gift vouchers sold in the last 12 months with the balance left and the expiry date, and draft a reminder for balances above 50 dollars." | Monthly |
| Stock prices and counts in bulk | "Compare my stock list with the supplier price sheet I paste and list the products whose cost or count is different. Change nothing." | Your own endpoint, called from a sheet or n8n |
| Weekly roster check | "Show next week's roster per staff member and flag days when more bookings are booked than people on shift." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Client Diary API

Client Diary documents no public REST API for owners; the only API key in its docs links your account to Zapier, and Zapier has one trigger for new or updated clients (checked 28 Nov 2026). With Cotlet.dev you build your own Client Diary API: show your AI agent a job once in your signed-in Client Diary account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/clientdiary

Endpoints you can build in a few minutes (none of them exists until you build it):

- `lapsed-clients`: Clients with no visit for N weeks and no future booking
- `deposit-status`: Next week's bookings with the deposit status and earlier no shows
- `voucher-balances`: Sold vouchers with the balance left and the expiry date
- `weekly-sales`: Sales by service, staff member and payment type for a week
- `win-back-drafts`: Prepare a win back message for one client after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/lapsed-clients`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Client Diary tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"clientdiary":{"command":"uvx","args":["clientdiary-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t clientdiary-mcp .
docker run -i --rm -e COTLET_API_KEY clientdiary-mcp
```

Tools: `clientdiary_guide`, `clientdiary_status`, `clientdiary_open`, `clientdiary_read`, `clientdiary_click`, `clientdiary_type`, `clientdiary_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install clientdiary-mcp        # or run it once: uvx clientdiary-mcp connect
clientdiary-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 clientdiary_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 clientdiary_agent.py status    # is Client Diary ready in your Cotlet.dev account
python3 clientdiary_agent.py guide     # Client Diary screens and sign-in link
python3 clientdiary_agent.py read      # open Client Diary, read the page, close the browser
python3 clientdiary_agent.py tools     # list Cotlet.dev tools
python3 clientdiary_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Client Diary

These are real jobs Client Diary users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Client Diary account.

### Clients and win-backs

#### Can ChatGPT or Claude find the clients who have not been back in Client Diary and write a win-back message for each?

Yes. Client Diary's Marketing area has automated win-back and reminders. With Cotlet, an automation checks weekly in the cloud for clients with no visit in 10 weeks and no future booking, and sends each a message about their last service. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List clients whose last visit was more than 10 weeks ago with no future booking, with last service and date, and draft a win back message for each. Send nothing."

As an API endpoint: Yes. Save the lapsed-client list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it in Slack or email.

#### Can ChatGPT or Claude give me tomorrow's clients in Client Diary with their notes and any form not yet filled in?

Yes. Client Diary has a Daily clients report and client forms. With Cotlet, ChatGPT or Claude reads tomorrow's clients in your signed-in account and lists the time, service, the notes on the client card and any form not yet filled in.

Ask your agent: "Give me tomorrow's Client Diary clients with the time, the service, the notes on the client card and any form not yet filled in."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every morning at 7 from n8n, Make or Zapier to get it by email.

#### Can ChatGPT or Claude take bookings in Client Diary for me?

Yes. With Cotlet, your agent reads the diary in your signed-in Client Diary account, finds free slots, books the client in and sends the confirmation. It does not take card payments. Nothing is booked or sent until you say yes. After that it handles approved bookings itself.

Ask your agent: "Find the next three free slots on Thursday for a bridal trial in Client Diary and prepare the booking for Mia K. Do not save it."

### Deposits and waitlist

#### Can ChatGPT or Claude show me next week's Client Diary bookings with deposit status and clients who skipped a visit before?

Yes. Client Diary takes deposits through Online booking, Payments. With Cotlet, your agent reads next week's bookings in your signed-in account, lists the deposit status of each and flags clients who skipped a visit before, so you can ask them to pay first. It only reads.

Ask your agent: "List next week's Client Diary bookings with the deposit status and the clients who skipped a visit before, so I can ask them to pay first."

As an API endpoint: Yes. Save the deposit list as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get it by email.

#### A client cancelled in Client Diary. Who is on the waitlist for that service and day, and can AI message them?

Yes. Client Diary has a Waitlist in the Calendar. With Cotlet, your agent reads who is on it for that service and day, lists them in order and drafts a message to the first two. Nothing is sent until you say yes.

Ask your agent: "A client cancelled Friday at 11. Who is on the Client Diary waitlist for that service and day? Draft a message to the first two. Send nothing."

As an API endpoint: Yes. Save the waitlist read as an endpoint in Cotlet and call it from n8n, Make or Zapier whenever a booking is cancelled.

### Reports, vouchers and stock

#### Can ChatGPT or Claude give me last week's Client Diary sales by service, staff and payment type in one answer?

Yes. Client Diary's Overall summary report shows takings and sales breakdowns for a period. With Cotlet, your agent reads it for last week and the week before and gives you sales by service, staff member and payment type side by side. Nothing changes in Client Diary.

Ask your agent: "Give me last week's Client Diary sales by service, by staff member and by payment type, compared with the week before."

As an API endpoint: Yes. Save the weekly sales read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it in email or a sheet.

#### Can ChatGPT or Claude list the gift vouchers I sold in Client Diary that have not been used and remind the holders?

Yes. Client Diary sells online gift vouchers. With Cotlet, your agent reads the vouchers sold in the last 12 months in your signed-in account with the balance left and the expiry date, and drafts a reminder for balances above an amount you choose. Nothing is sent until you say yes.

Ask your agent: "List Client Diary gift vouchers sold in the last 12 months with the balance left and expiry date, and draft a reminder for balances above 50 dollars."

As an API endpoint: Yes. Save the voucher list as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier to fill a Google Sheet.

#### Can ChatGPT or Claude compare my Client Diary stock with my supplier price sheet and update prices and counts in bulk?

Yes. Client Diary has Products, Edit stock in bulk. With Cotlet, your agent compares your stock list in your signed-in account with the price sheet you paste and lists the products whose cost or count differs. It changes them only after you say yes. Nothing changes until you say yes.

Ask your agent: "Compare my Client Diary stock list with the supplier price sheet I paste and list the products whose cost or count is different. Change nothing."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it from n8n, Make or a script each time a new supplier sheet arrives.

### Team and rosters

#### Can ChatGPT or Claude check next week's roster in Client Diary against the bookings?

Yes. Client Diary has weekly team rosters under Team, Rosters. With Cotlet, your agent reads next week's roster for each staff member and the bookings, and flags the days when more bookings are booked than people on shift. It only reads.

Ask your agent: "Show next week's Client Diary roster per staff member and flag days when more bookings are booked than people on shift."

As an API endpoint: Yes. Save the roster check as an endpoint in Cotlet and call it every Thursday from n8n, Make or Zapier to get it by email.

## Questions from Client Diary users

**Does Client Diary have an API?**

Client Diary documents no public REST API for owners; the only API key in its docs links your account to Zapier, and Zapier has one trigger for new or updated clients (checked 28 Nov 2026). With Cotlet.dev you build your own Client Diary API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/clientdiary

**How do I connect Client Diary to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Client Diary once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Client Diary API key.

**Is there a way to use Claude with Client Diary?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Client Diary account.

**Is there a Client Diary MCP server?**

Client Diary has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Client Diary account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Client Diary have an MCP server or an API I can use for my salon?**

Client Diary has no official MCP server and we found no public API for owners, only a Zapier add-on (checked 28 Nov 2026). Cotlet.dev works in your Client Diary account in a browser, with no key.

**Can ChatGPT or Claude take bookings in Client Diary for me?**

They can read the diary, find free slots and prepare a booking or a message. Anything that reaches a client waits for your approval, and payments stay blocked.

## Find it on

- [Client Diary on Cotlet.dev](https://cotlet.dev/integrations/mcp/clientdiary?utm_source=github&utm_medium=readme&utm_campaign=clientdiary&utm_content=find)
- [PyPI package clientdiary-mcp](https://pypi.org/project/clientdiary-mcp/)
- [Odel](https://odel.app/modules/cotlet/clientdiary)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/clientdiary/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/clientdiary?utm_source=github&utm_medium=readme&utm_campaign=clientdiary

Start free: https://cotlet.dev/signup?app=clientdiary&utm_source=github&utm_medium=readme&utm_campaign=clientdiary
