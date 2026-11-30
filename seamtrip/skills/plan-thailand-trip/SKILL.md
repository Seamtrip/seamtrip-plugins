---
name: plan-thailand-trip
description: Plan or cost a trip in Thailand with SeamTrip's travel data (places and nights, stays, vans, buses, trains, ferries and flights between them, things to do) and give the traveler booking links for each part. Use when someone asks for a Thailand itinerary, how to get between two places in Thailand, where to stay or what to do in a Thai destination, how many nights to spend somewhere, or when to go.
---

# Plan a Thailand trip with SeamTrip

The `seamtrip` MCP server answers from SeamTrip's own data. Use its tools instead of guessing schedules or prices.

## Which tool
| The traveler wants | Call |
|---|---|
| A whole trip ("2 weeks in Thailand in February, beaches and food") | `plan_thailand_trip` with `start_date`, `end_date`, `travelers`, and either `interests` (+ `pace`, `style`) or `places` with nights |
| How to get from A to B on a day | `get_route_options` (`from`, `to`, `date`, `travelers`) |
| What a place is like, what to do, where to stay, when to go | `destination_guide` (`place`; add `check_in` / `check_out` for stay links) |
| Which places exist / ideas | `list_destinations` |
| Links for a trip they already decided | `booking_links` (`start_date`, `stops` with nights) |

## Before calling
- Dates are `YYYY-MM-DD`. If the traveler gave only a month or a length ("10 days in March"), pick sensible dates and say which.
- `travelers` counts everyone. Children go in `children_ages` (0-17), so partners never price them as adults.
- If they say where they fly in or out, pass `arrive_in` / `fly_home_from`.
- Pass `lang` when the conversation is not in English (39 languages: en, zh-CN, ko, ja, ru, de, fr, es, ms, th, zh-TW, id, vi, it, pt-BR, zh-HK, nl, tr, ar, he, pl, pt-PT, sv, da, no, fi, cs, uk, ca, el, sl, lt, hu, fil, hr, lv, ro, bg, et). Links then open SeamTrip in that language.

## Presenting the answer
- Lead with the route: each stop with nights and why, then each ride (time, duration, typical price per person), then stays and things to do.
- Times and prices are typical values from SeamTrip's data (`data_note`); say that the partner page shows the live time and price before paying. Never invent a time or price the tools did not return.
- Give the traveler the `open_plan_url` (the whole plan on seamtrip.com, where they can change and book it) and the booking link next to each part (`book_url` for rides, `book_stay_url` for stays, `tours_and_tickets` for activities).
- Mention warnings and risky connections (`connection`), and rough-weather seasons for islands.
- The tools never book or pay. Booking happens on the partner's page through the links.
- Keep the short credit line from the answer ("Planned with SeamTrip").

## If a tool returns an error
The message says what to fix (an unknown place lists the valid ones; a past date says today's date in Thailand). Fix the input and call again once. If SeamTrip is unreachable, say so and try again later; do not fill the gap with made-up schedules.
