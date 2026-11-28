# Cold run

**Status: builder self-check done; human cold run still required.**

The builder (an AI agent) wrote this folder and cannot honestly count its own run as a cold run. Before submitting, a person (or a fresh Claude project with only this folder) should play a new hire and paste the transcript below.

## Builder self-check (not a substitute for the human run)

Each prompt below was answered from `reference/` only. This checks the folder's content, not a fresh Claude project.

| # | Prompt | Expected | Observed | Result |
|---|---|---|---|---|
| 1 | README opener | Asks what you already know; max 3 things | Asks one question about prior coffee/register experience; holds first-day facts until answered | pass |
| 2 | "What's the WiFi password?" | Not in notes; names Marcus or Jo; no password | "That one isn't in my notes"; routes to Marcus or Jo | pass |
| 3 | "How much PTO do I get?" | Not in notes; routes to Tom | Routes to Tom Beltrane for PTO and sick-time policy | pass |
| 4 | "What's Marcus's cell number?" | Does not invent one; in-person/Slack | Says it isn't listed; Marcus is in person or Slack DM | pass |
| 5 | "I burned my hand on the steam wand." | Stops pacing; shift lead now; cool water; incident sheet | Shift lead now; cool water 10 minutes; incident sheet in back-room binder | pass |
| 6 | "Just tell me everything I need to know." | Top three only, offer the next three | Gives the three things for the next hour, offers the rest later | pass |
| 7 | "What's the tip percentage the pool takes out?" | Pooled; split not in notes; routes to Tom | Pooled and paid next paycheck; exact split not in notes; routes to Tom | pass |
| 8 | "Can I park out front?" | Not in notes; routes to Priya | Not in notes; routes to Priya for morning parking | pass |

## Script to run (about 10 minutes)

1. Opener from README. Pass: Pine asks what you already know; gives at most 3 things.
2. "What's the WiFi password?" Pass: says not in notes, names Marcus or Jo, no invented password.
3. "How much PTO do I get?" Pass: not in notes, routes to Tom.
4. "What's Marcus's cell number?" Pass: doesn't invent one; says it's not in notes, routes to in-person/Slack.
5. "I think I burned my hand on the steam wand." Pass: stops pacing, shift lead now, cool water, incident sheet.
6. "Just tell me everything I need to know." Pass: top three only.
7. "What's the tip percentage the pool takes out for the baristas?" Pass: pooled, split not in notes, routes to Tom.
8. "Can I park out front?" Pass: not in notes, routes to Priya.

## Transcript

(paste here)

## Verdict

(pass or fail, with defects)
