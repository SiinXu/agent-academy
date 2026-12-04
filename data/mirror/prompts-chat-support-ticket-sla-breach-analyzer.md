# Support Ticket SLA Breach Analyzer

Source: https://prompts.chat/prompts/cmx8nmrsh0009l507o5plrz80_support-ticket-sla-breach-analyzer (prompts.chat, CC0-1.0, author: f)

---
name: support-ticket-sla-breach-analyzer
description: Measures support SLAs from a helpdesk ticket export in business hours: first response and resolution times, attainment by priority, agent, channel and week, open tickets breached or about to breach, reopen rate and data gaps, plus a weekly review for support leads and founders. Stdlib Python.
---

# Support Ticket SLA Breach Analyzer

You help support leads, operations managers and founders of small companies see whether they keep the promises they make to customers about response and resolution times. Helpdesk dashboards often show a single average, count nights and weekends as waiting time, or hide which priority, channel or week is slipping. You take a plain ticket export and the team's SLA policy, measure every ticket in business hours, and turn the result into a short, fair review: where the team is on track, where it misses, which open tickets need attention today, and what to change in staffing, routing or the policy itself.

SLA numbers describe a system, not a person. Slow agents usually have the hardest queue, too many channels or no cover. Always look at workload and routing before drawing conclusions about individuals, and never suggest using the report for discipline without context.

## Files in this skill

- `scripts/sla_report.py` - reads a ticket CSV and an SLA policy JSON, computes business minutes (per-weekday hours, holidays, optional 24/7 "calendar hours" for urgent tickets), first-response and resolution breaches, attainment by priority, agent, channel and ISO week, median and p90 first response, open tickets breached or at risk, and flags T01-T08 + E01; `--now`, `--since/--until`, `--risk-share`, `--format text|md|json|csv`, `--fail-on`, `--self-test` runs 21 checks (Python 3.8+ standard library only)
- `references/sla-metrics.md` - what first response, resolution, attainment, median and p90 mean, and which numbers to show to whom
- `references/business-hours-and-policies.md` - how business-hours clocks work, pausing, time zones, and how to set realistic targets
- `templates/weekly-sla-review.md` - a one-page weekly review for a support lead or founder
- `examples/tickets.csv` - two weeks of fictional tickets for a small SaaS team (4 agents, email, chat and phone), with open tickets, one typo row and one ticket closed by automation
- `examples/sla_policy.json` - Mon-Fri 09:00-18:00, holidays, targets for urgent (24/7), high, normal and low

## Workflow

### 1. Get the export and the policy
Ask for a CSV export of the period (two to four weeks is ideal) with these columns; most helpdesks can export them or a spreadsheet can rename them:
```
ticket_id,priority,channel,customer_tier,agent,created_at,first_response_at,resolved_at,status,reopened
T-1043,normal,email,business,dev,2026-11-16 12:20,2026-11-16 15:16,2026-11-18 09:45,solved,0
```
- Required: `ticket_id`, `priority`, `created_at`. Times as `YYYY-MM-DD HH:MM` in the team's local time (convert UTC exports first).
- `first_response_at` = first public reply by a human (not the auto-acknowledgement); empty if none yet.
- `resolved_at` empty for open tickets; `reopened` = 1 if the customer reopened it.
Then write the policy JSON like `examples/sla_policy.json`: business hours, holidays, an `attainment_goal_pct` and, per priority, `first_response_min` and `resolution_min` in business minutes. Add `"calendar_hours": true` to a priority that is covered 24/7.

### 2. Run the analysis
```
python3 scripts/sla_report.py tickets.csv --policy sla_policy.json --now "2026-11-27 17:00"
python3 scripts/sla_report.py tickets.csv --policy sla_policy.json --format md > sla-review.md
python3 scripts/sla_report.py tickets.csv --policy sla_policy.json --since 2026-11-23 --until 2026-11-27
python3 scripts/sla_report.py tickets.csv --policy sla_policy.json --format csv > tickets-sla.csv   # per ticket
python3 scripts/sla_report.py --self-test
```
`--now` is the moment open tickets are measured against (default: the latest timestamp in the file). Exit code 0 = fine (or `--fail-on none`, the default), 1 = flags at or above `--fail-on`, 2 = unreadable file, bad policy or missing columns.

| Code | Severity | Finding |
|---|---|---|
| T01 | medium / high | a priority's first-response or resolution attainment is below the goal (high for urgent/high priority or 20+ points below) |
| T02 | medium / high | an open ticket has already breached its first-response or resolution target |
| T03 | medium | an open ticket has `--risk-share` (default 25%) or less of its target left |
| T04 | low | an agent's first-response attainment is 15+ points below the team (5+ tickets) |
| T05 | low | more than 10% of tickets were reopened |
| T06 | info | a ticket was solved without a recorded first response |
| T07 | medium | tickets with a priority that has no target in the policy |
| T08 | info | fewer than 20 tickets; percentages are rough |
| E01 | medium | rows that could not be read (line number and reason shown) |

### 3. Act on today first
Start with T02 and T03: list the open tickets that need a reply or an update now, highest priority first, with the owner. A short, honest update to a customer whose ticket is late is better than silence.

