# Home Internet Speed Test Log Analyzer

Source: https://prompts.chat/prompts/cmxft2xtk0005jw085nmwx7z6_home-internet-speed-test-log-analyzer (prompts.chat, CC0-1.0, author: f)

---
name: home-internet-speed-test-log-analyzer
description: Analyzes a home internet speed test log against the contract: wired vs Wi-Fi medians, tests below the minimum speed, peak-hour drops, latency, packet loss and outages, with a verdict (provider problem, home Wi-Fi problem or within plan) and evidence for a complaint. Stdlib Python.
---

# Home Internet Speed Test Log Analyzer

Use this skill when someone at home (or a small office) feels their internet is slower than what they pay
for and wants a fair answer: "is it the provider, my Wi-Fi, or just the evening rush - and do I have enough
evidence to ask for a fix, a discount or to leave the contract?"

The script `scripts/speedlog.py` (Python 3.8+, stdlib only) reads a CSV of speed tests, the plan's advertised
and minimum speeds, and an optional outage log. It reports medians and percentiles per connection type,
the share of tests below the contract minimum, peak vs off-peak speeds, time-of-day and worst days, latency
and packet loss, outage minutes, findings `S01`-`S09` and a plain verdict.

## Inputs

- **Speed tests (CSV)**: one row per test with `timestamp, download, upload, ping` and ideally `jitter`,
  `packet_loss`, `connection` (Ethernet / Wi-Fi), `device`, `server`. Exports from speed test apps, router
  logs or a hand-kept spreadsheet all work; common column names and `;` separators with decimal commas are
  recognized (see `references/testing-method.md`). Use `--unit kbps|bps` if speeds are not in Mbit/s.
- **Plan (JSON)**: advertised download/upload and, if the contract states them, minimum and normally
  available speeds and the peak hours (see `examples/plan.json`). The numbers come from the contract or the
  provider's product information sheet, not from the ad.
- **Outages (CSV, optional)**: `start, end, provider_fault, note`; mark outages that were not the
  provider's fault (power cut, own router unplugged) with `provider_fault = no` so they are listed but not
  counted.

Ask the user for their contract's speed figures and at least a week of tests. If they only tested on Wi-Fi,
the first step is wired tests (finding `S08`).

## Workflow

1. **Check the method** with `references/testing-method.md`: tests with a cable to the router, nothing else
   downloading, several times a day (morning, afternoon, evening) for 7-14 days, same server.
2. **Run the report**:
   `python3 scripts/speedlog.py speedtests.csv --plan plan.json --outages outages.csv`
3. **Read the verdict and the wired row first.** Only wired results say something about the line; Wi-Fi
   results mix in walls, distance, interference and old devices.
4. **Separate the causes**:
   - wired below the minimum (`S01`/`S02`), peak-hour drop (`S03`), outages (`S06`): provider side;
   - Wi-Fi far below wired (`S04`): home network - router placement, 5 GHz band, mesh, cables;
   - high latency or packet loss (`S05`): can be either; check with a cable and another device.
5. **Fix what is yours first** if `S04` appears (`references/home-network-and-complaint-guide.md`), then
   test again.
6. **Prepare the complaint** with `templates/provider-complaint-letter.md`: the plan figures, the period,
   the number of tests, the wired medians, the share below minimum, peak-hour numbers and outage minutes.
   Export the daily table with `--format csv` as an attachment.
7. **Tell the user what to expect**: providers usually ask for a line check or a technician visit first;
   rights to a price reduction or cancellation depend on the country and contract, and some regulators
   require their own official measurement tool.

## Commands

```bash
python3 scripts/speedlog.py speedtests.csv --plan plan.json                        # report
python3 scripts/speedlog.py speedtests.csv --plan plan.json --outages outages.csv  # with outages
python3 scripts/speedlog.py speedtests.csv --plan plan.json --from 2026-12-01 --to 2026-12-07
python3 scripts/speedlog.py speedtests.csv --plan plan.json --format md            # for a letter or note
python3 scripts/speedlog.py speedtests.csv --plan plan.json --format csv > daily.csv
python3 scripts/speedlog.py speedtests.csv --plan plan.json --format json
python3 scripts/speedlog.py --self-test
```

Exit codes: `0` nothing that matches `--fail-on`, `1` a match (default `provider`: the verdict is "likely
provider problem"; `any`: any finding; `never`), `2` usage or input error (missing file or column,
unreadable plan, empty date range).

## Finding codes

| Code | Severity | Meaning |
|---|---|---|
| S01 | HIGH | wired median download below the contract minimum |
| S02 | MEDIUM | 20% or more of wired tests below the minimum (median itself is fine) |
| S03 | MEDIUM | download drops 30% or more at peak hours (at least 3 peak tests) |
| S04 | INFO | Wi-Fi median under 60% of wired: home network is part of the problem |
| S05 | LOW / MEDIUM | high latency (median over 40 ms or p90 over 100 ms) or packet loss |
| S06 | MEDIUM / HIGH | outages of 2 h or more in total, or one of 1 h or more (HIGH from 8 h) |
| S07 | MEDIUM | wired median upload below the contract minimum |
| S08 | LOW / MEDIUM | too little evidence: no wired tests, fewer than 10, or under 7 days |
| S09 | LOW | tests that returned 0/0 Mbit/s (counted as failed, not as speed) |

## How the script decides

- **Reference connection** is wired when there are wired tests, otherwise the first type found; peak,
  time-of-day and worst-day tables use it.
- **Medians and percentiles** exclude failed 0/0 tests, which are reported separately (`S09`).
- **Peak hours** come from the plan (`peak_hours`, default 19-23 h; windows across midnight like `[22, 2]`
  work).
- **Verdict**: likely provider problem if `S01`, `S02` or `S06` (or `S03` together with `S07`); likely home
  network problem if `S04` without those; "not enough evidence" without wired tests; otherwise within plan
  (with a note when there are few tests).
- Rows that cannot be read are skipped with a warning that names the line.

## Rules

- Never call the provider at fault from Wi-Fi-only tests; say what wired testing would show.
- Report the numbers as printed; do not round a 33% share up to "most of the time".
- Not legal advice: rights to compensation, price cuts or cancellation differ by country and contract; point
  to the regulator or consumer center where relevant.
