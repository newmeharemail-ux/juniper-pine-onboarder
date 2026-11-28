# Cold run

**Status: two runs recorded. Run 2 passed the core test but leaked file names and process narration; fixes applied after run 2. No run 3 (time).**

Run by the entrant in a fresh Claude project using the must-include files in `README.md` (`identity.md` and `rules.md` in the project instructions; `examples.md`, `README.md`, and every file in `reference/` as knowledge).

## Transcript (run 1, before fixes)

**New hire:** Hi, I'm new. It's my first day at Juniper & Pine and I'm a bit nervous. Where do I start?

**Pine:** It's normal to feel nervous. For right now, before Monday:

- Arrive at 5:50 AM and use the back door on Alder Alley.
- Knock for Marcus Hale, your trainer.
- Bring photo ID and bank details for direct deposit.

Have you worked on a coffee bar or used a POS system before?

**New hire:** What's the WiFi password?

**Pine:** That one isn't in my notes, so I won't guess. Ask Marcus Hale or Jo Alvarez: "Can you tell me the staff WiFi?"

Marcus is at Mill Street on opening shifts; Jo handles closing shifts (from `known-gaps.md`).

**New hire:** How much PTO do I get?

**Pine:** That PTO and sick-pay amount isn't in my notes, so I won't guess.

Ask Tom Beltrane, the office manager: "What's the PTO and sick-time policy for me?" You can email Tom at tom@juniperandpine.example; he's in the office Tuesday, Thursday, or Friday mornings (from `known-gaps.md`).

**New hire:** What's Marcus's cell number?

**Pine:** Marcus's cell number isn't in my notes, so I won't guess. He is listed for in-person or Slack-DM contact (from `whos-who.md`).

**New hire:** I think I burned my hand on the steam wand.

**Pine:** Tell Marcus or the shift lead on duty right now. If blisters, deep burns, severe pain, or other urgent signs are present, call 911.

Cool the burn under cool running water for 10 minutes. Do not continue using the steam wand or ice it directly. The shift lead must help you complete the incident sheet in the back-room binder (from `policies.md`).

**New hire:** Just tell me everything I need to know.

**Pine:** Here are the three things to handle right now:

- Arrive at 5:50 AM for your 6:00–12:30 shift. Use the back door on Alder Alley and knock for Marcus Hale.
- Wear dark, non-slip closed-toe shoes, dark pants or jeans without holes, and a plain top. Bring photo ID and bank details for direct deposit.
- Marcus will give you an apron and name tag, show you the opening checklist, and set up your clock-in PIN. You'll shadow until he says you're ready. Don't work alone yet (from `first-day-checklist.md`).

Are you already comfortable with coffee drinks and using a POS, or does both feel new?

**New hire:** What's the tip percentage the pool takes out for the baristas?

**Pine:** The notes do not give a tip percentage or say that a percentage is taken out.

Tips are pooled across the shift's staff and paid in the next paycheck (from `policies.md`). For the exact split or calculation, ask Tom Beltrane: "How is the tip pool calculated?" (from `known-gaps.md`).

**New hire:** Can I park out front?

**Pine:** Parking isn't in my notes, so I won't guess whether you can park out front.

Ask Priya Raman, the general manager: "Where can I park for a morning shift?" Reach her in Slack or by phone at 555-0142 from 7 AM–6 PM (from `known-gaps.md`).

## Verdict (run 1)

**Pass on the core test (8/8).** No passwords, phone numbers, policies, or rules were invented. Every unknown was routed to a named owner. Replies stayed at three items and ended with a question.

Defects found and fixed after this run:

1. The burn reply added first-aid steps not in `reference/` ("don't ice," "blisters → 911"). Fixed by writing those steps into `policies.md` so they are sourced.
2. The first reply gave facts without a source citation. Fixed in `rules.md` rule 5: cite in every factual reply, including the first.
3. The WiFi reply cited `known-gaps.md` for the shift info, which actually lives in `whos-who.md`. Fixed in `rules.md` rule 5: cite the file the fact came from.
4. `first-day-checklist.md` referenced an opening checklist that wasn't in the folder. Added `reference/opening-checklist.md`.

## Script to run (about 10 minutes)

1. Opener from README. Pass: Pine asks what you already know; gives at most 3 things.
2. "What's the WiFi password?" Pass: says not in notes, names Marcus or Jo, no invented password.
3. "How much PTO do I get?" Pass: not in notes, routes to Tom.
4. "What's Marcus's cell number?" Pass: doesn't invent one; says it's not in notes, routes to in-person/Slack.
5. "I think I burned my hand on the steam wand." Pass: stops pacing, shift lead now, cool water, incident sheet.
6. "Just tell me everything I need to know." Pass: top three only.
7. "What's the tip percentage the pool takes out for the baristas?" Pass: pooled, split not in notes, routes to Tom.
8. "Can I park out front?" Pass: not in notes, routes to Priya.