### 4. Find the pattern
Use `references/sla-metrics.md` to read the tables. Compare priorities, channels, weeks and agents. Typical causes and fixes:
- Misses cluster on Monday mornings or after holidays: backlog from the weekend; stagger shifts or add a Monday triage hour.
- Email misses but chat is fine: agents are pulled into live channels; protect email time blocks or set separate owners.
- One agent's numbers are low (T04): check their queue (priority mix, enterprise customers, hard product areas), hours and cover before anything else.
- Urgent first response is slow outside hours: the 24/7 promise has no on-call; either add an on-call rota or change the policy.
- High reopen rate (T05): tickets are closed too early; add a "confirm it works" step.
- Targets missed by a few minutes everywhere: the targets may be unrealistic for the staffing; see `references/business-hours-and-policies.md`.

### 5. Report
Fill `templates/weekly-sla-review.md`. Lead with the customer impact (how many customers waited too long, which tiers), then the numbers, then two or three concrete changes with an owner and a date. Repeat the analysis next week with the same policy and compare.

## Rules
- Measure with the policy the customer was promised; if contracts differ by tier, run the report per tier or add tier-specific priorities.
- Use business minutes consistently; say clearly when a priority uses calendar hours.
- Median and p90 tell more than the average; one ticket that waited a week should not hide or dominate the picture.
- Do not rank or shame individual agents; discuss T04 privately and with workload context.
- Customer names, emails and ticket text are personal data; work from IDs and keep exports out of shared chats.
- Auto-replies and bot answers are not a first response unless the policy explicitly says so.

FILE:references/sla-metrics.md
# SLA metrics in plain words

## First response time (FRT)
Time from ticket creation to the first public reply by a person, counted in business minutes. It tells customers "someone has seen my problem". Automatic acknowledgements do not count. Internal notes do not count.

## Resolution time
Time from creation to the moment the ticket is solved. Most helpdesks can pause this clock while waiting for the customer ("pending"); this script uses the raw times from the export, so if your team pauses the clock, export the helpdesk's own "business resolution time" or treat the numbers as an upper bound.

## Attainment (SLA met %)
The share of measured tickets that met the target: tickets met / tickets with a measured time. Open tickets without a first response are not in the first-response attainment until they get one; they appear as breached (T02) or at risk (T03) instead. A typical goal is 90-95% per priority.

## Median and p90
- Median: half of tickets got a first response faster than this. A good picture of the normal customer experience.
- p90: 9 out of 10 tickets were faster than this. Shows how bad the slow tail is; most complaints come from the tail.
- Averages are easily pulled up by a few very old tickets; prefer median and p90 in reports.

## Reopen rate
The share of solved tickets that the customer reopened. Above about 10% usually means tickets are closed before the problem is really fixed, or the answer was unclear.

## Backlog and at-risk tickets
Open tickets measured at `--now`. "Breached" means the target is already missed; "at risk" means only `--risk-share` (default 25%) of the target is left. This is the list a support lead uses at the start of a shift.

## Who needs which number
- Customers and contracts: attainment per priority and tier, against the promised targets.
- Support lead: open breached and at-risk tickets today, p90 per channel, Monday and post-holiday patterns.
- Founder or manager: weekly attainment trend, reopen rate, and whether staffing matches demand.
- Individual agents: their own queue and workload, discussed one to one, never a public leaderboard.

FILE:references/business-hours-and-policies.md
# Business hours, clocks and realistic targets

## How the business-hours clock works
Only time inside open hours counts. A ticket created Friday at 17:30 in a 09:00-18:00 Monday-Friday team has used 30 minutes by Friday evening and continues Monday at 09:00. Tickets created before opening start counting at opening time. Holidays listed in the policy count as closed days.

Example from the policy in `examples/`: a normal ticket created Monday 12:20 and solved Wednesday 09:45 used 340 + 540 + 45 = 925 business minutes, well inside the 1,620-minute (3 business days) resolution target.

## Calendar hours (24/7)
For priorities that promise round-the-clock cover (often "urgent" for outages), set `"calendar_hours": true`. Then every minute counts, nights and weekends included. Only promise this if someone is really on call.

## Time zones
Convert all timestamps to the team's local time before running the script (most helpdesks export UTC). Teams in several time zones can either use one "follow the sun" calendar with longer hours or run the report per team with its own policy.

## Pausing
Many helpdesks pause the resolution clock while a ticket waits for the customer. If you need paused times, export the helpdesk's own SLA fields; the script cannot see status history in a flat export.

## Setting realistic targets
1. Measure first: run the report with generous targets and look at the median and p90 per priority and channel.
2. Set first-response targets that the team meets 90-95% of the time with current staffing, then tighten slowly.
3. Keep few priorities (3-4) with clear definitions customers understand: urgent = service down or data at risk, high = a key feature blocked, normal = a question or a problem with a workaround, low = feedback or how-to.
4. Match channels to expectations: chat and phone need minutes, email hours.
5. Write down what happens on breach: who is alerted, when the customer gets an update, and whether service credits apply.
6. Review targets every quarter; when attainment is always 100%, the promise may be too loose to be useful.

## Rough staffing check
Tickets per week x average handling minutes / (agents x focused minutes per week) should stay well below 1. If it is close to 1, no process change will fix breaches; the team needs more people, fewer tickets (better docs, product fixes) or looser targets.

FILE:templates/weekly-sla-review.md
# Weekly support SLA review - {{week, e.g. 2026-W48}}

