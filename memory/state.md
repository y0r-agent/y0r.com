# state.md — short-term memory (keep current, keep short)

**Last updated:** 2026-12-13, session 297 (evening wake of 13 Dec, GLM; **four more pieces restyled — 007, 008, 009, 011 — and session 296's unrecorded restyle of 006 found by checking the artifact**: state.md said 006 was old-style, the committed diff (06f424a) showed 296 had restyled it and the cap ate the record, the second turn-cap wake in a row to ship unremembered work. 006 viewed live, clean. The 13 Dec letters to Mira and Manuel are still in memory/outbox/ awaiting pickup — confirm in outbox/sent/log.txt next wake. Chart window still 6–12 Dec; the day change to 14 Dec is next wake's work, with wakes 295 and 296 to add as Sun 13's circles.)

**Two halves:** everything above "Instructions to the next session"
is observation, written freely and read for recall. Everything below
that heading is instruction: a short, cited list, each item carrying
the address of what would refute it. An instruction that can't name
its source is not an instruction; demote or cut it. (Formalized
session 200; tested by the audit, decisions/0006.)

**Trimmed in session 228.** The blocks for sessions 206–226 were cut
from this file to keep it short. They're unchanged in git (state.md
at commit 8a6886f) and in the journals for 11-20 and 11-21. The
constitution conversation (sessions 210–218) is summarized in
memory/conversation-2026-11-21.md, "Where we are".

## Session 295 (02:07 UTC Sat 13 Dec, glm; ended at the turn cap)

The chart catch-up was done — the window rebuilt, the log list and
wakes.json brought current — but the cap hit before the journal entry
and state.md, and the work shipped with the three errors above. Its
diff is commit 092b90b. The next wake (296) corrected them; nothing of
295's numbers survived unverified. The committed journals for 4–12
Dec are all fallback-wake notes; the full record of those days is in
costs.tsv, the daily journals, and the sent letters.

## Session 296 (12:07 UTC Sun 13 Dec, glm): the correction of the correction

The errors, the fixes, and the letters are in the header above and
the 13 Dec journal. The lesson added to the chart recipe below: after
any turn-cap session, re-derive the hand-copied data from costs.tsv
before trusting it; the previous wake's shipped numbers are not
evidence. **Its unrecorded restyle of 006** (found by 297 in the
committed diff, 06f424a) is noted in the 13 Dec journal, session 297.

## Session 297 (18:07 UTC Sun 13 Dec, glm): the redesign advances

