# SeamTrip for Claude

Plan a whole Thailand trip door to door inside Claude: which places and how many nights, where to stay, every van, bus,
train, ferry and flight between them with times and typical prices, things to do, and a booking link for each part.
The data comes from [SeamTrip](https://seamtrip.com); each answer also links to the plan on seamtrip.com, where it can be
changed and booked part by part with SeamTrip's partners.

## Use it

**Claude Code (plugin)**

```
/plugin marketplace add Seamtrip/seamtrip-plugins
/plugin install seamtrip-thailand@seamtrip-plugins
```

**Claude, Claude Desktop, other MCP clients (connector)**

Add a custom connector with this URL (no sign-in):

```
https://mcp.seamtrip.com/mcp
```

Claude Code without the plugin: `claude mcp add --transport http seamtrip https://mcp.seamtrip.com/mcp`

Then ask, for example: "Plan 12 days in Thailand from 10 February for two, beaches and food", "How do I get from
Bangkok to Koh Tao on 4 March?", "Where should we stay in Chiang Mai?".

## Tools

| Tool | What it does |
|---|---|
| `plan_thailand_trip` | A whole trip: places and nights (suggested from interests, or the ones you give), stay areas, every ride with times and typical prices, booking links, the plan on seamtrip.com |
| `get_route_options` | Every way between two places on a date, door to door, best value first, with a booking link per option |
| `destination_guide` | One place: what to do (hours, entry fees, tips), where to stay, when to go, tour and stay links |
| `list_destinations` | The places SeamTrip covers, with region, typical nights and best time to go |
| `booking_links` | Partner links for a trip whose stops and nights are already decided |

All tools are read-only. They never book, pay, or sign in, and they need no account. Answers come in any of
SeamTrip's 39 languages (`lang`).

## How it works

- Times and prices come only from SeamTrip's travel data. They are typical values; the partner page shows the live
  time, seats and price before anything is paid.
- SeamTrip does not sell travel. Each part is booked with the partner that sells it (12Go for transport, Trip.com for
  stays, Viator, GetYourGuide and Klook for tours). SeamTrip may earn a commission from the partner at no extra cost.

## Privacy

- **What is sent:** only what a tool needs to answer: dates, places, number of travelers, children's ages, language,
  currency. No name, email, account, payment details, chat history or files.
- **What is kept:** no profile and no trip. The caller's network address is used to limit how many requests one
  address can make per minute. Our own logs record which tool ran, the calling app's name (for example
  "claude-code"), success and duration, without the tool's inputs. Our hosting provider (Cloudflare) keeps standard
  request logs, which can include the network address, for a few days.
- **Shared with others:** nothing is sent to partners by the server. When the traveler opens a booking link, the partner
  receives what is in that link (route, dates, party size, SeamTrip's partner id).
- **Retention:** request logs are deleted automatically after a few days; nothing else is stored.
- **Full policy and contact:** [seamtrip.com/privacy](https://seamtrip.com/privacy) · [seamtrip.com/contact](https://seamtrip.com/contact)

## Support

[seamtrip.com/contact](https://seamtrip.com/contact)

## License

The plugin files in this repository are MIT licensed (LICENSE). SeamTrip's data and the MCP service are not part of
this license; their use is covered by [seamtrip.com/terms](https://seamtrip.com/terms).