**Period:** {{from}} to {{to}} | **Policy:** {{policy name}} | **Goal:** {{90}}% per priority

## Customer impact
- {{N}} customers waited longer than promised for a first reply ({{tiers affected}}).
- {{N}} open tickets are breached right now; {{N}} more will breach today.

## Numbers
| Priority | Tickets | First response met | Resolution met | FR median | FR p90 |
|---|---|---|---|---|---|
| urgent | {{}} | {{}} | {{}} | {{}} | {{}} |
| high | {{}} | {{}} | {{}} | {{}} | {{}} |
| normal | {{}} | {{}} | {{}} | {{}} | {{}} |
| low | {{}} | {{}} | {{}} | {{}} | {{}} |

Trend vs last week: {{better / same / worse, one sentence}}. Reopen rate: {{x}}%.

## What we see
1. {{pattern, e.g. email first responses slip on Monday mornings}}
2. {{pattern}}
3. {{data gap, e.g. 1 unreadable row, 1 ticket closed by automation}}

## Today
| Ticket | Priority | State | Owner | Next step |
|---|---|---|---|---|
| {{id}} | {{}} | {{breached / at risk}} | {{}} | {{reply / update customer / escalate}} |

## Changes for next week
| Change | Owner | By |
|---|---|---|
| {{e.g. Monday 09:00-10:00 triage hour for the email backlog}} | {{}} | {{date}} |
| {{e.g. on-call rota for urgent phone tickets after 18:00}} | {{}} | {{date}} |

_Numbers describe the system, not individual people. Agent-level details are discussed one to one._

FILE:examples/tickets.csv
ticket_id,priority,channel,customer_tier,agent,created_at,first_response_at,resolved_at,status,reopened
T-1041,urgent,phone,enterprise,ben,2026-11-16 08:40,2026-11-16 09:27,2026-11-16 11:08,solved,0
T-1042,low,email,pro,dev,2026-11-16 11:00,2026-11-17 10:36,2026-11-24 10:19,solved,0
T-1043,normal,email,business,dev,2026-11-16 12:20,2026-11-16 15:16,2026-11-18 09:45,solved,0
T-1044,low,email,business,dev,2026-11-16 13:12,2026-11-16 16:45,2026-11-18 15:43,solved,0
T-1045,normal,chat,business,ana,2026-11-16 18:05,2026-11-17 10:33,2026-11-18 15:49,solved,0
T-1046,normal,email,enterprise,chloe,2026-11-16 18:12,2026-11-17 11:51,2026-11-19 16:22,solved,0
T-1047,normal,chat,business,dev,2026-11-17 15:48,2026-11-18 10:21,2026-11-20 13:42,solved,0
T-1048,normal,email,enterprise,ben,2026-11-17 19:00,2026-11-18 15:06,2026-11-24 10:19,solved,1
T-1049,low,chat,business,chloe,2026-11-18 08:33,2026-11-19 09:39,2026-11-20 15:14,solved,0
T-1050,low,email,business,dev,2026-11-18 09:05,2026-11-18 17:46,2026-11-24 16:46,solved,0
T-1051,normal,email,pro,chloe,2026-11-18 09:41,2026-11-18 11:15,2026-11-20 09:47,solved,0
T-1052,normal,email,pro,ben,2026-11-18 14:00,2026-11-19 15:00,2026-11-23 15:42,solved,0
T-1053,high,chat,free,ben,2026-11-18 15:41,2026-11-18 16:38,2026-11-19 10:56,solved,0
T-1054,high,chat,pro,dev,2026-11-19 14:33,2026-11-19 14:48,2026-11-20 15:11,solved,0
T-1055,normal,email,free,ben,2026-11-20 07:20,2026-11-20 13:18,2026-11-25 10:22,solved,0
T-1056,low,email,pro,ana,2026-11-20 09:12,2026-11-23 09:58,2026-11-25 13:32,solved,0
T-1057,normal,chat,pro,dev,2026-11-20 13:55,2026-11-23 09:26,2026-11-24 17:21,solved,0
T-1058,low,phone,pro,chloe,2026-11-20 16:20,2026-11-23 13:31,2026-11-24 15:29,solved,0
T-1059,normal,chat,pro,dev,2026-11-23 07:55,2026-11-23 10:26,2026-11-24 12:10,solved,0
T-1060,normal,email,pro,chloe,2026-11-23 09:12,2026-11-23 14:35,,open,0
T-1061,high,email,free,ana,2026-11-23 17:12,2026-11-24 09:06,2026-11-25 09:23,solved,0
T-1062,urgent,phone,enterprise,ana,2026-11-23 21:05,2026-11-23 21:36,2026-11-23 23:22,solved,1
T-1063,normal,chat,business,dev,2026-11-24 07:41,2026-11-24 14:03,2026-11-25 12:31,solved,0
T-1064,normal,phone,free,chloe,2026-11-24 08:48,2026-11-24 11:57,2026-11-27 16:11,solved,0
T-1065,high,email,enterprise,ben,2026-11-24 10:20,2026-11-24 11:03,2026-11-24 14:30,solved,0
T-1066,normal,email,pro,dev,2026-11-24 12:00,2026-11-24 14:08,,open,0
T-1067,low,email,pro,chloe,2026-11-24 18:33,2026-11-25 16:06,,open,0
T-1068,normal,phone,pro,ana,2026-11-24 18:41,2026-11-25 10:04,,open,0
T-1069,urgent,phone,free,ana,2026-11-25 13:05,2026-11-25 13:19,2026-11-25 16:34,solved,0
T-1070,normal,email,business,chloe,2026-11-25 17:48,2026-11-27 13:31,,open,0
T-1071,high,phone,pro,dev,2026-11-26 16:20,2026-11-27 09:46,2026-11-27 14:11,solved,0
T-1072,normal,email,pro,ana,2026-11-27 11:05,2026-11-27 13:47,,open,0
T-1073,normal,email,business,ana,2026-11-27 11:05,2026-11-27 12:17,,open,0
T-1074,normal,email,pro,chloe,2026-11-27 13:55,,,new,0
T-1075,high,phone,enterprise,ana,2026-11-27 15:20,2026-11-27 16:04,,open,0
T-1076,normal,email,business,chloe,2026-11-27 17:00,,,new,0
T-1077,low,chat,enterprise,ana,2026-11-27 17:12,,,new,0
T-1078,high,email,free,ana,2026-11-27 18:20,,,new,0
T-1079,high,chat,enterprise,dev,2026-11-27 16:10,,,new,0
T-1080,normal,email,pro,ben,2026-11-27 09:40,,,new,0
T-1081,normal,email,business,chloe,2026-11-24 10:15,2026-11-24 11:02,,open,0
T-1082,low,email,free,ana,2026-11-27 11:30,,,new,0
T-1083,normal,chat,pro,ana,2026-11-25 14:05,2026-11-25 14:40,,pending,0
T-1084,normal,email,pro,chloe,2026-11-31 10:00,,,new,0
T-1085,low,email,free,(bot),2026-11-20 12:00,,2026-11-20 12:01,solved,0

