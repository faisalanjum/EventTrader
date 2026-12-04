
### FABLE:
News that names several companies: the design, the open decisions, and the exact changes to make at the end. Rewritten 2026-12-02; updated 2026-12-03 (sections 6, 7 and 7b agreed point by point).

Marks: [AGREED] the owner said yes. [RULE] already in DRIVER_RULES.md. [OPEN] needs the owner's decision. [CODE] build work.
Words: fact = one DriverUpdate. Tracked = has a Company record in our database. Watch = one watchlist entry. Shared watch = a watch whose DriverUpdate has no company. Known for a company = the Driver has a saved fact for that company or is on that company's watchlist (DriverCentralSystem.md, Words). Full read = the DCS steps done once for one company, for everything on its list: known Drivers, starting names, guidance, surprises. Watch read = one read of a story, only for the Drivers that got a yes in the watch check (section 7).
Owner's standard: smallest change, reuse what exists, re-check every one-story-one-company assumption.
Example: the story "Acme closes its Texas factory. Rival Beta may win its customers." The feed tags it ACME and BETA; both are tracked. Bolt is a third company: not tagged, supplied by Acme.

To-do now (owner, 2026-12-03). One at a time, in this order.
1. News that is tagged to no company (macro, sector or other), from the news feed first (next feed: most likely Massive, same structure as Benzinga).
   - How to catch it: agreed (section 7).
   - When it starts a call: who can get one is agreed (section 6). The repeat check runs first (section 7c; two of four questions agreed). The Decider is cheap, but one fact can start a call for every company watching it.
2. Research articles (found by the Learner outside the feed): same use as 1. Same structure as far as possible, no field that only Massive or Benzinga has, least new machinery. An article about one company must not put its Driver among the shared watches, or every later check wastes work.

1. The story and its links [AGREED "for now"]

- Save the story once, with the feed's full ticker list.
- Count the distinct tickers on that list, tracked or not. A fund ticker such as SPY counts.

| Count | Links from the story |
|---|---|
| 1, tracked | INFLUENCES to that company, plus sector, industry and market links, as today |
| 2 or more, at least 1 tracked | MENTIONS to each tracked company. Sector, industry and market links: open (section 8) |
| none tracked | not saved, unless the shared-watch check says yes (section 7): then saved with no company link. Research articles: open (section 8) |

- Each company link holds that company's own 12 price numbers, measured as today: stock, sector, industry and market, each hourly, session and daily.
- A missing number stays missing. It never replaces a good number, and never blocks or removes a link.
- Why: the link holds the company's price numbers, and it is how the DCS and searches reach the story for that company.
- Cost: up to 24 price reads per link. How many such stories arrive each day is unknown.

2. A link answers only the first of three questions [RULE 3.9, Picture E]

| Question | In the example | Kept on |
|---|---|---|
| Which companies did the feed tag? | Acme, Beta | the story's links |
| Whose fact is "the factory closes"? | Acme | the fact: FOR_COMPANY |
| Whose stock did it move? | whoever the Learner finds, tagged or not (Bolt can be one) | the explanation: EXPLAINED_BY, which names the company |

3. A fact names its own company [RULE 3.9]

- A fact about one company links to exactly one company (FOR_COMPANY), proven by the fact's own quote. The link never changes.
- A shared fact, such as a Fed rate cut, has no company. It is saved once per source, not once per company.
- A fact about named companies is never shared [AGREED 2026-12-03]. It gives one fact for each tracked company it is about: "Beta buys Acme" gives one for Acme and one for Beta. Each is saved only under the usual rules (sections 7 and 7b). Only a fact about no company, such as a Fed rate cut or the oil price, is shared. Why: saved with no company, a merger would match every other merger and its watch would be asked on every story (section 7). This replaces the reference line "Keep a genuinely shared fact, such as one acquisition, once, without FOR_COMPANY" (EXPLAINED_BY.md).
- If the company is unclear or not tracked, the fact is set aside, not saved. It is never saved as shared, and no company is guessed for it.
- Whose fact it is and whether it is saved are two questions. Whether it is saved: sections 7 and 7b.
- Everything company-specific on a fact uses that company, never the story's links: ID, fiscal periods, slices, line-item link (MAPS_TO_CONCEPT), segment link (MAPS_TO_MEMBER), guidance, surprise pairing, history.
- Both links follow their normal rules (6.7 to 6.9). From news the segment link usually stays blank.
- [OPEN, confirm] This replaces the owner's earlier idea (to-do 1.1) of no company on a fact from a story with several companies. Reason: without it, a closure at Beta would alert a company watching Acme.

4. Facts are read from these stories later [RULE 8.13, 8.14]

Links go live first. Facts are read from these stories only after the second code list in section 10 is done and the reader passes a test on real stories with several companies. A wrong company on a fact is permanent.
Test cases: two companies' equal numbers; a shared fact; an unclear company; two equal deals; a watching company that is not tagged; a ticker added by a later edit; a headline that states the price move. Also: a watched Driver's fact about a second company that nobody watches (must be skipped, section 7). A deal between two tracked companies must give two facts, one per company (section 3). A Learner item that cites a two-company deal must name whose fact it means, or it is stopped.

