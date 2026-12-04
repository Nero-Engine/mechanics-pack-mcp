# Mechanics Pack

[![Mechanics Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/mechanics-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/mechanics-pack)

Free tools a UK garage or mobile mechanic's AI assistant uses on the job: MOT due dates, fees, retests and appeals, labour time estimates, parts plus labour quotes with VAT, ULEZ and Clean Air Zone checks by postcode, consumer rights for repairs and mobile jobs, and fault triage from warning lights and symptoms.

**Endpoint:** `https://mechanics-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://mechanics-pack.nerolabs.workers.dev/docs
**Privacy:** https://mechanics-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Mechanics Pack can do. Lists Mechanics Pack's tools, jobs and labour hours, MOT classes and fees, zones covered, warning signs known, default rates and what it deliberately does not do. |
| `mot_rules` | MOT due date, fee, retest and appeal rules. Works out when a vehicle's MOT is due from its first registration date (first MOT at 3 years in Great Britain, 4 in Northern Ireland) or its current expiry date, the earliest test date that keeps the same renewal date (one month minus a day before), whether... |
| `labour_time_estimate` | Labour time estimate for common jobs. Indicative labour hours for common UK car and van jobs (services, brakes, clutch, timing belt, suspension, bearings, exhaust, cooling, electrics, air con, diagnostics, tyres), adjusted for vehicle size, mobile work and corrosion, with a low to high range, t... |
| `repair_quote` | Parts plus labour repair quote. Prices a repair: labour hours for the jobs (same jobs as labour_time_estimate) at the business's labour rate, each part at its trade cost plus markup, waste disposal for oil, coolant and tyres, call out, consumables, margin and VAT on parts and labour, with... |
| `clean_air_zone_check` | ULEZ and Clean Air Zone check. Says whether a car, van or motorcycle likely meets the London ULEZ, English Clean Air Zone and Scottish Low Emission Zone standards (Euro 4 petrol, Euro 6 diesel, Euro 3 motorcycles) from its euro_standard, or its fuel and first registration date, and what ... |
| `consumer_rights_check` | Consumer rights for repairs and mobile jobs. Explains in plain words what UK consumer law says for a repair problem, what the garage can and cannot do, and what to say to the customer. |
| `fault_triage` | Fault triage from warning lights and symptoms. Takes warning lights and symptoms in plain words ("red oil light", "grinding when braking", "clunk over bumps", "white smoke", "won't start, just clicks") and returns how urgent each is (stop_now, garage_today, book_soon) and the overall urgency, what to ch... |
| `waste_carrier_check` | Live check of the Environment Agency waste carrier register. Searches the Environment Agency public register of waste carriers, brokers and dealers (England) live, by registration number (for example CBDU123456) or business name with an optional postcode. |
| `trade_profile` | Check the garage's business details. Checks the garage or mechanic's own details (Nero Trade Profile v1: trading name, Companies House number, trade body or scheme and number such as IMI or The Motor Ombudsman, postcode, contact, Nero Work services) and returns them cleaned, with a stable `ner... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **quote-a-repair**: Turn a customer's car problem into a priced repair quote for a UK garage or mobile mechanic: triage the symptoms, pick the jobs, estimate labour, add the parts at trade cost plus markup, price it with VAT, and write the quote with what the customer must agree to. Use when a mechanic says "quote this job", pastes a customer message about a fault, or lists jobs and parts.
- **mot-and-compliance-check**: Check a customer's vehicle paperwork for a UK garage: when the MOT is due and the earliest date to test, the maximum fee, whether the car meets ULEZ, Clean Air Zone or Scottish Low Emission Zone rules where the customer drives, and what the customer can do if they dispute an MOT result or a bill. Use when a mechanic or customer asks "when is the MOT due", "is it ULEZ compliant", or "can they appeal this".

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http mechanics-pack https://mechanics-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"mechanics-pack": { "type": "streamableHttp", "url": "https://mechanics-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/mechanics-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "mechanics-pack": { "type": "http", "url": "https://mechanics-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "When is the MOT due on a car first registered on 14 March 2023, and what is the most I can charge?"
- "Quote front discs and pads on a Ford Focus: discs 48 pounds, pads 22 pounds trade, 65 pounds an hour, VAT registered."
- "Is a 2014 diesel van ULEZ compliant, and what would it pay in the Birmingham Clean Air Zone?"

## Good to know

- Built for UK garages and mobile mechanics. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Labour hours are indicative for a typical medium car, not a maker's labour time, and prices use your own parts costs. Every default rate is labelled in the answer; pass your own.
- UK rules (MOT, ULEZ and Clean Air Zones, Consumer Rights Act 2015, Consumer Contracts Regulations 2013) are summarised in our own words from GOV.UK, DVSA and the law, with the source named in every answer. Not legal advice.
- Postcodes are placed in their council area with postcodes.io (Office for National Statistics, Open Government Licence).

## Privacy

What is kept, what is never kept, and how to get data deleted: https://mechanics-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