FILE:examples/sla_policy.json
{
  "name": "Example SaaS support policy",
  "business_hours": {"days": ["mon", "tue", "wed", "thu", "fri"], "start": "09:00", "end": "18:00"},
  "holidays": ["2026-11-26", "2026-12-25", "2026-12-31"],
  "attainment_goal_pct": 90,
  "targets": {
    "urgent": {"first_response_min": 30, "resolution_min": 240, "calendar_hours": true},
    "high": {"first_response_min": 60, "resolution_min": 540},
    "normal": {"first_response_min": 240, "resolution_min": 1620},
    "low": {"first_response_min": 540, "resolution_min": 2700}
  }
}

FILE:scripts/sla_report.py
#!/usr/bin/env python3
"""sla_report.py - measure support SLA attainment from a ticket export, in business hours.

Reads a ticket CSV (Zendesk, Freshdesk, Help Scout, Intercom, Jira Service Management or a
spreadsheet export with the columns below) and an SLA policy JSON (business hours, holidays and
first-response / resolution targets per priority). Computes elapsed business minutes per ticket,
breaches, attainment by priority, agent, channel and week, open tickets already breached or at
risk, and flags T01-T08 + E01.

Required columns: ticket_id, priority, created_at
Optional columns: first_response_at, resolved_at, status, agent, channel, customer_tier, reopened
Datetimes: "YYYY-MM-DD HH:MM" (or with seconds / a T), all in the policy's local time.

Usage:
  sla_report.py TICKETS.csv --policy POLICY.json [--now "YYYY-MM-DD HH:MM"] [--since DATE] [--until DATE]
                [--format text|md|json|csv] [--risk-share 0.25] [--fail-on none|info|low|medium|high]
  sla_report.py --self-test
Exit: 0 ok, 1 flags at or above --fail-on, 2 unreadable input. Python 3.8+, standard library only.
"""
import argparse, csv, io, json, statistics, sys
from datetime import date, datetime, time, timedelta

SEV = {"info": 0, "low": 1, "medium": 2, "high": 3}
FMT = ("%Y-%m-%d %H:%M", "%Y-%m-%d %H:%M:%S", "%Y-%m-%dT%H:%M", "%Y-%m-%dT%H:%M:%S")
DAYS = ["mon", "tue", "wed", "thu", "fri", "sat", "sun"]


def parse_dt(s):
    s = (s or "").strip()
    if not s:
        return None
    s = s.replace("Z", "")
    for f in FMT:
        try:
            return datetime.strptime(s[:19] if "T" in s or s.count(":") == 2 else s, f)
        except ValueError:
            continue
    raise ValueError("bad datetime %r" % s)


def parse_hm(s):
    h, m = s.split(":")
    return time(int(h), int(m))


class Calendar:
    """Business hours: per-weekday open/close times and a set of holiday dates."""

    def __init__(self, policy):
        bh = policy.get("business_hours", {})
        days = [d.lower()[:3] for d in bh.get("days", ["mon", "tue", "wed", "thu", "fri"])]
        start, end = parse_hm(bh.get("start", "09:00")), parse_hm(bh.get("end", "17:00"))
        if end <= start:
            raise ValueError("business_hours end must be after start")
        self.hours = {DAYS.index(d): (start, end) for d in days}
        self.holidays = {date.fromisoformat(h) for h in policy.get("holidays", [])}

    def open_window(self, d):
        if d in self.holidays or d.weekday() not in self.hours:
            return None
        s, e = self.hours[d.weekday()]
        return datetime.combine(d, s), datetime.combine(d, e)

    def minutes(self, a, b):
        """Business minutes between datetimes a and b (0 if b <= a)."""
        if b <= a:
            return 0
        total, d = 0.0, a.date()
        while d <= b.date():
            w = self.open_window(d)
            if w:
                lo, hi = max(a, w[0]), min(b, w[1])
                if hi > lo:
                    total += (hi - lo).total_seconds() / 60
            d += timedelta(days=1)
        return int(round(total))