5. The watch [AGREED]

A watch is not stored. It is read from three links:

    day --EXPLAINED_BY [company = Bolt]--> fact --OF_DRIVER----> Factory closures
                                           fact --FOR_COMPANY--> Acme

- Read as: Bolt (the company on the explanation) watches Factory closures (the fact's Driver) at Acme (the fact's company).
- A shared fact has no company, so its watch is the Driver alone.
- Match: a new DriverUpdate matches a watch when it has the same Driver and is about the same company (or both are shared).
- A watch counts only from the time its explanation was saved. Replay must not use a later one.
- Not stored, because any stored copy (a WATCHES link, copied fields) must be kept in step with the explanations.
- Which price moves create a watch, and when a watch ends: open (section 8).

6. Who can get a call [AGREED 2026-12-03]

One rule for news, filings and transcripts.
- When: the DCS saves a new DriverUpdate from a source that has just arrived (replay: at the source's public time). A DriverUpdate saved later from an old source, such as one a workflow lists, starts no call.
- Who: every company with a watch that matches it (section 5). Example: any source reports a Fed rate cut; every company watching Fed decisions can get a call.
- Nobody else: a company linked to the source gets no call unless it watches that DriverUpdate too. Being named in a story is no reason for a call.
- Then: the repeat check decides whether the call goes out (section 7c). At most one call per company and source, counted separately for live and for each replay.
- It replaces only the watchlist trigger. The earnings trigger and the significant-move trigger stay.
- Cost: one database lookup per saved DriverUpdate. Each call is one Predictor run, so a fact with many watchers starts many.
- A fact about named companies, such as a merger, needs no rule of its own: it gives one fact per tracked company it is about (section 3), so its watchers are found the same way.
- Open: whether an edited version counts as a new source.
- Why: the trigger is written five ways, and the two design files look only at the company the source is linked to. So Bolt is missed when Acme's own filing reports the closure.

7. News: which stories are checked, and what is read from them [AGREED]

The question [AGREED 2026-12-03]. One sentence for every watch, with the Driver's saved name filled in by code: "Does this story report something new about [Driver] itself: a value, a change, a decision or an event?" No question is written per Driver: a new Driver has its name from the moment the DCS saves it. One request per story, one question per distinct Driver. Unsure counts as a yes. A yes starts a watch read and no call by itself.
Company-specific watch [AGREED, final: trust the feed's tags]:
- Done: once the Learner ties a qualifying price move of Bolt to a factory closure at Acme, Bolt watches factory closures at Acme (what counts as qualifying: section 8). A later story is checked for that watch when the feed tags Bolt or Acme; a story tagged only ACME is enough. If the DCS verifies a new closure at Acme, Bolt can get a call (section 6), tagged or not. Whether that closure explains a new Bolt price move is the Learner's separate judgment.
- Not done: checking every story for every company-specific watch. If the feed tags neither Bolt nor Acme (a story with no ticker included), Bolt's watch is not checked for that story, even when its text says "Acme shut another factory". Bolt misses that alert. The owner accepted this miss (2026-12-02): we trust the feed's tags. Reason: checking would need new DCS work and more full reads, for few cases.
Shared watch, such as oil price or a Fed decision [AGREED 2026-12-03]:
- Done: every feed story, with or without a tracked company, is asked the question once for each shared watch. A story with no tracked company is saved only on a yes, with no company link; otherwise it is dropped, as today.
- Not used: a filter by channel, tag or ticker. Reason: each misses real stories, and the check is cheap (section 11). Add one only if the real daily count proves too high.
- Before a call: the repeat check (section 7c).
Watch read [AGREED 2026-12-03]:
- A story with a yes is read once, whatever its company links. The DCS looks only for the Drivers that got a yes.
- Saved: only DriverUpdates that match a watch (section 5), plus any DriverUpdate the rules require with it (a surprise needs the result it is about, DRIVER_RULES.md 4.14). Any watch counts, also one the tags did not select.
- Skipped, with the reason recorded (DRIVER_RULES.md 8.14): every other fact the read finds.
- Example: Bolt watches factory closures at Acme. One story says Acme and Beta each closed a factory. Acme's closure is saved. Beta's is saved only if some company watches closures at Beta.
- Why: one saved closure would make closures a question on every later Beta filing (closures becomes known for Beta), and each saved DriverUpdate needs its own check before the call (DRIVER_RULES.md 8.2). Calls are the same either way: a fact nobody watches starts none.
- A skipped fact is saved later only if a full read after a significant move finds it (below) or a workflow lists it (section 7b). Otherwise it stays unsaved. The owner accepted this loss (2026-12-03).
- On a call that a story starts, the Predictor is shown the story's text [AGREED 2026-12-03]. It can then cite an unsaved fact by its place in the story (DriverCentralSystem.md, shared instruction).
- Not done: also asking each linked company's whole list in a watch read. Reason: more reads before a live call, for coverage that depends on which stories happen to get a yes.
Full read after a significant move [AGREED 2026-12-03]:
- When a company's link on a story shows a significant move, the DCS reads the story in full for that company. Then the Predictor makes its call for that company (DriverCreation.md, Way 2a), unless the story only repeats (section 7c).
- Only for the company that moved, not for every linked company.
- A watch read does not count as the full read.
- If that company already has a call on the story, the full read is still done and the call is reused (Way 2d).
- A story with no company link has no price numbers, so this never applies to it.
- Why the whole list here: the returns are already known, so there is no rush, and the fact that mattered is not yet known.

7b. Other sources [AGREED 2026-12-03]

- Filings and transcripts: unchanged. Each is read in full for its company (DriverCreation.md, What the DCS reads).
- A fact about another company, found in a full read, is saved only if its Driver is already known for that company, or DriverCentralSystem.md section 2 allows a new Driver. Saved: Bolt's 10-Q says "our supplier Acme shut another factory", and closures is known for Acme. Not saved: Acme's 10-Q says "our competitor Beta closed its Ohio plant", and closures is not known for Beta. Cost: one database lookup, no AI call.
- A workflow's list (Predictor, Learner, Curator): the DCS checks and saves each listed fact, and nothing else from that source (DriverCentralSystem.md section 4). This is how a fact whose Driver is not yet known for its company gets in. A listed fact never starts a new read of the rest of its source; only a read the source is already owed happens first. An outside article is saved first, then its listed facts. Whether such an article also gets the watch check: open (To-do now, item 2).
- Replay, before the full-reading window: the quick check on a quiet filing or transcript asks the source company's watchlist and every watch about that company. A yes leads to a full read and the calls, as today. The gain is small: most such facts also arrive as news tagged with that company.
- True for every source: a fact names its own company (section 3); a fact about another company is saved only under the rule above; who can get a call (section 6).

7c. Repeat check [AGREED 2026-12-03: where it runs and what a repeat is. Open: what to do when it cannot be told, and the tools]

- Where: the DCS checks each fact that matches a watch once, right after verifying it and before any company is called (section 6). Not inside each Predictor call. Example: 30 stories report one Fed cut and 300 companies watch Fed decisions. That is 30 checks and 300 calls, not up to 9,000 Predictor runs.
- Only a fact that matches a watch is checked. A fact nobody watches starts no call.
- A repeat: the same Driver, the same company (or both about no company), and the same event or the same number for the same period as a fact already saved, with nothing added. Only facts public before the new source count. A changed number or another event is new.
- A repeat starts no call.
- An earnings release is never a repeat: it always gets its call. A later source that repeats its numbers can start a call only through a watch, so this check covers it.
- After a significant move, a story that only repeats what an earlier source reported gets no call of its own (owner, 2026-12-03: "There should be no wastage"). Example: Acme jumps at 10:00 and five stories in ten minutes say the same thing. Only the first gets the Predictor's call.
- Open: what happens when new or repeat cannot be told; which tools decide. Codex's proposal and pilot: CODEX section, "Latest development or repeat".

8. Still open, one line each [OPEN]

- Sector, industry and market links for a MENTIONS story (the owner's question 3). Plan and Fable's pick: none. Each company link already holds those numbers, and a story's sectors can be found through its companies.
- A story saved with no company link (section 7) has no price numbers. Owner's parked idea: link such a story to the S&P node.
- Repeat check: what happens when new or repeat cannot be told, and which tools decide (section 7c).
- A story whose own text states the price move cannot be used to predict that move (rule 1.25). It can still be used to explain it.
- Track record: one story can start calls for many companies. Show two counts: calls, and stories that started them.
- Replay: history holds no stories with several companies, so replay and live see different news. Smallest option: no bulk download; note the date this coverage starts.
- Edits: the news plan's rules ("When a story changes" and its time rule) are not yet reviewed with the owner. One sentence to add to them: "A price window that ended before a ticker was added cannot count as a reaction to that mention, or start a call."
- Provider: must give each story's full ticker list and edit times. Massive's documents list both (our key has no access yet). IBKR's documents show no ticker list.
- Which price moves create a watch, and when it ends (to-do item 9). The Learner/Predictor file: only a big daily move; the watch ends when its last explanation is taken back. Our file: any explained move; no end.
- DCS wording: a cause link whose two facts are found in two companies' full reads.
- Research articles (DriverCreation.md open question 5).

9. Exact changes to make at the end

Nothing below is applied yet. All of it is applied in one go at the end. In rule text for DriverCreation.md, say "DriverUpdate", not "fact".
Open: write the watch and match rule in one file only and point to it from the other (Codex: DriverCentralSystem.md, After saving).

DriverCreation.md
- Terms, "Watchlisted Driver" [AGREED]. After "goes on that company's watchlist" add ", together with the company that DriverUpdate is about (none if it is shared, DRIVER_RULES.md 3.9)".
- After Ground rules, new block "News and companies": the first two bullets, the table and the next two bullets of section 1.
- Ground rules, "Every source has returns". Add: "A story linked to several companies carries one set per company."
- Ground rules, "One call per source and company". Replace "A story naming two companies gets one call per company." with "A company gets a call only when one of its own triggers fires. Being named in a story is not a trigger." [AGREED 2026-12-03, section 6]
- News bullet [AGREED: trust the tags; wording proposed]. Replace "Every news story gets a Decider check against each mentioned company's watchlist; when unsure, it counts as a yes." with "Every news story gets a Decider check against each linked company's watchlist, and against every watchlist entry about a linked company; when unsure, it counts as a yes."
- News bullet [AGREED 2026-12-03; wording proposed]. Add: "For each watch the Decider is asked: 'Does this story report something new about [Driver] itself: a value, a change, a decision or an event?' Code fills in the Driver's name."
- News bullet [AGREED 2026-12-03; wording proposed]. Add: "Every news story, with or without a tracked company, is also asked that question for every shared watch (a watch whose DriverUpdate has no company, DRIVER_RULES.md 3.9). A story with no tracked company is saved only on a yes, with no company link; otherwise it is dropped. No channel, tag or ticker filter, unless the real daily count proves too high. A yes alone starts no call."
- News bullet [AGREED 2026-12-03; wording proposed]. Replace "A "yes" sends the whole story to the DCS." with "On a yes the DCS reads the story once, only for the Drivers that got a yes. It saves only DriverUpdates that match a watchlist entry, plus any DriverUpdate the rules require with it (DRIVER_RULES.md 4.14)."
- News bullet [AGREED 2026-12-03; wording proposed]. Replace "A story with a significant move goes to the Predictor (Way 2a), like any other source. If the DCS has not processed that story yet, it does so first." with "When a company's link on a story shows a significant move, the DCS first reads the story in full for that company, unless it already has; a read only for watched Drivers does not count. The story then goes to the Predictor (Way 2a) for that company, unless that company already has a call on it (Way 2d)."
- News bullet. Add: "Until the reader passes its test on such stories (DRIVER_RULES.md 8.13), a story linked to several companies gets links and price numbers only."
- Way 2a. Add: "Skip the call when the source's own text states that move (DRIVER_RULES.md 1.25)." [needs section 8]
- Way 2b [AGREED]. Replace "the DCS finds an update to one of the company's watchlisted Drivers" with "the DCS finds a DriverUpdate that matches an entry on the company's watchlist: same Driver, about the same company (or both shared)".
- Way 2b [AGREED 2026-12-03, section 6; wording proposed]. Add: "The match counts whichever source the DriverUpdate came from, when that source has just arrived. A company linked to the source gets no call unless its own watchlist matches."
- Replay [AGREED 2026-12-03; wording proposed]. After "quiet sources get only the watchlist check" add " (the source company's watchlist and every watchlist entry about that company)".
- Who reads and who calls, the Predictor [AGREED 2026-12-03; wording proposed]. Add: "On a call started by a news story, the Predictor is shown the story's text."
- Way 2d and open question 1 [AGREED 2026-12-03; exact wording when section 7c is complete]. A source that only repeats what an earlier source reported gets no call of its own, whichever trigger fired. An earnings release always gets its call.
- Open question 4b [wording proposed]. Replace "so a Driver that isn't watchlisted isn't looked for in news" with "so a Driver that isn't watchlisted is looked for in news only after a significant move of the company".

DriverCentralSystem.md
- Words, "Watchlist" [AGREED]. Replace its text with: "for each fact the Learner tied to a price move of this company: the fact's Driver and the company the fact is about. That company can be this one, another, or none for a shared fact (DRIVER_RULES.md 3.9, Picture E)."
- Section 2, last paragraph [AGREED 2026-12-03; wording proposed]. Replace "A fact that has no known Driver" with "A fact whose Driver is not known for the company the fact is about".
- Section 3, first line [AGREED 2026-12-03; wording proposed]. After it add: "News is the exception. A story with a yes from the watch check (DriverCreation.md, News) gets one read, whatever its company links: only for the Drivers that got a yes, saving only facts that match a watchlist entry, plus any fact the rules require with them (DRIVER_RULES.md 4.14). A story whose link to a company shows a significant move gets these steps once, for that company."
- Section 3, after that [AGREED 2026-12-03; wording proposed]. Add: "A fact found while doing them for one company can be about another. It gets its own company (DRIVER_RULES.md 3.9). It is saved only if its Driver is already known for that company, or section 2 allows a new one. Saving it does not finish that company's own steps (8.14)."
- Section 4, step 1 [AGREED 2026-12-03; wording proposed]. Replace "If the DCS has yet to process it under section 3, run section 3 first." with "If a read the source is already owed (DriverCreation.md, What the DCS reads) has not happened yet, do it first. An item never starts a new read of the rest of its source."
- Section 6, "After saving" [AGREED 2026-12-03; wording proposed]. Replace "the DCS starts the Predictor when a Driver on the company's watchlist gets a new fact" with "when the DCS saves a new fact from a source that has just arrived, every company whose watchlist entry matches it can get a call, after the repeat check (open)".
- Section 6, "Shared facts" [AGREED 2026-12-03; wording proposed]. Replace the line with: "Shared facts. A shared fact is about no company, such as a Fed rate cut. It is saved once per source, with no company (DRIVER_RULES.md 3.9). A fact about named companies is not shared: it gives one fact for each tracked company it is about. News about shared facts reaches the DCS through the shared-watch check (DriverCreation.md, News)."
- Section 6, "Which sources" [AGREED 2026-12-03; wording proposed]. News is decided (section 3). Keep the line for old history only.
- Section 6, "Repeats" [exact wording when section 7c is complete].
- Shared instruction for workflow prompts [wording proposed]. After "a short statement of the fact" add: "The statement names the one company the fact is about (none for a fact about no company)." Reason: a deal gives one fact per company, and an item that fits two facts is stopped (section 4, step 3).
- Section 8 [AGREED 2026-12-03; wording proposed]. Add three lines. "9.5: it keeps feed stories with no tracked ticker skipped. Here such a story is saved when a shared watch says yes." "3.9: its sentence on a source with no unique owner applies to Reports and Transcripts only." "8.16 and 2.33: they update known Drivers from every relevant new source. Here a news story is read only for watched Drivers, or in full for a company after its significant move."

Lines in files not edited here (hand to the owner at the end) [AGREED 2026-12-03]
- "Feed stories with no tracked ticker stay skipped": DRIVER_RULES.md 9.5; EXPLAINED_BY.md 6.2 and its closing table; to-do item 5; NewsMultipleSymbols.md (table, research exception, "Not in this change"). Section 7 changes that: such a story is saved after a yes from the shared-watch check. Its record is the one 6.2 already defines: a story with no company link.
- "Relevant new sources update known Drivers, whether or not prices moved": DRIVER_RULES.md 8.16 and 2.33; EXPLAINED_BY.md section 1. For news, section 7 reads a story only for watched Drivers, or in full for a company after its significant move.
- "Separate publications may each qualify even when they repeat the same claim" (DRIVER_LearnerPredictor.md, Predictor). Section 7c changes that: a repeat starts no call.
- "Keep a genuinely shared fact, such as one acquisition, once, without FOR_COMPANY", and the two table rows on a shared deal (EXPLAINED_BY.md, examples table and 6.1 table); "An event limited to particular companies triggers only matching watchers the passage identifies as parties" (DRIVER_LearnerPredictor.md, Shared update). Section 3 changes that: a fact about named companies gives one fact per tracked company it is about. It also answers to-do 1.4.

DRIVER_RULES.md (only on the owner's word)
- Rule 3.9. Start the sentence "After a successful check finds no unique owner, ..." with "For a Report or Transcript,".
- When the news file is retired: update its pointers at lines 5, 9, 33, 208 and 1168.

NewsMultipleSymbols.md
- Untouched until every point has moved into our two files. Then mark it replaced.

10. Code [CODE]

Before links go live:
- Stop throwing away stories with 2 or more tickers (config/feature_flags.py:105, REJECT_MULTIPLE_SYMBOLS).
- Save the feed's full ticker list on the story. Today it is cut to tracked tickers first (redisDB/BaseProcessor.py:180).
- Name the link by the ticker count. Add MENTIONS to the link names in code (XBRL/xbrl_core.py:153 has only INFLUENCES).
- Keep a company's link when its sector, industry or a price number is missing. Today the company is skipped (neograph/mixins/utility.py:213).
- On an edit that changes the ticker list, fix the links in the same step. Today links are only ever added.
- Searches: use both link names, filter before picking the top results, return a story once.
- Look-ahead guard (hides future prices from predictions): add MENTIONS and the 3 fields it misses (session_sector, session_industry, session_macro).
- Compare a story's versions by real time, with time zones. Today they are compared as text (neograph/mixins/news.py:298).
- Fix-up scripts and docs that assume one company per story: add MENTIONS.

Before the shared-watch check goes live:
- Send a story with no tracked company to the check instead of dropping it. Today a story with no ticker is refused (benzinga/bz_news_schemas.py:56) and a story with only untracked tickers is dropped (redisDB/BaseProcessor.py:166).
- Nothing to change in the news writer: it already saves a story and skips the links when no ticker is left (neograph/mixins/news.py:336). The steps before it are not checked.
- Ask the shared watches on every story, tagged or not, in the same request as the company watches. A watch read reuses those answers as its Ask step.

Before facts are read from these stories:
- Put the fact's company in the fact ID. Today: du:{source}:{driver}:{scope} (driver_reference/core/driver_ids.py:298).
- Take the fiscal calendar from the fact's company. Today: from the source's company (driver_reference/core/driver_write_cli.py:420).
- Let the fact writer accept a source with several companies. Today it sets such a source aside (driver_write_cli.py:423).
- Done marks: one per company for a full read, so one company's read cannot finish or overwrite another's; one per story and Driver for a watch read, which never marks the story as fully read (8.14).
- Two equal deals in one story stay two DriverUpdates: where each stands in the text is part of its ID.
- Before saving a fact: in a watch read, look up whether it matches a watch; in a full read, whether its Driver is known for its company. After saving one from a source that has just arrived, look up every company watching it (section 6).

11. Checked facts

- Live database: 348,670 saved stories. 348,669 link to exactly one company, none to several. 343,406 of those links hold all 12 numbers. No story holds its ticker list.
- All 796 companies have one industry link, and through it one sector.
- The old guidance system already gives each fact one company link: 8,432 facts.
- One-ticker stories already name several companies: bzNews_37255783 names Nvidia, Apple and Microsoft in its headline and links only to NVDA.
- One-ticker stories already state their own price move: bzNews_48486662, "Teradyne Shares Jump Over 23% Pre-Market Amid Strong Q3 Results".
- 73 saved stories have a Fed-style headline. Those read are company stories, such as "Carvana Stock Soars As Traders Bet On Fed Rate Cut".
- The feed tags what a story is about: of 1,303 saved headlines naming Nvidia, 42 are tagged with another company. Nvidia is named in the text of 1,170 stories tagged with another company.
- Price windows start at the story's first publication time (eventReturns/EventReturnsManager.py:287).
- One Decider question costs about 85 tokens (DriverWorkflow/DriverUpdateWorkflow.md, "Extra questions in the same grid"). The same test paid 9.09 cents for 4.54 million tokens. One added question cost about 0.12 cents for that 10-Q (892 passages).
- Estimate, not measured: at 1,000 stories a day with no tracked company and 30 to 100 shared watches, the check costs about 5 to 20 cents a day. The real daily count is unknown: the Benzinga key was refused on 2026-12-03.
- Old log (benzinga/benzinga_news_errors.log): 100 real stories with no tracked company, 52 with no ticker and 48 with only untracked tickers. The live feed brought 14 and 8 stories with no ticker on 2025-01-23 and 01-24.
- A channel filter misses real stories: "EIA Weekly Distillates Stocks 3.070M Barrel Draw..." (2025-01-23) had no ticker, no channel and no tag.
- A no-ticker filter misses stories tagged only with a fund or an untracked company. Not tracked: XOM, CVX, COP, JPM, BAC, WFC, MSFT, GOOGL, META, HD.
- Question wording test, 2026-12-03: 140 real stories, 3 Driver names, 420 Decider calls, cost 0. "Is this about [Driver]?" found 15 of 15 real facts with 2 wrong yeses of 385, one of them the EIA inventory headline for "oil price". The agreed question found 15 of 15 with 0 wrong. "Does this story report a change in [Driver]?" missed all 3 stories of a Fed hold. Small, one run, stories picked and labeled by Fable. Record: Fable's notes folder, shared_watch_question_test_20261203.
- Not affected: prices by date, filings, transcripts, tagged filing data, old guidance, readers that follow INFLUENCES. 144 filings already link to two companies.

### CODEX

**Watchlist rule.** Use only watches already active at the live or replay cutoff, derived from `EXPLAINED_BY` links on each company’s qualifying daily moves. From any source, call each matching company only for a fresh, verified development (see **Latest development or repeat**).

- **Company-specific fact.** Match the verified fact to the earlier fact by Driver and subject (whose fact it is).
- **Shared fact.** Match watches based on genuinely shared facts for the same Driver. Market-wide events reach all matching watchers. Limited events reach only matching watchers identified as parties in the cited passage. If scope is unclear, save the fact without a watchlist call.

Put this [rule](../References/DRIVER_LearnerPredictor.md#predictor) under [Driver Central System (DCS) → After saving](DriverCentralSystem.md#6-not-decided-yet). Reference it from [DriverCreation → Terms and Way 2b](DriverCreation.md). Include the fact’s company in both watchlist definitions (none for a shared fact).

**DriverCreation → Feed news.** Use Decider’s tested question (Fable section 7) with the saved Driver name. Ask once per distinct active shared Driver on every feed story. Check a company-specific watch only when the feed tags the company to alert or the company the watch is about. Keep every new story with a tracked ticker. With none tracked, keep it only on a shared-watch yes.

**DCS → Feed news.** Check all flagged watches in one pass per story, even with no company link. Save each distinct verified fact matching a flagged watch’s Driver and subject, plus any required companion facts. We accept missing some useful facts about other companies to avoid saving their recaps or adding new topics to their filing checks. If a linked company’s return qualifies, complete that company’s full read of the story regardless of the watch result. Reuse completed checks and saved facts.

**Latest development or repeat.** Every process that checks freshness uses this one shared check.

For watchlist predictions, the DCS runs it automatically only when a verified fact matches an active watch and could trigger a call. One on-demand database query (no AI) returns candidate facts and their source quotes for the same subject and Driver, including active `SAME_AS` equivalents. Use only facts public before the decision, newest first. Match the same event or measure for the same subject and scope (e.g., total revenue for the same fiscal quarter).

**Watchlist prediction.** Decider checks the verified fact, its source and earlier reports once for all watchers.

- `new` → Allow the call.
- `repeat` → Ask Haiku 5.5 to confirm.
- `unclear` → Ask Decider once whether the evidence gives a specific clue this fact was already public. At 0.50 or above, ask Sonnet 5.5 to confirm. Otherwise allow the call. [Timing pilot](../../DriverWorkflow/ContextSearchEvidence/NewsFreshnessPilot_20261203.md) · [10-case test](../../DriverWorkflow/ContextSearchEvidence/NewsRepeatSonnetPilot_20261203.md)

Skip only if the checker names and quotes an earlier report or the current source proving this exact fact was already public for the same event or reporting period, with no new detail. An earlier plan alone cannot prove the action happened. Otherwise allow the call. [50-headline test](../../DriverWorkflow/ContextSearchEvidence/NewsFreshness50Headlines_20261203.md)

Haiku reduced wrong skips from 2 to 1 among 300 genuine alerts. The rule stopped 47 of 60 repeats. No case reached Sonnet. Validate the 0.50 cutoff on saved DriverUpdates before release. [360-case test](../../DriverWorkflow/ContextSearchEvidence/NewsRepeat360_20261203.md)

The Predictor or Learner can reuse the history or search for an original source public before the cutoff to clarify timing. If only the date is verified, leave the exact time unknown.

**Test status.** The lookup was tested on three DocuSign forecasts from the old guidance system (repeat, revision, no earlier match). In nine cases with no earlier report, the extra timing question never changed whether to call the Predictor. Define and test matching, how far back to look and what counts as fresh on real `DriverUpdate` records for all five types. Test the lookup separately. Count relevant earlier facts missed and unrelated facts returned.

**Immediate to-dos**

1. **Feed news first (likely Massive).** Measure missed or late events, full reads and Predictor calls before adding any channel, tag or keyword filter. [Benzinga inventory](../../../../Extractions/news_reference.md)
2. **Outside research next.** Reuse the same News record and fact links. Keep the real publisher, distinguish external research from feed delivery and allow provider-only fields to be empty. An untagged research article can contain both shared and company-specific facts. If the Learner ties Acme’s verified factory closure to Bolt’s qualifying move, Bolt watches closures at Acme. Checking that watch on a later feed story requires an Acme or Bolt tag.
3. **Future predictions.** Could the existing Decider check distinguish potentially market-moving news from boilerplate with one extra question per incoming feed story?
   As a potential live trigger, it caught 2/10 hourly, 4/10 session and 2/10 daily movers in the [blind test](../../DriverWorkflow/ContextSearchEvidence/MarketMovingNews_20261203/README.md).
   With or without a watch match, this proposed trigger can start a prediction only on a verified, fresh fact. Other triggers decide independently. [The pilot blocked 15 of 16 repeats and all 5 separate quiet alerts](../../DriverWorkflow/ContextSearchEvidence/MarketMovingNews_20261203/freshness.md).

**First feed check.** The Fed announced a rate hold on May 7, 2025 at 2:00 p.m. EDT. None of the 21 saved stories from 1:30 to 2:30 p.m. EDT mentioned the Fed or FOMC in its headline, teaser or body. Massive lists tickers, channels and tags as optional. Its news endpoint returned HTTP 403 for our key on December 3, 2026, so raw coverage and delivery time remain unverified. [Fed announcement](https://www.federalreserve.gov/newsevents/pressreleases/monetary20250507a.htm) · [Massive news fields](https://massive.com/docs/rest/partners/benzinga/news)

**Final edit notes**

- **DriverCreation, Ground rules and Way 2a.** Keep available hourly, session and daily returns for stock, sector, industry and SPY on each company link. At most one call per qualifying company, source version and run. Whether edits qualify is open. Skip retrospective calls whose input reveals that company’s outcome for the window. Count calls and distinct triggering stories.
- **DCS, section 3.** Use the verified subject for the fact’s ID, fiscal period and financial or segment links. Save shared events once. Finding another company’s fact cannot complete that company’s work. Before enabling fact writing, verify ownership on real multi-company news. Equal quarterly figures from two issuers in one story require distinct IDs. [Fact ownership](../References/EXPLAINED_BY.md#61-minimal-fact-company-resolution--agreed)
- **Filings and transcripts.** Read covered sources in full in live and in the [four-earnings-release replay window](DriverCreation.md). In earlier replay, check the reporting company’s watches and other companies’ watches about it, as they stood then. A qualifying trigger starts a full read.
- **Workflow requests.** Verify the cited facts under [DCS section 4](DriverCentralSystem.md#4-what-the-dcs-does-with-a-workflows-request) in addition to any source reading already due.
- **Rulebook and references.** In rule 3.9, require a single source owner only for Reports and Transcripts. Align rule 9.5, Picture D, `NewsMultipleSymbols`, `EXPLAINED_BY` section 6.2 and to-do item 5 with the feed rule above.
- **[NewsMultipleSymbols, edits](../References/NewsMultipleSymbols.md#when-a-story-changes).** Exclude windows that ended before a ticker was added when measuring its reaction or triggering a call for that mention. Before release, verify Redis retains all feed tickers, company links survive missing sector, industry or price data, edits preserve valid returns and searches return each story once.

### VISUALS FOR EXPLAINED_BY → DriverUpdate → Driver design

A blue **DriverUpdate** is one fact from a source. Its yellow **Driver** is the reusable topic.

#### Picture 1 · Why Bolt watches factory closures at Acme

The Learner’s `EXPLAINED_BY` names Bolt, whose stock moved. `OF_DRIVER` gives factory closures. `FOR_COMPANY` gives Acme, whose factory closed. Together they define Bolt’s watch.

```mermaid
%%{init: {"theme":"base","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"htmlLabels":true},"themeVariables":{"fontFamily":"Arial","fontSize":"16px","lineColor":"#657487","edgeLabelBackground":"#ffffff"}}}%%
flowchart TB
    day["(:Date)<br/>Monday"]
    oldFact["(:DriverUpdate)<br/>Acme closed a factory"]
    topic["(:Driver)<br/>Factory closures"]
    acme["(:Company)<br/>Acme"]
    news["(:News)<br/>Earlier story"]
    day -->|"EXPLAINED_BY<br/>company_id = Bolt"| oldFact
    oldFact -->|"OF_DRIVER"| topic
    oldFact -->|"FOR_COMPANY"| acme
    oldFact -->|"FROM_SOURCE"| news
    classDef existing fill:#eef1f4,stroke:#8793a1,color:#243347
    classDef fact fill:#eff6ff,stroke:#5277a6,color:#172b42
    classDef driver fill:#fff3cc,stroke:#ac8735,color:#493b17
    class day,acme,news existing
    class oldFact fact
    class topic driver
```

#### Picture 2 · How a new story reaches Bolt

With Acme and Delta tagged, the screen checks Bolt’s watch for Acme closures. If the DCS verifies an Acme closure, Bolt can get a call. With only Delta and Echo tagged, the screen skips that watch. The Learner separately judges the price effect.

```mermaid
%%{init: {"theme":"base","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"htmlLabels":true},"themeVariables":{"fontFamily":"Arial","fontSize":"16px","lineColor":"#657487","edgeLabelBackground":"#ffffff"}}}%%
flowchart TB
    day["(:Date)<br/>Monday"]
    oldFact["(:DriverUpdate)<br/>Earlier closure"]
    newFact["(:DriverUpdate)<br/>New closure"]
    topic["(:Driver)<br/>Factory closures"]
    acme["(:Company)<br/>Acme"]
    news["(:News)<br/>New story"]
    delta["(:Company)<br/>Delta"]
    day -->|"EXPLAINED_BY<br/>company_id = Bolt"| oldFact
    oldFact -->|"OF_DRIVER"| topic
    newFact -->|"OF_DRIVER"| topic
    oldFact -->|"FOR_COMPANY"| acme
    newFact -->|"FOR_COMPANY"| acme
    newFact -->|"FROM_SOURCE"| news
    news -->|"MENTIONS"| acme
    news -->|"MENTIONS"| delta
    classDef existing fill:#eef1f4,stroke:#8793a1,color:#243347
    classDef fact fill:#eff6ff,stroke:#5277a6,color:#172b42
    classDef driver fill:#fff3cc,stroke:#ac8735,color:#493b17
    class day,acme,news,delta existing
    class oldFact,newFact fact
    class topic driver
```

#### Picture 3 · One Fed rate cut can explain two stocks

Suppose a research article with no ticker tags says “The Fed cut rates. Acme shut its factory from June 2 through June 3, 2025.” The Learner finds that the cut helped explain Tuesday’s moves in both Bolt and Acme. The closure also helped explain Bolt’s move.

```mermaid
%%{init: {"theme":"base","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"htmlLabels":true},"themeVariables":{"fontFamily":"Arial","fontSize":"16px","lineColor":"#657487","edgeLabelBackground":"#ffffff"}}}%%
flowchart TB
    day["(:Date)<br/>Tuesday, June 3<br/>Trading day reviewed"]
    rateCut["(:DriverUpdate)<br/>The Fed cut rates<br/>Shared fact"]
    closure["(:DriverUpdate)<br/>Acme shut its factory"]
    topic["(:Driver)<br/>Fed rate decisions"]
    closures["(:Driver)<br/>Factory closures"]
    news["(:News)<br/>Same research article<br/>No ticker tags"]
    acme["(:Company)<br/>Acme"]
    period["(:DriverPeriod)<br/>June 2–3, 2025"]
    day -->|"EXPLAINED_BY<br/>company_id = Bolt"| rateCut
    day -->|"EXPLAINED_BY<br/>company_id = Acme"| rateCut
    day -->|"EXPLAINED_BY<br/>company_id = Bolt"| closure
    rateCut -->|"OF_DRIVER"| topic
    rateCut -->|"FROM_SOURCE"| news
    closure -->|"FROM_SOURCE"| news
    closure -->|"OF_DRIVER"| closures
    closure -->|"FOR_COMPANY"| acme
    closure -->|"HAS_PERIOD"| period
    classDef existing fill:#eef1f4,stroke:#8793a1,color:#243347
    classDef fact fill:#eff6ff,stroke:#5277a6,color:#172b42
    classDef driver fill:#fff3cc,stroke:#ac8735,color:#493b17
    class day,news,acme existing
    class rateCut,closure,period fact
    class topic,closures driver
```

- **The Fed cut** has no subject company. Bolt and Acme both watch Fed rate decisions. One shared question serves both.
- **The factory closure** belongs to Acme. Bolt watches factory closures at Acme. If the article only said “a factory closed” and the company could not be identified, the closure would stay out of the shared pool.
- **The dates answer two questions.** June 3 is the trading day the Learner explained. June 2–3 is the period the factory was shut. The Fed decision has no stated window of its own. [DriverPeriod rules](../../DRIVER_RULES.md#u1b--period)

For sector history, follow Bolt → industry → sector via `BELONGS_TO`. Tuesday’s `HAS_PRICE` links give daily prices for Bolt and SPY (S&P 500 benchmark). Explaining a sector’s or index’s own move remains open. [Sector histories](../References/DRIVER_LearnerPredictor.md#driver-histories)