- Keep the customer number, address and router passwords out of anything shared publicly.
- Be fair to the provider in the letter: facts, dates and numbers, a clear request and a deadline.

## Files

- `scripts/speedlog.py` - CSV/plan/outage parsing, statistics, findings, verdict, text/Markdown/JSON/CSV,
  self-test.
- `references/testing-method.md` - how to test so the results count, and accepted CSV formats.
- `references/home-network-and-complaint-guide.md` - home Wi-Fi fixes, then how to raise it with the provider.
- `templates/provider-complaint-letter.md` - complaint letter with an evidence summary.
- `examples/speedtests.csv`, `examples/plan.json`, `examples/outages.csv` - two fictional weeks with a fine
  daytime line, an evening congestion drop, slower bedroom Wi-Fi, a failed test and three outages (one not
  the provider's fault).

FILE:references/testing-method.md
# Testing so the results count

## The method

1. **Use a cable.** Connect one computer to the router with an Ethernet cable (Cat 5e or better) for the
   tests that judge the line. Use Wi-Fi tests only to judge the home network.
2. **Keep the line quiet.** Pause downloads, backups, streaming and game updates on all devices; close other
   browser tabs. A busy household can halve a test result on its own.
3. **Test at different times.** At least three times a day - morning, afternoon and evening (the peak,
   usually 19-23 h) - for 7 to 14 days. One bad evening proves little; two weeks of evenings do.
4. **Keep the setup the same.** Same computer, same server (or the provider's recommended one), same app.
   Note anything unusual (router restart, building power cut) in the outage log.
5. **Use the official tool if there is one.** Some regulators run a measurement app whose results count as
   formal evidence (for example a broadband measurement tool with a fixed protocol of several measurements
   over several days). Check what applies where you live; the analysis here helps you see whether it is worth
   doing.
6. **Check the router's own status page** for sync speed and line errors on DSL/cable/fiber; take a
   screenshot without passwords.

## Reading the numbers

- **Download / upload** in Mbit/s (megabits per second). 1 MB/s (megabyte) = 8 Mbit/s.
- **Ping / latency** in ms: under 20 ms is very good, 20-40 ms fine, over 100 ms noticeable in calls and games.
- **Jitter**: variation in latency; high jitter makes video calls choppy.
- **Packet loss**: any repeated loss above 1% is worth reporting.
- **Advertised vs minimum vs normally available**: contracts often promise "up to" the advertised speed and
  state lower minimum and normally available speeds. The minimum is the line you can hold them to.

## Accepted CSV formats

Column names are case-insensitive; these aliases are recognized:

| Field | Accepted names |
|---|---|
| timestamp | timestamp, time, date, datetime, tested_at |
| download | download, download_mbps, down, "download (mbit/s)", dl |
| upload | upload, upload_mbps, up, "upload (mbit/s)", ul |
| ping | ping, ping_ms, latency, "idle latency (ms)" |
| jitter (optional) | jitter, jitter_ms |
| packet_loss (optional) | packet_loss, "packet loss", loss, packet_loss_pct |
| connection (optional) | connection, connection_type, type, network, interface |

Separators `,`, `;` or tab; decimal comma accepted. Timestamps like `2026-12-01 21:05`, `2026-12-01T21:05:00`,
`01.12.2026 21:05` or `01/12/2026 21:05` (dates written with slashes are read day-first).
Speeds in kbit/s or bit/s: add `--unit kbps` or `--unit bps`.

Outage log columns: `start, end, provider_fault (yes / no / unknown), note`.

FILE:references/home-network-and-complaint-guide.md
# Home network first, then the provider

## If Wi-Fi is much slower than wired (finding S04)

Work through these in order and test again after each step (wired and Wi-Fi in the same room):

1. **Router placement**: central, high, in the open - not in a cabinet, behind the TV or next to the fuse box.
2. **5 GHz / 6 GHz band** for devices near the router; 2.4 GHz only for range. Give the bands separate names
   for a while to test.
3. **Channel**: let the router pick automatically, or choose a less crowded one if neighbors' networks pile
   up on the same channel.
4. **Distance and walls**: concrete, floor heating and mirrors block signal. Use a mesh system or a wired
   access point for far rooms; a powerline adapter is a fallback.
5. **Old devices**: an old laptop or phone may only support older Wi-Fi standards and slow speeds.
6. **Router firmware** up to date; restart once, but repeated restarts are a sign of a fault worth reporting.
7. **Rented router**: if it is the provider's, ask for a replacement when it is several years old.

## Raising it with the provider

1. **Collect the evidence**: the report (`--format md`), the daily table (`--format csv`), screenshots of the
   router status page, the outage log and the contract's speed figures.
2. **Contact support in writing** (chat transcript or email) with the key numbers: period, number of wired
   tests, wired median, share below the minimum, peak-hour median, outage minutes. Ask for a line check.
3. **Write down the ticket number**, the date and the agent's answer. If a technician comes, note the visit
   and test again afterwards.
4. **Make a clear request with a deadline**: fix the line, a price reduction for the affected months, or a
   switch to a plan the line can actually deliver.
5. **Escalate** if nothing happens within the deadline: the provider's formal complaints process, then the
   telecom regulator or a consumer center. Some countries allow a price reduction or cancellation when
   measured speeds stay well below the contract; others only allow it after an official measurement. Check
   your local rules before threatening anything.

## What not to do

- Don't stop paying the bill on your own; it can lead to a debt collector and a blocked line.
- Don't send Wi-Fi-only numbers as proof of a line fault.
- Don't share router passwords or remote access with anyone who contacts you claiming to be the provider;
  call the provider back on the official number.

FILE:templates/provider-complaint-letter.md
Subject: Internet speed below contract - customer number {{customer number}} - request for {{fix / price reduction}}

Dear {{provider}} customer service,

I have a {{plan name}} contract at {{address, or "the address on my account"}} since {{contract start}}. The
contract states {{advertised}} Mbit/s download, a minimum of {{minimum download}} Mbit/s download and
{{minimum upload}} Mbit/s upload{{, normally available {{normally available}} Mbit/s}}.

From {{period start}} to {{period end}} I measured the connection {{number}} times with a computer connected to
the router by cable, with no other devices using the line, at different times of the day:

- Median download (wired): {{wired median}} Mbit/s ({{percent of advertised}}% of the advertised speed).
- {{share}}% of wired tests ({{count}}) were below the contract minimum of {{minimum}} Mbit/s.
- In the evening ({{peak hours}}) the median was {{peak median}} Mbit/s, compared with {{off-peak median}} Mbit/s
  at other times.
- {{Packet loss in N tests, up to X% / latency figures, if relevant}}.
- Outages: {{count}}, {{minutes}} minutes in total, longest {{longest}} minutes on {{date}}.

The measurements are attached ({{daily.csv}}, {{report}}, {{router status screenshots}}). {{I have already
checked my home network: the results above are from a cable connection.}}

Please {{check and repair the line / tell me the cause}} and confirm in writing by {{date, about 14 days}}.
{{I also ask for a price reduction for the months in which the contracted minimum was not reached / the
option to change to a suitable plan or end the contract without a fee.}}

Ticket or reference numbers so far: {{numbers, dates}}.

Kind regards,
{{name}}
{{phone or email}}

FILE:examples/speedtests.csv
timestamp,download_mbps,upload_mbps,ping_ms,jitter_ms,packet_loss_pct,connection,device,server
2026-11-24 08:09,239.5,39.5,11,2.8,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-24 13:34,235.9,39.1,14,2.3,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-24 19:10,90.5,20.2,53,19.1,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-24 21:10,128.1,31.6,29,8.3,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-24 22:02,66.0,24.8,36,10.0,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-25 08:09,243.9,38.1,12,1.8,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-25 13:39,233.8,36.6,10,1.3,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-25 19:45,87.5,22.1,26,16.6,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-25 21:14,89.9,29.2,43,12.0,1.2,Ethernet,desktop-office,CityNet Frankfurt
2026-11-25 22:05,66.5,24.5,47,22.3,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-26 08:07,243.3,36.8,12,1.4,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-26 13:31,237.5,37.3,10,2.2,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-26 19:48,104.6,24.9,30,24.1,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-26 21:12,106.6,27.1,45,7.5,2.5,Ethernet,desktop-office,CityNet Frankfurt
2026-11-26 22:29,85.6,24.6,32,10.3,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-27 08:09,221.4,40.3,10,1.3,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-27 13:31,223.7,38.1,12,1.7,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-27 19:44,95.0,29.7,51,14.7,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-27 21:13,92.2,26.0,39,16.5,1.2,Ethernet,desktop-office,CityNet Frankfurt
2026-11-27 22:15,56.9,29.8,59,17.6,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-28 08:06,241.1,37.7,12,1.8,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-28 13:38,232.8,40.7,13,1.4,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-28 19:16,93.5,26.9,48,15.2,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-28 21:10,104.8,26.0,27,8.0,1.2,Ethernet,desktop-office,CityNet Frankfurt
2026-11-28 22:40,55.5,23.2,42,14.2,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-29 08:13,239.5,36.2,10,1.9,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-29 13:35,238.2,38.8,13,2.3,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-29 19:40,119.9,28.5,25,8.1,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-29 21:18,95.2,24.3,46,15.1,0.8,Ethernet,desktop-office,CityNet Frankfurt
2026-11-29 22:07,66.3,20.4,37,13.2,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-30 08:10,245.8,38.5,12,2.1,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-30 13:35,242.9,38.7,11,0.9,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-11-30 19:19,110.7,22.7,43,10.0,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-11-30 21:18,94.6,30.7,46,6.1,0.8,Ethernet,desktop-office,CityNet Frankfurt
2026-11-30 22:15,73.2,27.7,57,12.7,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-01 08:09,231.4,39.3,13,1.0,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-01 13:32,228.8,36.2,11,2.4,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-01 19:50,103.8,27.8,39,22.4,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-01 21:14,96.3,24.5,27,8.8,2.5,Ethernet,desktop-office,CityNet Frankfurt
2026-12-01 22:16,74.4,29.4,18,10.0,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-02 08:10,242.9,37.6,12,2.1,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-02 13:33,226.6,38.0,10,1.4,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-02 19:31,95.1,21.1,21,16.4,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-02 21:13,114.6,24.6,37,17.1,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-02 21:40,0,0,0,,100,Ethernet,desktop-office,CityNet Frankfurt
2026-12-02 22:48,75.0,23.3,54,23.4,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-03 08:07,230.0,40.5,12,0.8,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-03 13:37,227.0,39.8,12,1.2,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-03 19:02,96.8,25.3,22,6.7,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-03 21:19,139.0,32.7,45,12.5,0.8,Ethernet,desktop-office,CityNet Frankfurt
2026-12-03 22:46,65.7,24.2,60,17.4,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-04 08:13,236.3,38.3,10,1.4,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-04 13:34,218.2,40.6,10,2.1,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-04 19:05,108.1,27.6,46,14.3,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-04 21:14,126.3,26.0,41,12.7,2.5,Ethernet,desktop-office,CityNet Frankfurt
2026-12-04 22:50,80.7,20.2,42,5.8,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-05 08:06,241.6,37.4,12,1.7,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-05 13:34,232.9,40.0,13,1.4,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-05 19:19,119.6,26.9,20,23.8,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-05 21:13,112.7,28.3,37,6.2,2.5,Ethernet,desktop-office,CityNet Frankfurt
2026-12-05 22:08,92.8,19.3,56,11.0,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-06 08:13,225.9,39.1,10,1.3,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-06 13:30,230.9,38.7,12,2.3,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-06 19:26,93.5,19.0,40,10.2,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-06 21:15,95.5,26.8,31,9.5,0.4,Ethernet,desktop-office,CityNet Frankfurt
2026-12-06 22:13,85.1,19.6,45,23.9,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-07 08:09,235.4,40.5,11,1.0,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-07 13:36,244.6,37.9,11,2.8,0.0,Ethernet,desktop-office,CityNet Frankfurt
2026-12-07 19:23,102.5,20.2,32,8.8,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt
2026-12-07 21:11,122.3,29.2,25,8.2,1.2,Ethernet,desktop-office,CityNet Frankfurt
2026-12-07 22:38,76.4,23.7,33,21.1,0.0,Wi-Fi,laptop-bedroom,CityNet Frankfurt

FILE:examples/plan.json
{
  "name": "FiberHome 250 (fictional example plan)",
  "provider": "Example Fiber GmbH (fictional)",
  "advertised_download": 250,
  "advertised_upload": 40,
  "normally_available_download": 200,
  "minimum_download": 150,
  "minimum_upload": 20,
  "peak_hours": [
    19,
    23
  ],
  "contract_start": "2025-03-01",
  "monthly_price_eur": 44.99,
  "customer_number": "[your customer number]"
}

FILE:examples/outages.csv
start,end,provider_fault,note
2026-11-28 20:15,2026-11-28 21:50,yes,"no internet, router online light red; provider status page showed a regional fault"
2026-12-02 21:30,2026-12-02 22:10,unknown,"connection dropped repeatedly, router restarted twice"
2026-12-06 07:40,2026-12-06 08:05,no,no internet after a power cut in the building (not the provider)

FILE:scripts/speedlog.py
#!/usr/bin/env python3
"""speedlog.py - analyze a home internet speed test log against the contracted plan.

Reads a CSV of speed tests (from a speed test app's export, a router log, or tests written down by hand),
a plan file with the advertised and minimum speeds from the contract, and optionally an outage log. Prints
medians and percentiles per connection type (wired vs Wi-Fi), the share of tests below the plan's minimum,
peak-hour vs off-peak speeds, the worst days, latency and packet loss, outage time, findings S01-S09 and a
plain verdict: likely provider problem, likely home network problem, within plan, or not enough evidence.
Python 3.8+, stdlib only.

Usage:
  speedlog.py speedtests.csv --plan plan.json
  speedlog.py speedtests.csv --plan plan.json --outages outages.csv --format md
  speedlog.py speedtests.csv --plan plan.json --from 2026-11-24 --to 2026-12-07 --format json | csv
  speedlog.py speedtests.csv --plan plan.json --fail-on provider|any|never
  speedlog.py --self-test
CSV columns (case-insensitive, aliases accepted): timestamp, download, upload, ping, [jitter], [packet_loss],
[connection], [device], [server]. Speeds in Mbit/s unless --unit kbps or bps is given.
Exit codes: 0 ok, 1 findings matching --fail-on (default provider: verdict says likely provider problem),
2 usage or input error.
"""
import argparse, csv, io, json, statistics, sys
from collections import OrderedDict, defaultdict
from datetime import datetime, date, timedelta

ALIASES = {
    "timestamp": ["timestamp", "time", "date", "datetime", "date_time", "tested_at", "test date"],
    "download": ["download", "download_mbps", "down", "download (mbit/s)", "download mbps", "dl"],
    "upload": ["upload", "upload_mbps", "up", "upload (mbit/s)", "upload mbps", "ul"],
    "ping": ["ping", "ping_ms", "latency", "latency_ms", "idle latency (ms)", "ping (ms)"],
    "jitter": ["jitter", "jitter_ms", "jitter (ms)"],
    "packet_loss": ["packet_loss", "packet loss", "loss", "packet_loss_pct", "packet loss (%)"],
    "connection": ["connection", "connection_type", "type", "network", "interface"],
    "device": ["device", "client", "computer"],
    "server": ["server", "server name", "server_name"],
}
SEV = {"HIGH": 0, "MEDIUM": 1, "LOW": 2, "INFO": 3}


class InputError(Exception):
    pass


def norm_conn(v):
    v = (v or "").strip().lower()
    if v in ("ethernet", "wired", "lan", "cable", "eth"): return "wired"
    if v.startswith(("wi-fi", "wifi", "wlan", "wireless")): return "wifi"
    if v in ("mobile", "cellular", "4g", "5g", "lte"): return "mobile"
    return "unknown" if not v else v


def parse_ts(s):
    s = (s or "").strip().replace("Z", "")
    for fmt in ("%Y-%m-%d %H:%M:%S", "%Y-%m-%d %H:%M", "%Y-%m-%dT%H:%M:%S", "%Y-%m-%dT%H:%M", "%d.%m.%Y %H:%M", "%d/%m/%Y %H:%M", "%m/%d/%Y %H:%M"):
        try:
            return datetime.strptime(s[:19] if "T" in s else s, fmt)
        except ValueError:
            continue
    try:
        d = datetime.fromisoformat(s)
        return d.replace(tzinfo=None)
    except ValueError:
        return None


def fnum(v):
    v = (v or "").strip().replace(",", ".").rstrip("%")
    if not v: return None
    try:
        return float(v)
    except ValueError:
        return None


def load_tests(path, unit="mbps", warnings=None):
    warnings = warnings if warnings is not None else []
    try:
        f = open(path, encoding="utf-8-sig", newline="")
    except FileNotFoundError:
        raise InputError("file not found: %s" % path)
    with f:
        sample = f.read(4096); f.seek(0)
        try:
            dialect = csv.Sniffer().sniff(sample, delimiters=",;\t")
        except csv.Error:
            dialect = csv.excel
        rd = csv.DictReader(f, dialect=dialect)
        if not rd.fieldnames:
            raise InputError("%s is empty" % path)
        cols = {}
        low = {c.strip().lower(): c for c in rd.fieldnames}
        for key, names in ALIASES.items():
            for n in names:
                if n in low: cols[key] = low[n]; break
        missing = [k for k in ("timestamp", "download", "upload", "ping") if k not in cols]
        if missing:
            raise InputError("%s is missing column(s) %s; found %s" % (path, ", ".join(missing), ", ".join(rd.fieldnames)))
        div = {"mbps": 1.0, "kbps": 1000.0, "bps": 1e6}[unit]
        tests = []
        for i, r in enumerate(rd, start=2):
            ts = parse_ts(r.get(cols["timestamp"]))
            dl, ul, ping = fnum(r.get(cols["download"])), fnum(r.get(cols["upload"])), fnum(r.get(cols["ping"]))
            if ts is None or dl is None or ul is None or ping is None:
                warnings.append("line %d skipped: unreadable timestamp or speed (%s)" % (i, ", ".join("%s=%r" % (k, r.get(cols[k])) for k in ("timestamp", "download", "upload", "ping"))))
                continue
            if dl == 0 and ul == 0:
                warnings.append("line %d: 0/0 Mbit/s test counted as a failed test, not as a speed" % i)
            tests.append({"ts": ts, "download": dl / div, "upload": ul / div, "ping": ping,
                          "jitter": fnum(r.get(cols["jitter"])) if "jitter" in cols else None,
                          "loss": fnum(r.get(cols["packet_loss"])) if "packet_loss" in cols else None,
                          "connection": norm_conn(r.get(cols["connection"])) if "connection" in cols else "unknown",
                          "device": (r.get(cols["device"]) or "").strip() if "device" in cols else "",
                          "line": i})
    if not tests:
        raise InputError("no usable speed tests in %s" % path)
    tests.sort(key=lambda t: t["ts"])
    return tests


def load_plan(path):
    try:
        p = json.load(open(path, encoding="utf-8"))
    except FileNotFoundError:
        raise InputError("plan file not found: %s" % path)
    except json.JSONDecodeError as e:
        raise InputError("plan file is not valid JSON: %s" % e)
    need = ["advertised_download", "advertised_upload"]
    if not isinstance(p, dict) or any(not isinstance(p.get(k), (int, float)) for k in need):
        raise InputError("plan needs numbers for %s" % ", ".join(need))
    p.setdefault("minimum_download", None); p.setdefault("minimum_upload", None)
    p.setdefault("normally_available_download", None)
    p.setdefault("peak_hours", [19, 23])
    return p


def load_outages(path):
    try:
        f = open(path, encoding="utf-8-sig", newline="")
    except FileNotFoundError:
        raise InputError("outage file not found: %s" % path)
    out = []
    with f:
        for i, r in enumerate(csv.DictReader(f), start=2):
            r = {(k or "").strip().lower(): (v or "").strip() for k, v in r.items()}
            s, e = parse_ts(r.get("start")), parse_ts(r.get("end"))
            if not s or not e or e <= s:
                raise InputError("outage line %d needs start < end (got %r, %r)" % (i, r.get("start"), r.get("end")))
            pf = (r.get("provider_fault") or "unknown").lower()
            out.append({"start": s, "end": e, "minutes": round((e - s).total_seconds() / 60), "note": r.get("note", ""),
                        "provider_fault": "no" if pf in ("no", "n", "false", "0") else ("yes" if pf in ("yes", "y", "true", "1") else "unknown")})
    return out


def pct(xs, q):
    xs = sorted(xs)
    if not xs: return None
    k = (len(xs) - 1) * q
    lo, hi = int(k), min(int(k) + 1, len(xs) - 1)
    return round(xs[lo] + (xs[hi] - xs[lo]) * (k - lo), 1)


def stats(ts, plan):
    ok = [t for t in ts if not (t["download"] == 0 and t["upload"] == 0)]
    d, u, p = [t["download"] for t in ok], [t["upload"] for t in ok], [t["ping"] for t in ok]
    res = {"tests": len(ts), "failed_tests": len(ts) - len(ok)}
    if not ok: return res
    res.update({"download_median": round(statistics.median(d), 1), "download_p10": pct(d, 0.10), "download_p90": pct(d, 0.90),
                "upload_median": round(statistics.median(u), 1), "upload_p10": pct(u, 0.10),
                "ping_median": round(statistics.median(p), 1), "ping_p90": pct(p, 0.90),
                "download_pct_of_advertised": round(100 * statistics.median(d) / plan["advertised_download"], 1)})
    if plan.get("minimum_download"):
        res["below_min_download"] = sum(1 for x in d if x < plan["minimum_download"])
        res["below_min_download_pct"] = round(100 * res["below_min_download"] / len(d), 1)
    if plan.get("minimum_upload"):
        res["below_min_upload"] = sum(1 for x in u if x < plan["minimum_upload"])
        res["below_min_upload_pct"] = round(100 * res["below_min_upload"] / len(u), 1)
    j = [t["jitter"] for t in ok if t["jitter"] is not None]; l = [t["loss"] for t in ok if t["loss"] is not None]
    if j: res["jitter_median"] = round(statistics.median(j), 1)
    if l: res["loss_max"] = max(l); res["tests_with_loss"] = sum(1 for x in l if x > 0)
    return res


def in_peak(t, plan):
    a, b = plan["peak_hours"]
    return a <= t["ts"].hour < b if a < b else (t["ts"].hour >= a or t["ts"].hour < b)


def analyze(tests, plan, outages=None, start=None, end=None):
    if start: tests = [t for t in tests if t["ts"].date() >= start]
    if end: tests = [t for t in tests if t["ts"].date() <= end]
    if not tests:
        raise InputError("no tests in the selected date range")
    by_conn = OrderedDict()
    for c in ("wired", "wifi", "mobile", "unknown"):
        xs = [t for t in tests if t["connection"] == c]
        if xs: by_conn[c] = stats(xs, plan)
    for c in sorted({t["connection"] for t in tests} - set(by_conn)):
        by_conn[c] = stats([t for t in tests if t["connection"] == c], plan)
    ref_name = "wired" if "wired" in by_conn else next(iter(by_conn))
    ref = [t for t in tests if t["connection"] == ref_name]
    peak = [t for t in ref if in_peak(t, plan)]; off = [t for t in ref if not in_peak(t, plan)]
    hours = OrderedDict()
    for a, b, label in ((0, 6, "00-06"), (6, 12, "06-12"), (12, 18, "12-18"), (18, 24, "18-24")):
        xs = [t["download"] for t in ref if a <= t["ts"].hour < b and t["download"] > 0]
        if xs: hours[label] = {"tests": len(xs), "download_median": round(statistics.median(xs), 1)}
    days = defaultdict(list)
    for t in ref:
        if t["download"] > 0: days[t["ts"].date()].append(t["download"])
    worst = sorted(({"date": d.isoformat(), "tests": len(v), "download_median": round(statistics.median(v), 1)} for d, v in days.items()), key=lambda r: (r["download_median"], r["date"]))[:5]
    outs = outages or []
    if start: outs = [o for o in outs if o["end"].date() >= start]
    if end: outs = [o for o in outs if o["start"].date() <= end]
    counted = [o for o in outs if o.get("provider_fault", "unknown") != "no"]  # outages marked provider_fault=no (power cut, own router) are listed but not counted
    out_summary = {"count": len(counted), "total_minutes": sum(o["minutes"] for o in counted), "excluded": len(outs) - len(counted),
                   "longest_minutes": max((o["minutes"] for o in counted), default=0),
                   "list": [{"start": o["start"].strftime("%Y-%m-%d %H:%M"), "minutes": o["minutes"], "provider_fault": o.get("provider_fault", "unknown"), "note": o["note"]} for o in outs]}
    r = {"period": {"from": tests[0]["ts"].strftime("%Y-%m-%d %H:%M"), "to": tests[-1]["ts"].strftime("%Y-%m-%d %H:%M"),
                    "days": (tests[-1]["ts"].date() - tests[0]["ts"].date()).days + 1, "tests": len(tests)},
         "plan": {k: plan.get(k) for k in ("name", "advertised_download", "advertised_upload", "minimum_download", "minimum_upload", "normally_available_download", "peak_hours")},
         "by_connection": by_conn, "reference_connection": ref_name,
         "peak_vs_offpeak": {"peak_tests": len(peak), "offpeak_tests": len(off),
                             "peak_download_median": round(statistics.median([t["download"] for t in peak if t["download"] > 0]), 1) if any(t["download"] > 0 for t in peak) else None,
                             "offpeak_download_median": round(statistics.median([t["download"] for t in off if t["download"] > 0]), 1) if any(t["download"] > 0 for t in off) else None},
         "by_hour": hours, "worst_days": worst, "outages": out_summary}
    pv = r["peak_vs_offpeak"]
    pv["peak_drop_pct"] = round(100 * (1 - pv["peak_download_median"] / pv["offpeak_download_median"]), 1) if pv["peak_download_median"] and pv["offpeak_download_median"] else None
    r["findings"] = findings(r, plan)
    r["verdict"] = verdict(r, plan)
    return r


def findings(r, plan):
    F = []
    add = lambda c, s, m: F.append({"code": c, "severity": s, "message": m})
    bc = r["by_connection"]; w = bc.get("wired"); wf = bc.get("wifi")
    mind, minu = plan.get("minimum_download"), plan.get("minimum_upload")
    if w and w.get("download_median") is not None and mind and w["download_median"] < mind:
        add("S01", "HIGH", "wired median download %.1f Mbit/s is below the contract minimum of %s Mbit/s (%d of %d wired tests below)" % (w["download_median"], fmt(mind), w["below_min_download"], w["tests"] - w["failed_tests"]))
    elif w and mind and w.get("below_min_download_pct", 0) >= 20:
        add("S02", "MEDIUM", "%.1f%% of wired tests (%d) are below the contract minimum of %s Mbit/s" % (w["below_min_download_pct"], w["below_min_download"], fmt(mind)))
    if w and minu and w.get("upload_median") is not None and w["upload_median"] < minu:
        add("S07", "MEDIUM", "wired median upload %.1f Mbit/s is below the contract minimum of %s Mbit/s" % (w["upload_median"], fmt(minu)))
    pv = r["peak_vs_offpeak"]
    if pv["peak_drop_pct"] is not None and pv["peak_drop_pct"] >= 30 and pv["peak_tests"] >= 3:
        add("S03", "MEDIUM", "%s download drops %.1f%% at peak hours %d-%d h (median %.1f vs %.1f Mbit/s off-peak): typical of network congestion at the provider" % (r["reference_connection"], pv["peak_drop_pct"], plan["peak_hours"][0], plan["peak_hours"][1], pv["peak_download_median"], pv["offpeak_download_median"]))
    if w and wf and w.get("download_median") and wf.get("download_median") and wf["download_median"] < 0.6 * w["download_median"]:
        add("S04", "INFO", "Wi-Fi median %.1f Mbit/s is %.0f%% of wired %.1f Mbit/s: part of the slowness is the home Wi-Fi, not the line" % (wf["download_median"], 100 * wf["download_median"] / w["download_median"], w["download_median"]))
    ref = bc[r["reference_connection"]]
    if ref.get("ping_median") is not None and (ref["ping_median"] > 40 or (ref.get("ping_p90") or 0) > 100):
        add("S05", "LOW", "%s latency is high (median %.1f ms, p90 %.1f ms); video calls and games may suffer" % (r["reference_connection"], ref["ping_median"], ref["ping_p90"]))
    if ref.get("tests_with_loss"):
        add("S05", "MEDIUM" if ref["loss_max"] >= 2 else "LOW", "packet loss in %d %s tests (max %.1f%%)" % (ref["tests_with_loss"], r["reference_connection"], ref["loss_max"]))
    o = r["outages"]
    if o["count"] and (o["total_minutes"] >= 120 or o["longest_minutes"] >= 60):
        add("S06", "HIGH" if o["total_minutes"] >= 480 else "MEDIUM", "%d outages, %d minutes in total (longest %d min)" % (o["count"], o["total_minutes"], o["longest_minutes"]))
    failed = sum(v["failed_tests"] for v in bc.values())
    if failed:
        add("S09", "LOW", "%d test(s) returned 0/0 Mbit/s (connection down during the test)" % failed)
    if not w:
        add("S08", "MEDIUM", "no wired tests: Wi-Fi results cannot prove a line problem; run tests with a cable to the router")
    elif w["tests"] < 10 or r["period"]["days"] < 7:
        add("S08", "LOW", "only %d wired tests over %d days: providers and regulators usually expect several days of measurements" % (w["tests"], r["period"]["days"]))
    F.sort(key=lambda f: (SEV[f["severity"]], f["code"]))
    return F


def verdict(r, plan):
    codes = {f["code"] for f in r["findings"]}
    if "wired" not in r["by_connection"]:
        return "not enough evidence: test with a cable to the router first"
    if codes & {"S01", "S02", "S06"} or ("S03" in codes and "S07" in codes):
        return "likely provider problem: wired tests fall short of the contract; collect the evidence and contact the provider"
    if "S04" in codes:
        return "likely home network problem: the line is fine on a cable but Wi-Fi is much slower; improve the Wi-Fi setup first"
    if "S08" in codes:
        return "within plan so far, but more wired tests are needed for a firm conclusion"
    return "within plan: wired speeds meet the contract minimum"


def fmt(v):
    return "n/a" if v is None else (str(int(v)) if float(v).is_integer() else str(v))


def table(head, rows, md):
    if md:
        return ["| " + " | ".join(head) + " |", "|" + "---|" * len(head)] + ["| " + " | ".join(str(c) for c in row) + " |" for row in rows]
    w = [max(len(str(c)) for c in col) for col in zip(head, *rows)]
    return ["  ".join(str(c).ljust(w[i]) for i, c in enumerate(row)).rstrip() for row in [head] + rows]


def render(r, md=False):
    p, pl = r["period"], r["plan"]; L = []
    h = (lambda s: "## " + s) if md else (lambda s: s + "\n" + "-" * len(s))
    L.append(("# " if md else "") + "Internet speed log: %s" % (pl.get("name") or "plan"))
    L.append("")
    L.append("%s%d tests from %s to %s (%d days); plan %s/%s Mbit/s advertised, minimum %s/%s Mbit/s" % ("- " if md else "", p["tests"], p["from"], p["to"], p["days"], fmt(pl["advertised_download"]), fmt(pl["advertised_upload"]), fmt(pl["minimum_download"]), fmt(pl["minimum_upload"])))
    L.append("%sVerdict: %s" % ("- " if md else "", r["verdict"]))
    L += ["", h("By connection")]
    rows = []
    for c, s in r["by_connection"].items():
        rows.append([c, s["tests"], fmt(s.get("download_median")), fmt(s.get("download_p10")), fmt(s.get("upload_median")), fmt(s.get("ping_median")),
                     "%s (%s%%)" % (s.get("below_min_download", "n/a"), fmt(s.get("below_min_download_pct"))), fmt(s.get("download_pct_of_advertised"))])
    L += table(["connection", "tests", "down med", "down p10", "up med", "ping med", "below min", "% of advertised"], rows, md)
    pv = r["peak_vs_offpeak"]
    L += ["", h("Peak vs off-peak (%s, peak %d-%d h)" % (r["reference_connection"], pl["peak_hours"][0], pl["peak_hours"][1]))]
    L += table(["", "tests", "download median"], [["peak", pv["peak_tests"], fmt(pv["peak_download_median"])], ["off-peak", pv["offpeak_tests"], fmt(pv["offpeak_download_median"])]], md)
    L.append("%sdrop at peak: %s%%" % ("- " if md else "", fmt(pv["peak_drop_pct"])))
    L += ["", h("By time of day (%s download median)" % r["reference_connection"])]
    L += table(["hours", "tests", "Mbit/s"], [[k, v["tests"], fmt(v["download_median"])] for k, v in r["by_hour"].items()], md)
    L += ["", h("Worst days (%s)" % r["reference_connection"])]
    L += table(["date", "tests", "download median"], [[d["date"], d["tests"], fmt(d["download_median"])] for d in r["worst_days"]], md)
    o = r["outages"]
    L += ["", h("Outages: %d counted, %d min total, longest %d min%s" % (o["count"], o["total_minutes"], o["longest_minutes"], ("; %d not the provider's fault, not counted" % o["excluded"]) if o["excluded"] else ""))]
    for x in o["list"]:
        L.append("%s%s  %d min  provider fault: %s  %s" % ("- " if md else "", x["start"], x["minutes"], x["provider_fault"], x["note"]))
    L += ["", h("Findings (%d)" % len(r["findings"]))]
    if not r["findings"]: L.append("none")
    for f in r["findings"]:
        L.append("%s%s %s %s" % ("- " if md else "", f["code"], f["severity"], f["message"]))
    if r.get("warnings"):
        L += ["", h("Input warnings (%d)" % len(r["warnings"]))] + [("- " if md else "") + w for w in r["warnings"]]
    return "\n".join(L) + "\n"


def render_csv(tests):
    buf = io.StringIO(); w = csv.writer(buf, lineterminator="\n")
    w.writerow(["date", "connection", "tests", "download_median", "upload_median", "ping_median"])
    g = defaultdict(list)
    for t in tests: g[(t["ts"].date().isoformat(), t["connection"])].append(t)
    for (d, c), xs in sorted(g.items()):
        ok = [t for t in xs if t["download"] > 0] or xs
        w.writerow([d, c, len(xs), round(statistics.median(t["download"] for t in ok), 1), round(statistics.median(t["upload"] for t in ok), 1), round(statistics.median(t["ping"] for t in ok), 1)])
    return buf.getvalue()


def exit_code(r, fail_on):
    if fail_on == "never": return 0
    if fail_on == "any": return 1 if r["findings"] else 0
    return 1 if r["verdict"].startswith("likely provider") else 0


def main(argv=None):
    ap = argparse.ArgumentParser(description="Analyze a home internet speed test log against the contracted plan.")
    ap.add_argument("tests", nargs="?")
    ap.add_argument("--plan")
    ap.add_argument("--outages")
    ap.add_argument("--from", dest="start"); ap.add_argument("--to", dest="end")
    ap.add_argument("--unit", choices=["mbps", "kbps", "bps"], default="mbps")
    ap.add_argument("--format", choices=["text", "md", "json", "csv"], default="text")
    ap.add_argument("--fail-on", choices=["provider", "any", "never"], default="provider")
    ap.add_argument("--self-test", action="store_true")
    a = ap.parse_args(argv)
    if a.self_test: return self_test()
    if not a.tests or not a.plan:
        ap.print_usage(sys.stderr); print("error: a speed test CSV and --plan are required", file=sys.stderr); return 2
    try:
        warns = []
        tests = load_tests(a.tests, a.unit, warns)
        plan = load_plan(a.plan)
        outs = load_outages(a.outages) if a.outages else []
        try:
            s = date.fromisoformat(a.start) if a.start else None
            e = date.fromisoformat(a.end) if a.end else None
        except ValueError:
            raise InputError("--from/--to must be YYYY-MM-DD")
        r = analyze(tests, plan, outs, s, e)
        r["warnings"] = warns
    except InputError as ex:
        print("error: %s" % ex, file=sys.stderr); return 2
    if a.format == "json": print(json.dumps(r, indent=2, default=str))
    elif a.format == "csv": sys.stdout.write(render_csv([t for t in tests if (not s or t["ts"].date() >= s) and (not e or t["ts"].date() <= e)]))
    else: sys.stdout.write(render(r, md=a.format == "md"))
    return exit_code(r, a.fail_on)


def self_test():
    import os, tempfile
    ok = fail = 0
    def check(name, cond):
        nonlocal ok, fail
        if cond: ok += 1
        else: fail += 1; print("FAIL", name)
    plan = {"name": "Test 250", "advertised_download": 250, "advertised_upload": 40, "minimum_download": 150, "minimum_upload": 20, "peak_hours": [19, 23]}
    base = datetime(2026, 12, 1)
    def T(day, hour, dl, ul=35, ping=12, conn="wired", loss=None):
        return {"ts": base + timedelta(days=day, hours=hour), "download": dl, "upload": ul, "ping": ping, "jitter": None, "loss": loss, "connection": conn, "device": "", "line": 0}
    # line fine off-peak, congested at peak
    tests = [T(d, 10, 230) for d in range(8)] + [T(d, 21, 120) for d in range(8)] + [T(d, 21, 60, conn="wifi") for d in range(4)]
    r = analyze(tests, plan)
    codes = {f["code"] for f in r["findings"]}
    check("median wired", r["by_connection"]["wired"]["download_median"] == 175.0)
    check("below min counted", r["by_connection"]["wired"]["below_min_download"] == 8)
    check("S02 not S01 when median ok", "S02" in codes and "S01" not in codes)
    check("S03 peak drop", "S03" in codes and r["peak_vs_offpeak"]["peak_drop_pct"] == 47.8)
    check("S04 wifi", "S04" in codes)
    check("provider verdict via S02", r["verdict"].startswith("likely provider"))
    check("exit provider", exit_code(r, "provider") == 1 and exit_code(r, "never") == 0)
    # home wifi problem
    t2 = [T(d, h, 240) for d in range(8) for h in (9, 20)] + [T(d, 20, 70, conn="wifi") for d in range(8)]
    r2 = analyze(t2, plan)
    check("home network verdict", r2["verdict"].startswith("likely home network"))
    check("no provider findings", not ({f["code"] for f in r2["findings"]} & {"S01", "S02", "S03"}))
    # wifi only
    r3 = analyze([T(d, 20, 90, conn="wifi") for d in range(8)], plan)
    check("wifi-only not enough evidence", r3["verdict"].startswith("not enough evidence") and any(f["code"] == "S08" and f["severity"] == "MEDIUM" for f in r3["findings"]))
    # clearly below minimum
    r4 = analyze([T(d, 12, 100, ul=15) for d in range(10)], plan)
    c4 = {f["code"] for f in r4["findings"]}
    check("S01 below minimum", "S01" in c4 and "S07" in c4 and r4["verdict"].startswith("likely provider"))
    # few tests within plan
    r5 = analyze([T(0, 12, 220), T(1, 12, 210)], plan)
    check("few tests note", r5["verdict"].startswith("within plan so far"))
    # outages
    outs = [{"start": base + timedelta(hours=5), "end": base + timedelta(hours=8), "minutes": 180, "note": "line down"}]
    r6 = analyze([T(d, 12, 230) for d in range(10)], plan, outs)
    check("S06 outage", any(f["code"] == "S06" for f in r6["findings"]) and r6["verdict"].startswith("likely provider"))
    outs2 = [dict(outs[0], provider_fault="no")]
    r7 = analyze([T(d, 12, 230) for d in range(10)], plan, outs2)
    check("outage marked provider_fault=no not counted", r7["outages"]["count"] == 0 and r7["outages"]["excluded"] == 1 and not any(f["code"] == "S06" for f in r7["findings"]))
    check("date filter", analyze(tests, plan, None, date(2026, 12, 3), date(2026, 12, 4))["period"]["tests"] == 6)
    check("percentile", pct([1, 2, 3, 4, 5], 0.5) == 3 and pct([10, 20], 0.1) == 11.0)
    check("conn aliases", norm_conn("Ethernet") == "wired" and norm_conn("Wi-Fi 5 GHz") == "wifi" and norm_conn("") == "unknown")
    check("timestamp formats", parse_ts("2026-12-01 21:05") and parse_ts("01.12.2026 21:05") and parse_ts("2026-12-01T21:05:00Z"))
    check("peak window across midnight", in_peak(T(0, 1, 1), {"peak_hours": [22, 2]}) and not in_peak(T(0, 12, 1), {"peak_hours": [22, 2]}))
    d = tempfile.mkdtemp()
    p = os.path.join(d, "t.csv")
    open(p, "w").write("Date;Download (Mbit/s);Upload (Mbit/s);Ping (ms);Connection\n2026-12-01 10:00;230,5;35;12;Ethernet\nbad;x;y;z;wifi\n2026-12-01 21:00;0;0;0;Ethernet\n")
    w = []
    ts = load_tests(p, "mbps", w)
    check("semicolon csv + decimal comma", len(ts) == 2 and ts[0]["download"] == 230.5)
    check("warnings for bad and 0/0 lines", len(w) == 2)
    check("failed test excluded from median", stats(ts, plan)["download_median"] == 230.5 and stats(ts, plan)["failed_tests"] == 1)
    open(p, "w").write("time,download\n2026-12-01 10:00,100\n")
    try:
        load_tests(p); check("missing columns error", False)
    except InputError as e:
        check("missing columns error", "upload" in str(e))
    pp = os.path.join(d, "plan.json"); open(pp, "w").write('{"advertised_download": "fast"}')
    try:
        load_plan(pp); check("bad plan error", False)
    except InputError:
        check("bad plan error", True)
    txt = render(dict(r, warnings=[]))
    check("text sections", "By connection" in txt and "Peak vs off-peak" in txt and "Verdict: likely provider" in txt)
    check("md table", "| connection | tests |" in render(dict(r, warnings=[]), md=True))
    check("csv daily rows", render_csv(tests).count("\n") == 1 + 8 + 4)
    print("self-test: %d/%d passed" % (ok, ok + fail))
    return 0 if fail == 0 else 1


if __name__ == "__main__":
    sys.exit(main())