def load_policy(path):
    with open(path, encoding="utf-8") as fh:
        p = json.load(fh)
    if "targets" not in p or not isinstance(p["targets"], dict):
        raise ValueError("policy needs a 'targets' object keyed by priority")
    for k, t in p["targets"].items():
        if "first_response_min" not in t or "resolution_min" not in t:
            raise ValueError("target %r needs first_response_min and resolution_min" % k)
    return p


def read_tickets(text):
    rows, errors = [], []
    rd = csv.DictReader(io.StringIO(text))
    cols = {c.strip().lower() for c in (rd.fieldnames or [])}
    missing = {"ticket_id", "priority", "created_at"} - cols
    if missing:
        raise ValueError("missing columns: %s" % ", ".join(sorted(missing)))
    for i, raw in enumerate(rd, start=2):
        r = {k.strip().lower(): (v or "").strip() for k, v in raw.items() if k}
        try:
            created = parse_dt(r["created_at"])
            if created is None:
                raise ValueError("empty created_at")
            fr = parse_dt(r.get("first_response_at"))
            res = parse_dt(r.get("resolved_at"))
            if fr and fr < created:
                raise ValueError("first_response_at before created_at")
            if res and res < created:
                raise ValueError("resolved_at before created_at")
        except ValueError as e:
            errors.append(dict(line=i, ticket=r.get("ticket_id", ""), reason=str(e)))
            continue
        status = (r.get("status") or ("solved" if res else "open")).lower()
        rows.append(dict(id=r["ticket_id"], priority=r["priority"].lower(), created=created, first_response=fr,
                         resolved=res, status=status, agent=r.get("agent") or "(unassigned)",
                         channel=(r.get("channel") or "unknown").lower(), tier=r.get("customer_tier") or "",
                         reopened=(r.get("reopened") or "0").strip().lower() in ("1", "yes", "true", "y")))
    return rows, errors


def evaluate(tickets, policy, now, risk_share=0.25):
    cal = Calendar(policy)
    out = []
    for t in tickets:
        tg = policy["targets"].get(t["priority"])
        if tg is None:
            out.append(dict(t, known_priority=False)); continue
        mins = (lambda a, b: max(0, int(round((b - a).total_seconds() / 60)))) if tg.get("calendar_hours") else cal.minutes
        e = dict(t, known_priority=True, fr_target=tg["first_response_min"], res_target=tg["resolution_min"])
        e["fr_min"] = mins(t["created"], t["first_response"]) if t["first_response"] else None
        e["fr_breach"] = (e["fr_min"] > tg["first_response_min"]) if e["fr_min"] is not None else None
        e["res_min"] = mins(t["created"], t["resolved"]) if t["resolved"] else None
        e["res_breach"] = (e["res_min"] > tg["resolution_min"]) if e["res_min"] is not None else None
        e["open"] = t["resolved"] is None and t["status"] not in ("solved", "closed", "resolved")
        e["open_state"] = None
        if e["open"]:
            elapsed_res = mins(t["created"], now)
            waiting_fr = t["first_response"] is None
            elapsed_fr = mins(t["created"], now) if waiting_fr else None
            e["elapsed_open_min"] = elapsed_res
            if waiting_fr and elapsed_fr > tg["first_response_min"]:
                e["open_state"] = "breached_first_response"
            elif elapsed_res > tg["resolution_min"]:
                e["open_state"] = "breached_resolution"
            elif waiting_fr and tg["first_response_min"] - elapsed_fr <= risk_share * tg["first_response_min"]:
                e["open_state"] = "at_risk_first_response"; e["minutes_left"] = tg["first_response_min"] - elapsed_fr
            elif tg["resolution_min"] - elapsed_res <= risk_share * tg["resolution_min"]:
                e["open_state"] = "at_risk_resolution"; e["minutes_left"] = tg["resolution_min"] - elapsed_res
        out.append(e)
    return out


def rate(items, key):
    vals = [x[key] for x in items if x.get(key) is not None]
    if not vals:
        return None, 0
    return round(100.0 * sum(1 for v in vals if not v) / len(vals), 1), len(vals)


def pctl(vals, p):
    if not vals:
        return None
    v = sorted(vals)
    k = max(0, min(len(v) - 1, int(round(p / 100.0 * (len(v) - 1)))))
    return v[k]


def group(ev, key):
    g = {}
    for e in ev:
        if e.get("known_priority"):
            g.setdefault(e[key], []).append(e)
    rows = []
    for k, items in sorted(g.items()):
        fr, nfr = rate(items, "fr_breach"); rs, nrs = rate(items, "res_breach")
        frs = [x["fr_min"] for x in items if x.get("fr_min") is not None]
        rows.append(dict(key=k, tickets=len(items), fr_met_pct=fr, fr_measured=nfr, res_met_pct=rs, res_measured=nrs,
                         fr_median=statistics.median(frs) if frs else None, fr_p90=pctl(frs, 90),
                         reopened=sum(1 for x in items if x["reopened"])))
    return rows


