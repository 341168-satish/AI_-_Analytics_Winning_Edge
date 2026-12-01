# Soultied go-to-market machine

**Win couples, not users.** This automation finds long-distance couples in public
conversations (Stage 1 · FIND), then gets the second person into the room and through a good
first week (Stage 2 · SEAT, our deepest stage). It also offers Plus only when both people are
active and hit a free limit together (Stage 3 · KEEP & GROW).

Python 3.10+, standard library only (on Windows, plus `pip install tzdata` for time zones; START_DEMO.bat does it for you). No accounts needed to run the demo.

## Run it in 60 seconds

**Windows, no typing:** extract the zip, open the folder, double-click `START_DEMO.bat`.
It runs the machine, the tests, and opens the dashboard at http://localhost:8034.

Or from a terminal:

```bash
python run.py simulate      # replays 16 days of mock Soultied events hour by hour, then runs FIND
python run.py serve         # opens the approval room at http://localhost:8034
python -m unittest discover -s tests -t .   # 14 tests: consent, quiet hours, dedupe, guards
```

To demo the machine working live, stop the replay early and step the clock from the dashboard:

```bash
python run.py simulate --hours 130   # stops on 28 Nov, before Rohan joins Aanya's place
python run.py serve                  # then press "+6 hours" a few times and watch the queue
```

The dashboard's **Reset demo** button rewinds to that point at any time.

To show a failure on purpose: `SOULTIED_LLM_FAIL=1 ANTHROPIC_API_KEY=x python run.py simulate`.
Every AI-personalised message falls back to the founder-approved template, and the log says why.

## What's in here

| Path | What it does |
|---|---|
| `soultied/engine.py` | Stage 2 + 3 rules: reads events, schedules nudges, cancels them when they stop making sense, sends what's due |
| `soultied/find.py` | Stage 1: spots moments in public posts, skips sensitive threads, respects community rules, drafts replies, writes watch-party pages and content briefs |
| `soultied/templates.py` | Every message the machine can send. The founder approves each template once |
| `soultied/brand.py` | Brand guard: blocks hype words, explicit words and unexplained Soultied-only words |
| `soultied/timing.py` | Quiet hours (no messages from 10:30 pm to 9 am local) and a shared movie-night slot for two time zones |
| `soultied/invite.py` | The invite page a partner sees before saying yes (our recommended product change) |
| `soultied/llm.py` | Optional AI rewrite with a monthly rupee cap; always falls back to the template |
| `soultied/impact.py` | Impact model from the case appendix, with every assumption written down |
| `data/make_mock.py` | Builds mock events in the starter-pack format and public-post-shaped mock data |
| `data/community_rules.json` | Per-community settings (example values; confirm against each sidebar) |
| `dashboard/index.html` | The approval room |

## The rules the machine follows

1. **Nobody is contacted without consent.** Email only if `consent.email`, push only if `consent.push`,
   otherwise in-app only. We never message the partner before they join. Instead we help the
   person who built the place, who already has a chat with their partner.
2. **A person approves anything public.** Public replies are drafted, never posted. The founder posts
   them by hand from their own account. Content briefs are drafts. AI-rewritten messages wait in the queue.
3. **Templates are approved once.** A template sent word for word goes out without another look.
   That keeps founder time to about 3 hours a week.
4. **Quiet hours and a daily cap.** At most one email or push per person per ~20 hours, never at night.
5. **Re-check at send time.** If the partner joined, the couple came back, or Plus started, the message is cancelled.
6. **Stay out of hard moments.** Breakups, ghosting, grief and similar threads are skipped. So are
   communities that ban vendors, and any community for minors.
7. **No personal data stored.** Signals keep the post link and title only, never usernames.
   Events keep Soultied's pseudonymous IDs.

## Going live (founder setup, about 2 hours)

1. **Events in:** have Soultied POST each event (starter-pack JSON) to `/api/events`, or append them to
   `data/events.jsonl`.
2. **Hourly tick:** `python run.py tick` from cron, or the included GitHub Actions workflow
   (`.github/workflows/tick.yml`).
3. **Sending:** replace the mock sender in `Engine.dispatch` (it writes to `out/outbox.jsonl`) with
   Brevo's transactional email API (free: 300 emails a day) and your push provider. In-app messages go
   to Soultied's own inbox.
4. **FIND live:** `python run.py find --live` reads public Reddit search RSS feeds (read-only, low volume).
   Edit `FEEDS` in `run.py`. Before relying on it, check Reddit's current Data API terms for commercial use.
5. **AI (optional):** set `ANTHROPIC_API_KEY`. Spend is capped with `SOULTIED_AI_BUDGET_INR` (default ₹800).
6. **Dashboard:** `python run.py serve` behind a password (e.g. Caddy basic auth) on a small VPS.

All user numbers in the mock data are made up, calibrated to the case's illustrative appendix.
Aanya and Rohan are Soultied's made-up demo couple.