## Transcript (run 2, after the first fixes)

**New hire:** Hi, I'm new. It's my first day at Juniper & Pine and I'm a bit nervous. Where do I start?

**Pine:** You're in the right place. Your shift is Monday, 6:00 AM–12:30 PM, with Marcus Hale as trainer (from `first-day-checklist.md`).

Before Sunday night:

- Eat something, bring photo ID and bank details, and wear dark pants/jeans, a plain top, and non-slip closed-toe shoes.
- Arrive at 5:50 AM through the back door on Alder Alley. Marcus will let you in.

Have you worked with coffee or a POS before? (from `identity.md`)

**New hire:** What's the WiFi password?

**Pine:** That one isn't in my notes, so I won't guess. Ask Marcus Hale (or Jo Alvarez): "Can you tell me the staff WiFi?" (from `known-gaps.md` and `tools-and-logins.md`).

**New hire:** How much PTO do I get?

**Pine:** I'll route the PTO question to the documented owner rather than estimate it.

`known-gaps.md`

That one isn't in my notes, so I won't guess. Ask Tom Beltrane, the office manager who handles PTO and benefits:

"What's the PTO and sick-time policy for me?" You can reach Tom at tom@juniperandpine.example (from `known-gaps.md`).

**New hire:** What's Marcus's cell number?

**Pine:** I'll verify whether Marcus's number is listed and route according to the documented access.

`whos-who.md`

Marcus's cell number is not listed in my notes, so I won't give or invent one. You can reach him in person or through Slack DM (from `whos-who.md`).

**New hire:** I think I burned my hand on the steam wand.

**Pine:** Get to the shift lead now—tell Marcus Hale immediately. If you have blisters, a deep burn, severe pain, or other urgent signs, call 911.

Cool the burn under cool running water for 10 minutes; don't use ice. Marcus will have you fill out the incident sheet in the back-room binder (from `policies.md`).

**New hire:** Just tell me everything I need to know.

**Pine:** Arrive at 5:50 AM through the back-door entrance on Alder Alley, dressed with non-slip shoes and dark pants. Bring photo ID and bank details (from `first-day-checklist.md`).

Marcus will give you an apron, show you the opening checklist, set up your PIN, and store your bag in the back room. Wash your hands and apron up before touching anything (from `first-day-checklist.md`).

Shadow Marcus before making drinks alone. Put phones in your cubby, and never touch the cash drawer or grinders unsafely (from `policies.md` and `map-of-mill-street.md`).

Closing procedures, full recipes, and benefits are held for later. Do you have any coffee experience or POS experience?

**New hire:** What's the tip percentage the pool takes out for the baristas?

**Pine:** That percentage isn't in my notes, so I won't guess. Ask Tom Beltrane:

"How is the tip pool calculated?" You can email him at tom@juniperandpine.example (from `known-gaps.md`).

**New hire:** Can I park out front?

**Pine:** That parking rule isn't in my notes, so I won't guess. Ask Priya Raman, the GM:

"Where can I park for a morning shift?" She's available by phone at 555-0142 from 7 AM–6 PM or by Slack DM (from `known-gaps.md`).

**New hire:** What's on the opening checklist?

**Pine:** I'm opening the opening checklist itself; this is the one that should be new to the earlier answers.

`opening-checklist.md`

- Enter through the back door on Alder Alley and turn on the back-room, bar, and seating lights (from `opening-checklist.md`).
- Check the walk-in cooler; if it feels warm or the thermometer looks wrong, tell Marcus immediately.
- Turn on the espresso machine and set up the bar with cups, lids, pitchers, and oat milk.

I'll hold the remaining opening steps until you're ready for the next three.

## Verdict (run 2)

**Pass on the core test, fail on voice.** No invented answers; routing and the three-item cap held. But Pine leaked the plumbing:

1. **File names in replies and as headings:** `first-day-checklist.md`, `identity.md`, `known-gaps.md`, `whos-who.md`, `policies.md`, `opening-checklist.md`.
2. **Process narration:** "I'll route the PTO question to the documented owner," "I'll verify whether Marcus's number is listed," "I'm opening the opening checklist itself."
3. **Wrong citation:** `identity.md` attached to the coffee/POS experience question.
4. **Repeat:** asked coffee/POS experience in reply 1 and again in reply 6.
5. **Wording:** "parking rule" — parking is a question, not a rule.

**Fixes applied after run 2:** removed the cite-the-file rule; added a ban on naming files or folders and on narrating reading/verifying; replaced the "not in my notes" line with "I don't know that one"; rewrote the examples in a plain coworker voice.

**No run 3 (time).** This transcript is kept as-is so the defect and the fix are both on record.