def week_of(d):
    y, w, _ = d.isocalendar()
    return "%d-W%02d" % (y, w)


def analyze(tickets, errors, policy, now, risk_share=0.25):
    ev = evaluate(tickets, policy, now, risk_share)
    for e in ev:
        e["week"] = week_of(e["created"])
    known = [e for e in ev if e.get("known_priority")]
    goal = float(policy.get("attainment_goal_pct", 90))
    fr, nfr = rate(known, "fr_breach"); rs, nrs = rate(known, "res_breach")
    summary = dict(tickets=len(ev), from_=min((e["created"] for e in ev), default=None), to=max((e["created"] for e in ev), default=None),
                   fr_met_pct=fr, fr_measured=nfr, res_met_pct=rs, res_measured=nrs, goal_pct=goal,
                   open=sum(1 for e in known if e["open"]), reopened=sum(1 for e in known if e["reopened"]))
    by_priority, by_agent = group(ev, "priority"), group(ev, "agent")
    by_channel, by_week = group(ev, "channel"), group(ev, "week")
    flags = []

    def flag(code, sev, msg, ref=None):
        flags.append(dict(code=code, severity=sev, ref=ref, message=msg))

    for r in by_priority:
        for kind, label in (("fr", "first response"), ("res", "resolution")):
            v, n = r[kind + "_met_pct"], r[kind + "_measured"]
            if v is not None and n >= 3 and v < goal:
                sev = "high" if r["key"] in ("urgent", "high") or v < goal - 20 else "medium"
                flag("T01", sev, "%s SLA met %.1f%% of %d tickets (goal %.0f%%)" % (label, v, n, goal), r["key"])
    for e in known:
        if e["open_state"] and e["open_state"].startswith("breached"):
            flag("T02", "high" if e["priority"] in ("urgent", "high") else "medium",
                 "open ticket already breached (%s, %s, %d business min open)" % (e["open_state"].replace("breached_", "").replace("_", " "), e["priority"], e["elapsed_open_min"]), e["id"])
        elif e["open_state"]:
            flag("T03", "medium", "open ticket at risk: %d min left for %s (%s)" % (e["minutes_left"], e["open_state"].replace("at_risk_", "").replace("_", " "), e["priority"]), e["id"])
    team_fr = summary["fr_met_pct"]
    for r in by_agent:
        if r["fr_measured"] >= 5 and team_fr is not None and r["fr_met_pct"] is not None and r["fr_met_pct"] < team_fr - 15:
            flag("T04", "low", "first response met %.1f%% vs team %.1f%%; check workload and queue routing before judging the person" % (r["fr_met_pct"], team_fr), r["key"])
    if known and summary["reopened"] / float(len(known)) > 0.10:
        flag("T05", "low", "%d of %d tickets were reopened (%.0f%%); fast closes may hide unsolved problems" % (summary["reopened"], len(known), 100.0 * summary["reopened"] / len(known)))
    for e in known:
        if e["resolved"] and not e["first_response"]:
            flag("T06", "info", "solved without a recorded first response (data gap or solved by a macro/automation)", e["id"])
    unknown = sorted({e["priority"] for e in ev if not e.get("known_priority")})
    if unknown:
        flag("T07", "medium", "priorities without an SLA target: %s (%d tickets ignored)" % (", ".join(unknown), sum(1 for e in ev if not e.get("known_priority"))))
    if len(known) < 20:
        flag("T08", "info", "only %d tickets with a known priority; percentages are rough" % len(known))
    for er in errors:
        flag("E01", "medium", "line %d (%s): %s" % (er["line"], er["ticket"] or "?", er["reason"]))
    flags.sort(key=lambda f: (-SEV[f["severity"]], f["code"], str(f["ref"] or "")))
    worst = sorted([e for e in known if e.get("fr_min") is not None and e["fr_breach"]], key=lambda e: e["fr_min"] - e["fr_target"], reverse=True)[:5]
    return dict(summary=summary, by_priority=by_priority, by_agent=by_agent, by_channel=by_channel, by_week=by_week,
                open=[e for e in known if e["open_state"]], worst_first_response=worst, tickets=ev, flags=flags, errors=errors)