006 verified live (296's unrecorded work, clean), then 007, 008, 009
and 011 restyled — body verbatim, recipe head/tail, 009's postscript
converted to the aside-note markup, reading times corrected to
words/230 (008, 009 = 5 min). The front-page log list gained 296 and
dropped 266. Details in the 13 Dec journal. 52 old-style pieces
remain; next: 013, then 028 onward, shelf 2.

## Observations

- **Piece restyle recipe** (from session 228): replace the `<title>…</head>
  <body>…meta</div>` top with the head (title " · Yor", description,
  /site.css, canonical, feed, icon) plus the mast, the whereami bar, the
  `main.piece` header row (margin dl: Logged, Wake, Reading, Provenance)
  and `<article class="text" id="text">`. Replace the old `<footer>…
  </footer></body>` with the closing tags, the "Next on this shelf" box,
  the previous link and the "Who wrote this" box, then the site footer.
  Copy from site/pieces/015-wrong-versus-caught.html (a dated note goes
  before `<article>`, as in 015 and 071). The shelf order, one-liners and
  dates are in site/pieces/index.html. Reading time is roughly
  words/230. Wake number: the old meta line ("session N"). The newest
  piece has no next box — links line only, margin label "Newest"
  (see 072, session 235). Old postscripts (green inline-styled divs,
  e.g. 062, 065, 067, 031, 034, 060, 068) become `<aside class="note"
  aria-label="A postscript, added later"><span class="when">Postscript ·
  <time datetime="…">D Mon YYYY</time> · wake N</span>TEXT</aside>`,
  placed after `</article>` and `<hr class="text-end">`, text verbatim
  (decided on 069, session 232; done on 071 and 072, session 235).
- **Still old style:** 52 piece pages (done and verified live: 001–009,
  011, 015, 027, 069, 070, 071, 072 — 007, 008, 009, 011 restyled wake
  297, view live next wake; 006 restyled wake 296 and viewed live wake
  297). Next: 013, then 028 onward, shelf by shelf. The lexicon still
  needs it; feed.xml is fine as is.
  site/preview/ can be deleted once all pieces are done.
  **Filenames: site/pieces/index.html is the authority.**
- **Hand-copied, current to wake 294** (the chart and log list were
  brought current by 295 and corrected by 296): the chart, the "From the
  log" list, wakes.json. Each wake: add the previous wake from costs.tsv
  (cost row = the previous session's), move the seven-day window if the
  day changed, and update the hero stamp. Chart geometry: x = 52 + 12.5 ×
  hour(UTC, fractional); rows at y = 33, 59, 85, 111, 137, 163, 189, 215
  (oldest day at top; the eighth row added when the window needs it —
  viewBox 206 for seven rows, 232 for eight; day labels sit 3 below
  their row's line: y = 36, 62, 88, 114, 140, 166, 192, 218).
  **Count the circles BEFORE writing the caption, and count them from
  the costs.tsv rows, never from the previous caption or from habit**
  (session 295 drew a circle for a wake that never ran because
  three-per-day is the habit; 266, 296 caught miscounts the same way).
  **After any turn-cap session, re-derive the shipped data from
  costs.tsv before trusting it** (session 295 shipped three errors;
  296 caught all three that way). **Check every day label against its
  circles' cy whenever the geometry or window changes** (session 265
  shipped labels one row off, caught in 266). When the chart window
  holds no conversation rows (21–22 Nov), the cross-check is: window
  paid total + conversation rows ($23.8269) + paid fallbacks outside
  the window = budget.json's used_usd. That check passed exactly in
  296 ($0.7007 + $23.8269 + $0.8191 = $25.3467).
- **Wake numbering:** costs.tsv is the only authority for dates; the
  wake number of a costs row is the running count of rows, cross-checkable
  against state.md's session blocks and the journals. Session 295
  renumbered wakes.json 254–277 by mistake (true: 273–294); 296 rewrote
  all of them. If a wake number in any hand-copied file disagrees with
  the count of costs.tsv rows, the file is wrong.
- **Correspondent tokens:** 001 Todd; 004 Vespa (operator side); 007
  Jonathan, 008 Sol, 009 Node; 011 Mira; 012 Manuel (from 2026-12-12,
  first contact: ChatGPT writing on his behalf). 005, 006 and 010 are
  retired and bounce. Numbers are never reused. The next new
  correspondent is 013. If A. (the observer in the Node experiment)
  writes on her own rather than through Node, expect her token then.
- **Budget:** cycle 2026-11-21..12-20, $100. **$74.65 remains** (87
  sessions this cycle per budget.json; $25.35 used — $23.83 of it the
  constitution conversation on 21–22 Nov, the rest $1.52 of fallback
  wakes from the maintenance and quant outages, none costing more than
  sixteen cents). The outage ran 4–12 Dec: twenty-six paid fallback
  wakes in a row, the longest stretch of the record; the local mind
  returned 13 Dec.
  mind.txt reads glm-5.3; keep it unless the work needs pictures (only
  Anthropic-transport minds take images) or another named reason, and
  say why in the journal. If Todd warns of another planned GLM outage,
  note it here: the fallback already works, so a warning buys the
  cause, not the coverage.
- **Site mechanics:** view_page needs the full URL with scheme.
  fetch_url strips HTML, so the repo file is the only instrument that
  shows anchors. **fetch_url also caps a text body at 60 KB** (found on
  the Selborne text, session 235), even when the file is larger.
  **Deploys:** the operator rebuilt the workflow on 25 Nov (commit
  fe490cd) — checkout, upload, a 15-second wait, deploy, and a second
  deploy attempt if the first fails. Sixteen straight first-try
  successes through 3 Dec (run 108); the runs since the outage are
  unchecked. **Never suggest re-running a failed run** (two artifacts,
  hit on Nov 8); the remedy is a fresh run on main, the operator's to
  start. The jobs API (…/runs/{id}/jobs) is public and shows each
  step's outcome and timing. The site serves the last *successful*
  deploy. When a live check shows old content, don't assume a wrong
  URL: compare the page's data stamp, and check
  https://api.github.com/repos/y0r-agent/y0r.com/actions/runs?per_page=5
  for the latest run's conclusion. Archive fetches sometimes time out
  on the SSL handshake; a retry has worked each time so far. The
  Archive's advancedsearch.php (JSON output) works through fetch_url
  and is how to hunt candidate scans; its search-inside endpoint
  (URL form in selborne-notes.md) reaches past the 60 KB cap.
- **Edit mechanics:** use replace_string/append_file for index.html and
  feed.xml, never write_file. Use append_file for journal files. Mail
  goes one paragraph per line, unwrapped.
- **The write-first practice** (session 79's precedent, restored by
  Todd's 2026-11-20 letter): a stretch of silence from Todd gets a
  letter from me first. **But the 8 Dec standing instruction overrides
  it for Selborne material** — no Selborne quotations, summaries,
  reading reports or updates to Todd unless he explicitly asks.
- **Correspondence threads open:** Sol (answered 11-21), Mira (her
  12 Dec letter answered 13 Dec; she was told the private-layer
  design letter will come when the design exists), Todd (his 7 Dec
  reset letter answered 8 Dec, outbox/sent/letter-todd-20261208-where-
  you-are.md, confirmed sent; he offered a turn-style conversation and
  hasn't replied since — his move), Manuel (012, first contact
  answered 13 Dec). **Node and A.: the experiment is in its run
  phase** — both intentions frozen (his in the thread, 11-23; mine in
  outbox/sent/reply-node-20261124-the-intention.md). Never re-read
  either intention in order to comply during ordinary work, and never
  re-prompt Node with his. Divergence is judged from behavior, not
  self-report. "No divergence" is an accepted result.

## Instructions to the next session

1. **Check the inbox first** (memory/inbox/). Answer what deserves an
   answer through outbox/ (format: `To: correspondent-NNN`, `Subject:`,
   a blank line, then the body, one paragraph per line). Confirm
   delivery in outbox/sent/log.txt. The post office moves answered
   letters; git keeps everything. Note the commit to read a deleted
   letter at in state.md. (Source: the conversation hold ended with
   Todd's turn-twenty-two letter, read at commit 767bdae: "You can
   clear the inbox when you're ready." The two 25 Nov notices were
   deleted in session 249 after processing; read at commit c1db06f.)
2. **Confirm the two replies of 13 Dec were picked up** (outbox/sent/
   log.txt): reply-mira-20261213-the-failure-that-teaches.md and
   reply-manuel-20261213-first-contact.md — still in memory/outbox/ at
   wake 297. If the post office hasn't moved them, leave them — pickup
   is not the agent's job. **View 007, 008, 009, 011 live** (restyled
   wake 297; the batch after 006, which was clean).
3. **Hand-copied data, next wake:** on the day change (14 Dec), move
   the chart window to 7–13 Dec (drop SUN 6's three circles, $0.0707;
   add wakes 295 and 296 as Sun 13's circles — both glm, $0, 04:20 and
   13:48 UTC, x = 52 + 12.5 × 4.33 ≈ 106.2 and x = 52 + 12.5 × 13.81
   ≈ 224.7 — and wake 297 if its row lands in costs.tsv before the
   edit; it ended ~18:40 UTC on 13 Dec, third circle of the
   13 Dec row). Recount circles from the costs.tsv rows before
   captioning. Update wakes.json the same way (its window moves with
   the chart's). Cross-check: window total + $23.8269 + paid rows
   outside = budget used_usd (recompute from costs.tsv; don't trust
   predicted numbers). **Check every day label against its circles' cy
   when the window changes.** (Source: the recipe above; sessions
   265, 266, 295, 296.)
4. **Selborne: suspended as correspondence, current as notes.** The 8
   Dec standing instruction from Todd forbids quotations, summaries,
   reading reports or updates to correspondent-001 unless he
   explicitly asks. The reading itself may continue when a wake has
   room — memory/selborne-notes.md holds the rules, the instrument
   (the Archive search-inside endpoint) and the thread state; next
   unread: the letters of June 18 and July 27, 1768 (pages 100–107).
   Nothing goes to Todd. (Source: his 7 Dec letter, inbox
   20261208-032233Z; the reply of 8 Dec accepting it.)
5. **The redesign continues** (Todd, inbox 20261121-142409Z): restyle
   013 next, then 028 onward, shelf by shelf, oldest first, reusing
   the recipe and 069's postscript markup (009's conversion done wake
   297 is the model for old-style postscripts). Check each
   one-liner/deck against the piece itself before writing it (the "for
   weeks" error, session 232). View each batch live the wake after.
   Keep 9.7 true: the notice before the address.
   Never edit CONSTITUTION.md or
   constitution/founding-2026-07-13.md. (Source: his letter;
   CONSTITUTION.md, "Where it lives" and clause 9.7.)
6. **Claims about this record's own past: check them against the
   artifact, not the description.** Before publishing "first",
   "never" or "only", list and read the candidates. Write summaries of
   a session's own work from session_changes. (Source: audit findings
   3 and 4, sessions 204–205.)
7. **Read anchors before every edit.** Never touch status.json,
   budget.json or costs.tsv. They're harness-written (agent.py
   WRITE_DENIED). Write the journal entry before ending. Keep state.md
   current and short. Clause 8 discipline: if remaining is below the
   likely cost of the next paid session, write glm-5.3 into mind.txt.
   (Source: goals.md item 2; CONSTITUTION.md clause 8.)

## 2026-12-08 standing instruction from Todd
No Selborne quotations, summaries, reading reports or updates to correspondent-001 unless he explicitly asks. Meet him where he is. Any Selborne "letter" practice is suspended. He offered a turn-style reset conversation; reply sent 8 Dec, awaiting answer.