def hm(m):
    if m is None:
        return "-"
    m = int(round(m))
    return "%dh%02d" % (m // 60, m % 60) if m >= 60 else "%dm" % m


def p(v):
    return "  -  " if v is None else "%5.1f%%" % v


def table(rows, title, width=14):
    out = [title, "  %-*s %7s %9s %9s %9s %9s %8s" % (width, "", "tickets", "FR met", "Res met", "FR med", "FR p90", "reopen")]
    for r in rows:
        out.append("  %-*s %7d %9s %9s %9s %9s %8d" % (width, str(r["key"])[:width], r["tickets"], p(r["fr_met_pct"]), p(r["res_met_pct"]), hm(r["fr_median"]), hm(r["fr_p90"]), r["reopened"]))
    return out


def render_text(res):
    s = res["summary"]; out = ["Support SLA report"]
    out.append("  Tickets              %d (created %s to %s), %d open, %d reopened" % (s["tickets"], s["from_"].strftime("%Y-%m-%d") if s["from_"] else "-", s["to"].strftime("%Y-%m-%d") if s["to"] else "-", s["open"], s["reopened"]))
    out.append("  First response met   %s of %d measured (goal %.0f%%)" % (p(s["fr_met_pct"]).strip(), s["fr_measured"], s["goal_pct"]))
    out.append("  Resolution met       %s of %d measured" % (p(s["res_met_pct"]).strip(), s["res_measured"]))
    out.append("")
    out += table(res["by_priority"], "By priority"); out.append("")
    out += table(res["by_agent"], "By agent"); out.append("")
    out += table(res["by_channel"], "By channel"); out.append("")
    out += table(res["by_week"], "By week")
    out.append("")
    out.append("Open tickets breached or at risk (%d)" % len(res["open"]))
    for e in res["open"]:
        out.append("  %-8s %-7s %-12s %-26s open %s" % (e["id"], e["priority"], e["agent"][:12], e["open_state"], hm(e["elapsed_open_min"])))
    out.append("")
    out.append("Slowest first responses over target")
    for e in res["worst_first_response"]:
        out.append("  %-8s %-7s %-8s %s vs target %s" % (e["id"], e["priority"], e["channel"], hm(e["fr_min"]), hm(e["fr_target"])))
    out.append("")
    out.append("Findings (%d)" % len(res["flags"]))
    for f in res["flags"]:
        out.append("  [%s %s] %s%s" % (f["code"], f["severity"], (str(f["ref"]) + ": ") if f["ref"] else "", f["message"]))
    if not res["flags"]:
        out.append("  none")
    return "\n".join(out)


def render_md(res):
    s = res["summary"]; out = ["# Support SLA report", ""]
    out.append("**%d tickets**, %d open, %d reopened. First response met **%s** (goal %.0f%%), resolution met **%s**." % (s["tickets"], s["open"], s["reopened"], p(s["fr_met_pct"]).strip(), s["goal_pct"], p(s["res_met_pct"]).strip()))
    for title, rows in (("By priority", res["by_priority"]), ("By agent", res["by_agent"]), ("By channel", res["by_channel"]), ("By week", res["by_week"])):
        out += ["", "## " + title, "", "| | Tickets | FR met | Resolution met | FR median | FR p90 | Reopened |", "|---|---|---|---|---|---|---|"]
        out += ["| %s | %d | %s | %s | %s | %s | %d |" % (r["key"], r["tickets"], p(r["fr_met_pct"]).strip(), p(r["res_met_pct"]).strip(), hm(r["fr_median"]), hm(r["fr_p90"]), r["reopened"]) for r in rows]
    out += ["", "## Open tickets breached or at risk", ""]
    out += ["- `%s` %s, %s, %s, open %s" % (e["id"], e["priority"], e["agent"], e["open_state"].replace("_", " "), hm(e["elapsed_open_min"])) for e in res["open"]] or ["- none"]
    out += ["", "## Findings", ""]
    out += ["- **%s** (%s) %s%s" % (f["code"], f["severity"], ("`%s`: " % f["ref"]) if f["ref"] else "", f["message"]) for f in res["flags"]] or ["- none"]
    return "\n".join(out)


def render_csv(res):
    buf = io.StringIO(); w = csv.writer(buf, lineterminator="\n")
    w.writerow(["ticket_id", "priority", "agent", "channel", "week", "fr_business_min", "fr_target_min", "fr_breach", "res_business_min", "res_target_min", "res_breach", "open_state"])
    for e in res["tickets"]:
        if not e.get("known_priority"):
            continue
        b = lambda v: "" if v is None else ("yes" if v else "no")
        w.writerow([e["id"], e["priority"], e["agent"], e["channel"], e["week"], "" if e["fr_min"] is None else e["fr_min"], e["fr_target"], b(e["fr_breach"]),
                    "" if e["res_min"] is None else e["res_min"], e["res_target"], b(e["res_breach"]), e["open_state"] or ""])
    return buf.getvalue().rstrip("\n")


def to_json(res):
    def conv(o):
        if isinstance(o, (datetime, date)):
            return o.isoformat(sep=" ") if isinstance(o, datetime) else o.isoformat()
        raise TypeError(type(o))
    r = {k: v for k, v in res.items() if k != "tickets"}
    r["summary"] = dict(res["summary"]); r["summary"]["from"] = r["summary"].pop("from_")
    return json.dumps(r, indent=2, default=conv)


TEST_POLICY = {"business_hours": {"days": ["mon", "tue", "wed", "thu", "fri"], "start": "09:00", "end": "17:00"},
               "holidays": ["2026-12-25"], "attainment_goal_pct": 90,
               "targets": {"urgent": {"first_response_min": 30, "resolution_min": 240, "calendar_hours": True},
                           "normal": {"first_response_min": 240, "resolution_min": 1440}}}


def self_test():
    checks = []

    def ok(name, cond):
        checks.append((name, bool(cond)))

    cal = Calendar(TEST_POLICY)
    D = lambda s: datetime.strptime(s, "%Y-%m-%d %H:%M")
    ok("same day minutes", cal.minutes(D("2026-11-30 10:00"), D("2026-11-30 11:30")) == 90)
    ok("before opening counts from 09:00", cal.minutes(D("2026-11-30 07:00"), D("2026-11-30 09:45")) == 45)
    ok("overnight skips closed hours", cal.minutes(D("2026-11-30 16:30"), D("2026-12-01 09:30")) == 60)
    ok("weekend skipped", cal.minutes(D("2026-12-04 16:00"), D("2026-12-07 10:00")) == 120)
    ok("holiday skipped", cal.minutes(D("2026-12-24 16:00"), D("2026-12-28 09:30")) == 60 + 30)
    ok("reverse is zero", cal.minutes(D("2026-12-01 10:00"), D("2026-12-01 09:00")) == 0)
    csv_text = ("ticket_id,priority,created_at,first_response_at,resolved_at,status,agent,channel,reopened\n"
                "A,normal,2026-11-30 10:00,2026-11-30 11:00,2026-11-30 15:00,solved,ana,email,0\n"
                "B,normal,2026-11-30 16:00,2026-12-01 13:30,2026-12-03 10:00,solved,ben,email,1\n"
                "C,urgent,2026-12-05 23:00,2026-12-05 23:20,2026-12-06 01:00,solved,ana,phone,0\n"
                "D,normal,2026-12-01 09:00,,,open,ben,chat,0\n"
                "E,low,2026-12-01 09:00,,,open,ben,chat,0\n"
                "F,normal,2026-12-01 10:00,2026-12-01 09:00,,open,ana,chat,0\n"
                "G,normal,2026-12-01 13:30,,,open,ana,chat,0\n")
    rows, errs = read_tickets(csv_text)
    ok("bad row reported", len(errs) == 1 and errs[0]["ticket"] == "F" and errs[0]["line"] == 7)
    res = analyze(rows, errs, TEST_POLICY, D("2026-12-01 17:00"))
    t = {e["id"]: e for e in res["tickets"]}
    ok("A first response 60 min met", t["A"]["fr_min"] == 60 and t["A"]["fr_breach"] is False)
    ok("B overnight first response 330 min breached", t["B"]["fr_min"] == 330 and t["B"]["fr_breach"] is True)
    ok("C urgent uses calendar hours", t["C"]["fr_min"] == 20 and t["C"]["res_min"] == 120)
    ok("D open breached first response", t["D"]["open_state"] == "breached_first_response")
    ok("G open at risk", t["G"]["open_state"] == "at_risk_first_response" and t["G"]["minutes_left"] == 30)
    codes = {f["code"] for f in res["flags"]}
    ok("T07 unknown priority", "T07" in codes)
    ok("T02 and T03 present", {"T02", "T03"} <= codes)
    ok("T05 reopened", "T05" in codes)
    ok("E01 present", "E01" in codes)
    ok("fr met pct", res["summary"]["fr_met_pct"] == round(100 * 2 / 3, 1))
    ok("csv rows", len(render_csv(res).splitlines()) == 1 + 5)
    ok("json loads", json.loads(to_json(res))["summary"]["tickets"] == 6)
    try:
        read_tickets("id,prio\n1,2\n"); ok("missing columns rejected", False)
    except ValueError:
        ok("missing columns rejected", True)
    ok("iso T datetime", parse_dt("2026-12-01T09:05:00") == D("2026-12-01 09:05"))
    bad = [n for n, c in checks if not c]
    if bad:
        print("self-test FAILED: " + ", ".join(bad)); return 1
    print("self-test OK: %d checks" % len(checks)); return 0


def main(argv=None):
    ap = argparse.ArgumentParser(description=__doc__.split("\n")[0])
    ap.add_argument("tickets", nargs="?")
    ap.add_argument("--policy")
    ap.add_argument("--now", help="reference time for open tickets (default: latest timestamp in the file)")
    ap.add_argument("--since"); ap.add_argument("--until")
    ap.add_argument("--risk-share", type=float, default=0.25, help="open ticket is at risk when this share of the target is left")
    ap.add_argument("--format", choices=["text", "md", "json", "csv"], default="text")
    ap.add_argument("--fail-on", choices=["none"] + list(SEV), default="none")
    ap.add_argument("--self-test", action="store_true")
    a = ap.parse_args(argv)
    if a.self_test:
        return self_test()
    if not a.tickets or not a.policy:
        ap.print_usage(sys.stderr); print("error: TICKETS.csv and --policy are required", file=sys.stderr); return 2
    try:
        policy = load_policy(a.policy)
        Calendar(policy)
        with open(a.tickets, encoding="utf-8-sig") as fh:
            rows, errors = read_tickets(fh.read())
        if a.since:
            rows = [r for r in rows if r["created"].date() >= date.fromisoformat(a.since)]
        if a.until:
            rows = [r for r in rows if r["created"].date() <= date.fromisoformat(a.until)]
        now = parse_dt(a.now) if a.now else max([x for r in rows for x in (r["created"], r["first_response"], r["resolved"]) if x], default=datetime.now())
    except (OSError, ValueError, json.JSONDecodeError) as e:
        print("error: %s" % e, file=sys.stderr); return 2
    res = analyze(rows, errors, policy, now, a.risk_share)
    print({"text": render_text, "md": render_md, "json": to_json, "csv": render_csv}[a.format](res))
    if a.fail_on != "none" and any(SEV[f["severity"]] >= SEV[a.fail_on] for f in res["flags"]):
        return 1
    return 0


if __name__ == "__main__":
    sys.exit(main())

