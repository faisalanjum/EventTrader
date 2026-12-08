
### FABLE:
News and research articles: links, watches, reads, calls and the repeat check. Agreed rules, open decisions, and where each rule goes at the end. Rewritten 2026-12-03; A9 and A10 added 2026-12-05.

How to read
- [AGREED] = the owner said yes (2026-12-02 to 2026-12-06). [RULE] = already in DRIVER_RULES.md. [OPEN] = the owner has not decided.
- Nothing here is applied yet to DriverCreation.md or DriverCentralSystem.md. On the owner's word, section C is applied in one go.
- Owner's standard: smallest change, reuse what exists, re-check every place that assumes one story means one company.

Words
- Fact = one DriverUpdate.
- DCS = the Driver Central System (DriverCentralSystem.md). Only it saves facts.
- Tracked company = one with a Company record in our database.
- Outside company = a company with an Issuer record and no Company label (A9).
- Research article = an original published page (an article, an announcement, a page of a filing or of an earnings call) that the Learner finds outside our database, selects as evidence and saves (A10). DriverCentralSystem.md says "outside article".
- Linked = the story has an INFLUENCES or MENTIONS link to that company (A1).
- Shared fact = a fact about no company, such as a Fed rate cut. It has no FOR_COMPANY link.
- Watch = one entry on a company's watchlist (A4). Shared watch = a watch on a shared fact.
- Known for a company = the Driver has a saved fact for that company or is on that company's watchlist (DriverCentralSystem.md, Words).
- A company's list = its known Drivers, starting names, guidance and surprises (DriverCentralSystem.md, section 3).
- Significant move = as defined in DriverCreation.md, Terms.
- Just arrived = live: when the source arrives; replay: at the source's public time.

Example: the story "Acme closes its Texas factory. Rival Beta may win its customers." The feed tags ACME and BETA; both are tracked. Bolt is tracked, not tagged, and supplied by Acme.

A. Rules

A1. Saving and linking a feed story [AGREED 2026-12-06]

- Save a new feed story once if it has a tracked ticker or a watch says yes (A5, A9). Keep the feed's full ticker list and link the story to each tracked company the feed tagged. A research article is not a feed story (A6, A10).
- Count the distinct tickers on that list, tracked or not. A fund ticker such as SPY counts.

| Tickers on a feed story | Links from the story |
|---|---|
| 1, tracked | INFLUENCES to that company, plus sector, industry and market links, as today |
| 2 or more, at least 1 tracked | MENTIONS to each tracked company; no sector, industry or market links |
| none tracked | saved only on a yes from the watch check (A5), with no company link |

- Each company link holds up to 12 price numbers for that company, measured as today: stock, sector, industry and market, each hourly, session and daily. The daily one runs from close to close, so it can include a move from before the story. These numbers show what the price did. They do not prove the story caused it.
- A missing number stays missing. It never replaces a good number and never blocks or removes a link.
- A feed story that is not saved leaves one permanent line: its ID, time, headline, tickers and the Decider's answers.

A2. What a link means [RULE 3.9]

A link says only that the feed tagged the company.

| Question | In the example | Kept on |
|---|---|---|
| Which companies did the feed tag? | Acme, Beta | the story's links |
| Whose fact is "the factory closes"? | Acme | the fact: FOR_COMPANY |
| Whose stock did it move? | whoever the Learner finds, tagged or not (Bolt can be one) | the explanation: EXPLAINED_BY, which names the company |

A3. Whose fact [RULE 3.9; AGREED]

- A fact about one company has exactly one FOR_COMPANY link, proven by the fact's own quote. It never changes.
- A shared fact is saved once per source.
- A fact about named companies is never shared. It gives one fact for each tracked company it is about: "Beta buys Acme" gives one for Acme and one for Beta. Reason: saved as shared, one merger would match the watch on every other merger.
- If the company is unclear, the fact is not saved; if it is not tracked, the fact is saved only as A9 allows. It is never saved as shared, and no company is guessed.
- Everything company-specific on a fact uses the fact's company, never the story's links: ID, fiscal periods, slices, line-item link (MAPS_TO_CONCEPT), segment link (MAPS_TO_MEMBER), guidance, surprise pairing, history.
- The line-item and segment links stay blank unless DRIVER_RULES.md 6.7 to 6.9 prove the match.
- Whose fact it is does not decide whether it is saved. A6 decides that.

A4. The watch [AGREED]

- A company's watchlist holds, for each fact the Learner tied to a price move of this company, the fact's Driver and the company the fact is about. That company can be this one, another, or none for a shared fact (DRIVER_RULES.md 3.9, Picture E).
- A watch is not stored, because a stored copy would have to be kept in step with the explanations. It is read from three links:

      day --EXPLAINED_BY [company = Bolt]--> fact --OF_DRIVER----> Factory closures
                                             fact --FOR_COMPANY--> Acme

  Read: Bolt watches factory closures at Acme.
- A fact matches a watch when it has the same Driver and is about the same company, or both are shared.
- A watch counts only from the time its explanation was saved. Replay never uses a later one.
- Only an active watch counts (B9).

A5. The watch check on news [AGREED]

- Each feed story gets one Decider request: one question for each distinct Driver among the watches asked on it.
- The question, one fixed sentence for every watch: "Does this story report something new about [Driver] itself: a value, a change, a decision or an event?" Code fills in the Driver's saved name. Unsure counts as yes.
- Watches asked on a story:
  - every shared watch, whether or not the story has a tracked company;
  - each linked company's watches, and every watch about a linked company. Bolt's watch on closures at Acme is asked when the story is linked to Bolt or to Acme. A watch about an outside company: A9.
- Accepted loss: a company-specific watch is not asked when the story is linked to neither the watching company nor the fact's company, even if its text names one. The feed's tags are trusted.
- No filter by channel, tag or ticker, unless the real daily count proves too high.
- A yes starts a watch read (A6) and no call by itself.

A6. What the DCS reads and saves [AGREED]

Watch read (a news story with a yes):
- One read per story, whatever its links, only for the Drivers that got a yes.
- Saved: only facts that match a watch (any company's, also one not asked on this story), plus any fact the rules require with it (a surprise needs its matching result or company-confirmed guidance from the same source, DRIVER_RULES.md 4.14).
- Every other fact found is skipped, with the reason recorded (DRIVER_RULES.md 8.14).
- Example: Bolt watches closures at Acme. A story says Acme and Beta each closed a factory. Acme's closure is saved. Beta's is saved only if some company watches closures at Beta, even when closures is known for Beta.
- Accepted loss: a skipped fact is saved later only if a full read finds it or a workflow lists it. No call is lost: a fact nobody watches starts none.
- Not done: also asking each linked company's list.

Full read (the DCS steps done once for one company, for everything on its list):
- Filings and transcripts: as today, each is read in full for its company.
- A news story: when a company's link on it shows a significant move, it is read in full for that company only. A watch read does not count as this read. A story with no company link has no price numbers, so it never gets one.
- A fact about another company, found in a full read, is saved only if its Driver is already known for that company, or DriverCentralSystem.md section 2 allows a new Driver. Saved: Bolt's 10-Q says "our supplier Acme shut another factory", and closures is known for Acme. Not saved: Acme's 10-Q says "our competitor Beta closed its Ohio plant", and closures is not known for Beta.

Replay, before the full-reading window (DriverCreation.md, Replay):
- A filing or transcript with no trigger gets only the quick watch check. It asks the source company's watches and every watch about that company. A yes leads to a full read and calls, as today.

A workflow's list (Predictor, Learner, Curator):
- The DCS checks and saves each listed fact, and nothing else from that source. This is how a fact whose Driver is not yet known for its company gets in.
- A listed fact never starts a read of the rest of its source. Only a read these rules already require for that source, such as the full read of a filing that just arrived, happens first.
- A research article is saved first, then its listed facts (A10).

A7. Who can get a call [AGREED]

One rule for news, filings and transcripts. It replaces only the watchlist trigger. The earnings trigger and the significant-move trigger stay.
- When: the DCS saves a fact from a source that has just arrived. A fact saved later from an old source, such as one a workflow lists, starts no call.
- Who: every company with a watch that matches the fact, linked to the source or not. A company gets a call only when one of its own triggers fires. Being named in a story is not a trigger.
- Before any call: the repeat check (A8). Then at most one call per company and source, counted separately for live and for each replay; a changed version of a story counts as its own source (B7).
- After a significant move: the full read (A6) comes first, then the Predictor's call for that company. The full read is done even when that company already has a call on the story; that call is then reused.
- On a call started by a story, the Predictor is shown the story's text.

A8. The repeat check [AGREED; one test pending]

- Where: in the DCS, once for each fact that matches a watch, right after the fact is verified and before any company is called. It does not run for a fact that can start no call (A7, When). Example: 30 stories report one Fed cut and 300 companies watch it. That is 30 checks and 300 calls.
- A repeat = a fact with the same Driver and company (or both shared) as an earlier saved fact, and with either the same event or the same number for the same period, and nothing added. "Earlier" = saved from a source that was public before this one. A changed number or another event is new. Next quarter's dividend at the same $0.32 is new.
- A fact counts as a repeat only when an earlier saved fact matches, or the story itself says it is old ("as announced on June 4"). If it cannot be told, the call is still allowed. We haven't decided whether to also search the web when checking incoming news for repeats (owner, 2026-12-08).
- A repeat starts no call.
- The check is per fact. When one fact of a story is a repeat, the story's other facts are still checked on their own.
- A repeat of a saved fact, found in a news story, is not saved again. Two exceptions: the rules require it beside another saved fact from that story (A6), or a workflow cites it from that story. A filing or transcript saves its own facts, as today.
- A fact that is old only by the story's own words, with no earlier saved fact, is saved once and starts no call.
- An earnings release is never a repeat. It always gets its call.
- After a significant move, the same check runs on the facts the full read finds for that company (A6), stopping at the first fact that is not a repeat. If it finds facts and all are repeats, the source gets no call. Otherwise the call goes out. This holds for a story, a filing and a transcript.
- Steps:
  1. The Decider sees the fact, the story and the earlier saved facts with the same Driver and company (or both shared). It answers new, repeat or unclear.
  2. New: call.
  3. Unclear: the Decider is asked whether there is a specific clue that this exact fact was public before. No: call. Yes: the stronger model decides.
  4. Repeat: the stronger model confirms. The pending test decides whether this step stays.
  5. The stronger model drops a call only with proof: it names the earlier record, or the story's own words, and gives an exact quote that shows the whole fact. Otherwise the call goes out.
- Every checked fact leaves one permanent decision record for each run (live, or each replay), findable by story and by fact. It holds: the story; the fact's Driver, company and passage as it appeared then; the Decider's answer; the final verdict and who gave it; for a repeat, the earlier fact's ID (blank when the story's own words are the proof) and the proof quote; whether a call was started; the time.
- No Neo4j link from a fact to the later sources that repeat it, for now. Code can generate it from these records.
- The stronger model is the cheapest of Haiku, Luna and Sonnet that gives the same result. Tested so far: Sonnet 5.5 (section E).
- Pending test (Codex, on real cases from our database, in place of a live trial): does the Decider ever call a new event a repeat? Never: step 4 goes. Ever: step 4 stays. The same cases compare Haiku, Luna and Sonnet. Proposed by Fable, not confirmed by the owner: 300 new events that look like an earlier one and 300 real repeats, picked by a fixed rule, answers fixed first. Before go-live the test is run again on real saved facts (DRIVER_RULES.md 8.13).

A9. Outside companies [AGREED 2026-12-04 and 2026-12-05]

A company with no Company record, such as Microsoft today. One rule for every kind of source.
- Why: a fact about it can move a tracked company. "Microsoft raises its AI spending" moves Nvidia. Without this rule no fact, explanation, watch or call exists.
- Known, not covered: when the Learner relies on a fact about it, the fact is saved under that company. Nothing is read routinely for it: no filings, transcripts, prices or calls. A page of its own filing or earnings call that the Learner uses is a research article, unless we already hold that document (A10).
- Which companies: only one that the fact's cited words name and that code finds on the SEC list of listed companies, by ticker and SEC number. The step that writes the fact names it; code looks it up and checks that the name or ticker is in the cited words; a nickname is decided by the check that runs before any fact is saved (DriverCentralSystem.md, section 3, step 6); unsure means not saved. No AI creates a company.
- Record: every company has one permanent record with the label Issuer and a unique Issuer.id, its 10-digit SEC number. A covered company also carries the label Company on that record; an outside company carries Issuer only. Which stocks may be traded is decided by the active list (config/final_symbols.csv: 783 rows; 796 records carry Company), not by a label.
- Saved about it: (a) the fact the Learner relies on, which alone makes the company known; (b) once it is known, a fact a saved Predictor call used (its item has request_link true, DriverCentralSystem.md); (c) a later fact that matches a watch about it; and with each, any companion the rules require (A6). No other fact about it is saved, no story links to it, and it gets no full read.
- Next story: a story is also asked every watch about an outside company whose ticker is on the story's original ticker list. As in A5, a link to the watching company asks that watch too, and one Driver gets one question however many tickers match. A story with no tracked ticker is saved on a yes from such a watch, as on a yes from a shared watch (A1), with no company link.
- Dates: the period rules (DRIVER_RULES.md 3.36 to 3.44) apply unchanged to the company a fact is about. An Issuer record stores fiscal_year_end_month and fiscal_year_end_day, as a Company record does, when the company's SEC profile gives them; without them a fact that needs a fiscal period is held (3.41). Where exact dates are required, that period is verified from evidence available at the time, or the fact is held (3.42, 3.43): the year-end alone can be days off.
- Covering it later: the label Company and the time coverage starts are added once to its existing Issuer record, then the normal company setup runs. Its facts keep their IDs and watches about it keep matching. Links and price numbers of older stories stay as recorded. Its live predictions start when its setup replay has caught up; predictions on earlier history are recorded as replay (DriverCreation.md, Historical replay and reading).
- Accepted losses: a private company (not on the list; a choice for now); a story the feed tags with neither the watching company nor the outside company; a fact whose exact fiscal dates cannot be verified; the first time an outside company moves a tracked one, when no watch exists yet.
- Build: D4.

A10. Research articles [AGREED 2026-12-04 and 2026-12-05]

- Wanted: the same use as a feed story, the same structure as far as possible, no field that only Massive or Benzinga has, least new machinery; where a news rule already covers a case, it is used unchanged.
- Stories about no company taken directly from the feed provider get the watch check and can start calls: B13.
- The article has no company link, no INFLUENCES or MENTIONS link and no price numbers (B3): the shape of a feed story with no tracked ticker (A1).
- Its facts follow A3 unchanged, each keeping the company it is about, none for a shared fact. A fact about a company that is not tracked: A9.
- Both points hold whatever the article is about: a company, no company, or a company that is not tracked.
- What can be a research article: any original published page the Learner uses, whatever it is about: a tracked company, an outside company or no company. A search result or an AI summary is never the source. A document we already hold is cited as it is, never saved again. Where a fact depends on who the company or the speaker is, that is verified from the page and the quoted passage, not from its address or cover page alone.
- No check, no read: only its listed facts are saved (A6), so the article gets no watch check, no watch read and no full read. A watch that comes from tying one of its facts to a move (A4) is asked on later feed stories like any other (A5).
- No call: its facts start no call, however fresh the article: they are saved from a source that has not just arrived (A7), so the repeat check (A8) is not run on them. Accepted: an event the feed never reports starts no call.
- Source field: source = "learner_research", written once, means first saved by the Learner; empty means first saved by the feed. The field decides nothing by itself: the watch check and calls depend on how a story comes in.
- A story that arrives by itself gets the usual links (A1) and the usual watch and repeat checks, whoever delivers it and even if the Learner saved it first. A fact already saved from it is not saved again, so that fact fires no watchlist trigger (A7); any other fact in it is handled as for any arriving story.
- One article, one record; this needs no change to the feed's writer. One URL per record, in the existing url field. The publisher's credit stays in the saved text, because a URL shows only the host.
  - Already saved under the same URL: the Learner reuses that record and cites the version read.
  - New, and its address shows the provider's story number (all but 2 of 348,670 saved Benzinga addresses do; Massive gives the same number as benzinga_id): it gets the feed's own ID, so a later feed delivery lands on that record.
  - New, with no story number: its ID is made from its URL, or from its saved text if it has none. A later feed delivery can leave two copies (accepted).
- Time: one rule for feed stories and research articles, live and replay: a prediction, and the repeat check before it, can use only what was available at its decision time. Available means that version was received or saved by then; in a replay, in its history at that point or found in an earlier step of the same replay (DRIVER_LearnerPredictor.md, Input cutoff). For a research article found during a replay, this is necessary but does not by itself allow its use on later replayed days: B14. No new field: each fact records when it was written. An unknown receipt time stays unknown; a replay then goes by the source's public time (Words, Just arrived).
- Repeats under the Time rule: once a Learner's fact is available, even with an empty time, a story published after that moment, adding nothing, is a repeat (A8); for an earlier decision the fact shows nothing, and the usual check still runs. Accepted: a fact the Learner saves just before the feed's first story on that event makes that story a repeat.
- Publication time: kept only as the article shows it: an exact time with its zone, or none; a fact with an empty time is saved, explains and makes its watch, and is left out where the order of events decides (DRIVER_RULES.md 7.5, 7.6); for repeats, the point above applies.
- Replay: an article found today can explain an old move; its use by later replayed days is open (B14).
- Build: D5. Open: B14 and D5's open point.

No price numbers on a research article [AGREED 2026-12-04]

Works, from the fact's company (A3):
- Explain a move: day → fact (EXPLAINED_BY).
- Watch: Driver + the fact's company (A4).
- A call for the watching company on a later matching fact; a repeat starts none (A7, A8).
- Daily moves of the company that moved, the fact's company and the S&P 500: the day's HAS_PRICE (DRIVER_RULES.md A2.7).
- Search by company: its facts, then each fact's article. One fact can explain several companies' moves.

Lost:
- The test call after a significant move (A7): it needs price numbers.
- Hourly and session moves.
- Hourly and session comparison with sector, industry and market.
- Any tie between the article and a price move, other than an explanation.
- "Every source has returns" (DriverCreation.md); already false for a feed story with no company link.

B. Open [OPEN]

1. Research articles: decided, now A10.
2. Sector, industry and market links for a MENTIONS story: decided 2026-12-06, none (A1). Each company link already carries its stock, sector, industry and market returns, so a stock's move against any of them needs no other link; a sector search finds the story through its companies.
3. A story with no company link has no price numbers. Owner's parked idea: link it to the S&P node.
4. A story that states the price move: decided 2026-12-06, nothing added. A call is graded from the first verified tradable price after its decision time (DRIVER_LearnerPredictor.md, Grading), so a move the story states from before that time is background, in live and in the call after a significant move. A call may use only the text verifiably available at its decision time (DRIVER_RULES.md 1.25, 7.6); edited stories: B7. The repeat check stops confirmed repeats; an uncertain case can still pass (A8).
5. Track record [AGREED 2026-12-06]: results show two counts, calls and the stories that started them (300 company calls from 1 story). Each call gets its own grade. Within one reporting period and run, each call is counted once and each original story once, even if an edit started more calls. The second count is stories, not events: several stories can report one event. Existing records are enough; nothing new is stored.
6. Old multi-company stories [AGREED 2026-12-06]: brought in by re-running the existing backfill at go-live, after the new intake rules (D1) are built. No cutoff date and no new field. Flag any replay period that still has only single-company news. Once the watch check is ready (D2), save an old feed story with no tracked ticker only if it matches a watch active when the replay reaches that version.
7. Edited stories [AGREED 2026-12-06]:
   - Versions: no earlier version of a story is stored. Its last-updated time is its version stamp, also for the first copy received; created stays the original publication time. In replay a saved story counts from the provider's last-updated time of the copy held, or from that copy's arrival time when it is known to be later (A10, Time). Example: a version stamped 10:05 and received at 10:07 is usable from 10:07. Live always uses the actual arrival.
   - A changed version that arrives is handled as any arriving story (A1, A5 to A8). A fact already saved from the story is not saved again; any other watched fact must pass the usual repeat check (A8) before it starts a call. A changed version counts as its own source for the one-call limit (A7). Still-valid work for a company is kept.
   - Edits and price windows: original publication sets the price windows. Companies tagged from the start keep their usual windows.
   - For a practice call (the call after a significant move), use the wording available at the decision being tested. If it is gone, reuse the saved call for that company and version in the same run, or skip that test. A price move can trigger a new practice call on an edit only if verified prices already available show that the qualifying move happened after the edit became available; otherwise only that practice call is skipped, with no extra price look-up. A fresh watched fact can still trigger a prediction as usual.
   - If an edit adds a tracked company, link it and check watches normally. Use a price window as a trigger for that company only if a dated copy shows the ticker was present by the window's start; a blank link time stays unknown. No new field, counter or change to company-link times. No confirmed case of an added company was found; how often it happens is unknown.
   - Links on an edit: when a newer, complete ticker list changes, the company, sector, industry and market links are updated together. A company that stays keeps its valid prices; its link changes name only when the full list goes from one ticker to several, or back. A removed company loses its link and that story's price numbers for it; a call already made stays and is graded. A story that loses its last tracked company stays saved, with no company link. A company that is added back follows the added-company point above. Accepted: after a company is removed, this story starts no practice call for it.
   - Older, partial and repeated copies, and late prices: D1.
8. Provider: it must give each story's full ticker list and edit times. Massive's documents list both; our key has no access yet. IBKR's documents show no ticker list. It must also deliver stories with no ticker and stories with only an untracked ticker (test: D2). With Massive, a story's ID is built from benzinga_id, so that it equals the saved ID (bzNews_ plus the story number). A story fetched again then lands on its saved record and is not saved twice. To confirm on real data [owner, 2026-12-06]. Verify on Massive's live feed that ticker lists are complete, edits keep the same story ID with a later update time, and both untracked-only and tickerless stories reach the watch check. Measure the delay from publication to that check for one known tickerless release [owner, 2026-12-06].
9. Which Drivers a company watches [AGREED 2026-12-06]:
   - Save every supported Learner explanation, whether the move was big or small. Each identifies a candidate watch for the company whose stock moved. The watch covers a specific Driver and the company the fact is about. A shared fact is about no company (A4).
   - A watch is active if at least one explanation for that candidate has both confidence and strength (weightage) at or above their minimums. Ask for both scores. If either is unknown, keep the explanation, but it cannot qualify the watch.
   - Set the minimums after testing real explanations. Calculate the watchlist when needed using the explanations and minimums in effect at that point in the live run or replay. Watches have no age limit.
   - A fresh, verified fact matching an active watch can start a call for the watching company (A7, A8).
   - The Learner may correct or withdraw an explanation when evidence changes its judgment about the original move. The change applies when recorded. Poor later predictions alone do not end a watch.
10. A cause or offset link across two companies' reads of one story [AGREED 2026-12-06]. Nothing added (DriverCentralSystem.md section 3, step 6). Either company's read can report the link and can use a fact saved earlier from the same story. Save the link once both facts are saved and a verified quote says which drove or offset which. Otherwise, keep the facts that qualified. A link no source states is not saved as CAUSED_BY or OFFSET_BY: the Learner keeps it in its own explanation (DRIVER_RULES.md 3.53).
11. One home for the watch and match rule [AGREED 2026-12-06]: A4 and B9 are written once, in DriverCentralSystem.md. DriverCreation.md keeps its one-line definition of a watchlisted Driver and points there.
12. A1's cost (final yes on A1: 2026-12-06): up to 24 price look-ups per link (12 numbers, each from a start and an end price); 5 links can need 120. One look-up can contact the provider several times when a price is missing. The daily count of such stories is unknown until a provider key works. When links go live (D, Order), measure the real requests and the delay. No cap for now.
13. Macro and sector news [AGREED 2026-12-06]. Nothing new is built: a story about no company follows A1, A5 to A8 and D2.
   - Why nothing is needed: the live stream already sends such stories; the rule book already covers facts about no company (DRIVER_RULES.md A2.8, 3.41).
   - Not built: a macro node (B3 stays parked; no rule would read its numbers), a separate fetch by topic, a download of old macro news.
   - Accepted: until a company has the watch, such a fact starts no watchlist call for it (its other triggers still work); a missed live call stays missed; a skipped story can be used in replay only with proof that its exact text was public and available to that replay by then (DRIVER_RULES.md 7.6; B14); one such fact can call many companies at once, uncapped.
   - Results: A8's decision record shows which fact started a call; the call's graded result shows whether it won; each company's call is counted once.
14. Research inside a replay (owner, 2026-12-05). A replay's Learner explains an old move with an article it finds on today's web. The fact and explanation are saved. The watch applies live if this replay is used to build the company's live history. Open: may later replayed days use them? Today's rule: only if the article is proven public by then (DRIVER_RULES.md 7.6, A2.5). A copy found today can qualify if it shows what the article already said before the replayed review. Owner: it must work, or history fills too slowly; he will test whether Perplexity or another search service can establish that reliably.
15. A stock's price move is never saved as a fact [AGREED 2026-12-06]: not the company's own, not another company's. How: the DCS refuses it when a fact is saved, under a new Driver or an existing one; the workflows' shared instruction tells them to cite any supported event or result instead, and to leave the cause open when it is unknown. An event that a price triggers (a delisting notice, a buyback) is saved as its own fact. This rule is only about how a stock traded. It does not touch a price that is part of an event (a share sale, buyback or takeover price), an analyst's price target, or market-wide prices that are Drivers (oil price, the Fed funds rate, DRIVER_RULES.md 3.41). Accepted: a peer's price move alone cannot create a watch.

C. Where each rule goes at the end

Write "DriverUpdate" in DriverCreation.md and "fact" in DriverCentralSystem.md. The exact wording is shown to the owner when it is applied.

DriverCreation.md
- Terms, "Watchlisted Driver": after "goes on that company's watchlist" add ", together with the company that DriverUpdate is about (none if it is shared, DRIVER_RULES.md 3.9)". [this wording AGREED]
- Terms, "Watchlisted Driver", and open question 6: point to B9 (when a watch is active).
- After Ground rules, new block "News and companies": A1.
- Ground rules, "Every source has returns": add "A story linked to several companies carries one set per company."
- Ground rules, "One call per source and company": replace "A story naming two companies gets one call per company." with A7 "Who", from "A company gets a call" to the end.
- What the DCS reads, News: replace the bullet with A5 and the news parts of A6. Add: until the reader passes its test (D), a story linked to several companies gets links and price numbers only.
- Who reads and who calls, the Predictor: add A7, "On a call started by a story".
- Replay, "quiet sources get only the watchlist check": add A6, "Replay".
- Way 2a: add A7 "After a significant move", A8 "After a significant move" and B4.
- Way 2b: replace "the DCS finds an update to one of the company's watchlisted Drivers" with a pointer to the match rule in DriverCentralSystem.md, and A7, "When" and "Who".
- Way 2d and open question 1: A8.
- Open question 2 (edited stories): B7.
- Open question 4b: replace "so a Driver that isn't watchlisted isn't looked for in news" with "so a Driver that isn't watchlisted is looked for in news only after a significant move of the company".
- What the DCS reads, News, and Way 2b: add A9, "Next story".
- After "News and companies", new block "Research articles": A10 and its block "No price numbers on a research article". It replaces open question 5. Ground rules, "Every source has returns": replace "Research articles may be an exception; see Open questions." with "A story or research article with no company link has none."

DriverCentralSystem.md
- Words, "Watchlist": replace its text with A4, "A company's watchlist holds".
- Words, "Watchlist": point to B9 (when a watch is active).
- Shared instruction for workflow prompts: replace "`weightage` (strength) and `confidence` are optional" with a request for both scores; a score stays blank only when it is unknown (B9).
- Shared instruction for workflow prompts, table: add the row "Price moves | Do not list how a stock traded as a fact. Cite any supported event or result instead. If the cause is unknown, leave it open." (B15)
- Section 4, links: add "A Learner item may correct or withdraw an explanation the Learner made earlier. It names the company, the trading day and the fact. A new judgment replaces the old one. A withdrawal removes the explanation and keeps the fact. Leaving a fact off the list changes nothing." [this wording AGREED] Today an item with `request_link = false` leaves existing links in place. Two producers judging the same company, day and fact stay apart (DRIVER_RULES.md A2.2; EXPLAINED_BY.md section 5).
- Shared instruction for workflow prompts: after "a short statement of the fact" add "The statement names the one company the fact is about (none for a shared fact)." [proposed by Fable; the owner did not object] Reason: an item that fits two facts is stopped (section 4, step 3).
- Section 2, last paragraph: say that "known Driver" means known for the company the fact is about.
- Section 3, after the first line: add the two news cases of A6 (watch read; full read for the company that moved) and the rule for a fact about another company. Add: saving such a fact does not finish that company's own steps (DRIVER_RULES.md 8.14).
- Section 3, step 6 (the check): add "The check refuses a fact that only says how a stock traded: its price, its rise or fall, a high or low. This holds under a new Driver and under an existing one." (B15)
- Section 4, step 1: replace "If the DCS has yet to process it under section 3, run section 3 first." with A6, "A listed fact never starts a read".
- Section 6: "After saving" becomes A7 and A8. "Shared facts" becomes A3 "A shared fact is saved once" and "A fact about named companies", with a pointer to A5. "Repeats" becomes A8. "Which sources": news is decided (A5, A6); keep the line for old history only.
- Words, and a new short section after section 4: A9, all but "Next story".
- Section 1, Learner ("it first saves that article as a source"): point to A10.
- Shared instruction for workflow prompts ("For a filing or amendment, use its own SEC filing ID"): add "Cite the ID of the record actually used." A filing page saved as research is cited by its research record's ID (A10).
- Section 8: add the DRIVER_RULES.md rules named in the next list (9.5, 8.16, 2.33, 3.9, 1.20, 1.21).

Files not edited here: lines to hand to the owner
- "Feed stories with no tracked ticker stay skipped" (against A1 and A5): DRIVER_RULES.md 9.5; EXPLAINED_BY.md 6.2 and its closing table; to-do item 5; NewsMultipleSymbols.md.
- "Relevant new sources update known Drivers, whether or not prices moved" (against A6 for news): DRIVER_RULES.md 8.16 and 2.33; EXPLAINED_BY.md section 1.
- "Separate publications may each qualify even when they repeat the same claim" (against A8): DRIVER_LearnerPredictor.md, Predictor.
- "Later sources ... add their own facts at their own public times" (against A8 for a repeat found in a news story): DRIVER_RULES.md 5.5.
- "Keep a genuinely shared fact, such as one acquisition, once, without FOR_COMPANY" and its two table rows (against A3): EXPLAINED_BY.md. "An event limited to particular companies triggers only matching watchers the passage identifies as parties" (no longer needed): DRIVER_LearnerPredictor.md, Shared update. A3 also answers to-do 1.1 and 1.4.
- DRIVER_RULES.md 3.9: start the sentence "After a successful check finds no unique owner, ..." with "For a Report or Transcript,".
- DRIVER_RULES.md lines 5, 9, 33, 208 and 1168 point to NewsMultipleSymbols.md: update them when that file is retired.
- "To an existing Company" and "never ... assigned a placeholder Company" (against A9): DRIVER_RULES.md 3.9. "Including a company absent from the catalogue", and the example that names MSFT: EXPLAINED_BY.md 6.1 and section 6. Covered companies: DRIVER_RULES.md 1.20 and 1.21.
- The rule that saves a research article sits beside the skip rule in DRIVER_RULES.md 9.5, EXPLAINED_BY.md 6.2 and NewsMultipleSymbols.md ("Research exception"); keep it when the skip rule changes.
- "Keep the existing ticker-based INFLUENCES/MENTIONS rules when applicable" (against A10): EXPLAINED_BY.md 6.2. A10 also answers to-do 7.1, 7.2 and the research questions of to-do item 5.
- "An older source found late is processed as history at its own public time" (to settle with B14): DRIVER_RULES.md 8.16.
- The Learner's instructions, not yet written (owner, 2026-12-06): when explaining a move, "always check the macro & sector state first". This is not a news rule and needs nothing built: the sector's, industry's and market's moves are stored and the Learner can read them. Evidence: E.
- DRIVER_LearnerPredictor.md, "Call outcomes": add the two counts of B5.
- Watches only from a "qualifying close-to-close move" (against B9: any explained move; the two scores decide): DRIVER_LearnerPredictor.md, Predictor. B9 also answers to-do item 9; with A4 and A7 it answers to-do 4.6.
- DRIVER_RULES.md 3.53, last sentence ("Causes the Learner guesses are kept elsewhere, marked as guesses"): say where they are kept, "in the Learner's own explanation" (B10).
- DRIVER_RULES.md says nothing on saving a stock's price move as a fact (1.25 covers predictions only): add B15.
- "Research that finds an SEC filing or company earnings call keeps the existing Report or Transcript type" now holds only for a document we hold; any other page is saved as a research article (A10): EXPLAINED_BY.md 6.2; DRIVER_RULES.md 9.5.
- "Bulk historical news downloads remain outside this change" is no longer true (B6 replaced it): remove it from EXPLAINED_BY.md 6.2 and to-do item 5.
- NewsMultipleSymbols.md stays untouched until every point has moved into the two design files. Then it is marked replaced.

D. Build before switch-on

Order [RULE 8.13]: links go live first. Facts are read from stories linked to several companies only after D3 is built and the reader passes a test on real such stories. A wrong company on a fact is permanent.
Test cases: two companies' equal numbers; a shared fact; an unclear company; two equal deals; a deal between two tracked companies (two facts); a watching company that is not tagged; a watched Driver's fact about a second company that nobody watches (skipped); a ticker added by a later edit; an edit where one ticker becomes several, where several become one, and where the last tracked ticker is removed; a late price after a company was removed; a headline that reports an earlier price move (it can be used if the call otherwise qualifies; the call is graded from the first verified tradable price after the decision); a Learner item that cites a two-company deal without naming whose fact it means (stopped); the number of company links (two tracked companies: 2; two tickers, one tracked: 1); a story with no tracked ticker, both outcomes (a watch yes: saved with no company link; no yes: only the one-line record); a stock's price move listed by a workflow (no Driver, no fact, no link); a stock's price move that fits an existing Driver (not saved); an offering priced at $20 after which shares rose to $23 (the $20 offering price is kept with its event; the $23 trading price stays in the story text).

D1. Before links go live
- Stop dropping stories with 2 or more tickers (config/feature_flags.py:105, REJECT_MULTIPLE_SYMBOLS).
- Save the feed's full ticker list in `symbols` before filtering out untracked tickers. Today it is cut to tracked tickers first (redisDB/BaseProcessor.py:180).
- Name the link by the ticker count. Add MENTIONS to the link names in code (XBRL/xbrl_core.py:153 has only INFLUENCES). The link writer also types the name itself: neograph/mixins/utility.py:414 (company), 424, 441 and 458 (sector, industry, market).
- Keep a company's link when its sector, industry or a price number is missing. Today a missing sector or industry skips the company (neograph/mixins/utility.py:213); a missing price number does not.
- On an edit that changes the ticker list, fix the links in the same step. Today links are only added.
- An edit is recognised when a copy of a saved story arrives with a later updated time and a different title, text or ticker list, never by the gap between a story's two time stamps. An older, partial or repeated copy leaves the saved story unchanged.
- A link added by an edit is not stamped with the story's first time. Its time stays blank.
- A late price fills numbers only on a link that still exists. It fills only a missing number for the same company and window, also after an edit, and never changes the story's text, ticker list or times. Today the link writer creates the link if it is missing (neograph/Neo4jManager.py:1075).
- A link that changes name keeps its price numbers.
- Massive reader: story ID = bzNews_ plus benzinga_id (B8). `published` maps to created and `last_updated` to updated. Keep the time-zone offset when reading: today an ISO time is relabelled as UTC, not converted (benzinga/bz_news_schemas.py:307-308). Overlap successive checks to catch edits; an edit outside the overlap can still be missed (accepted). Match category names regardless of capitals. Tests: a story already saved is matched, not saved twice; the same moment given with two different offsets gives the same saved time.
- Compare a story's versions by real time, with time zones. Today they are compared as text (neograph/mixins/news.py:298).
- Similar-news searches (the `neo4j-vector-search` agent, and any Python searches still used): use both link names, filter by company, sector and time before ranking, keep each search's result limit, return a story once, and show the story's ticker count as context only. Count distinct tickers from the feed's full `symbols` list, including untracked tickers.
- Look-ahead guard (it hides future prices from predictions). On both link types, a return stays hidden until its own window has ended. Block the 3 fields it misses (session_sector, session_industry, session_macro) in .claude/hooks/pit_gate.py and .claude/filters/rules.json. Its instruction text (.claude/skills/pit-envelope/SKILL.md, Forbidden Keys) needs the same 3 fields, and MENTIONS beside INFLUENCES. The two guard files hold no link names.
- Fix-up scripts and docs that assume one company per story: add MENTIONS.

D2. Before the watch check covers stories with no tracked company
- Send such a story to the check instead of dropping it. Today a story with no ticker is refused (benzinga/bz_news_schemas.py:56) and one with only untracked tickers is dropped (redisDB/BaseProcessor.py:166). The news writer already saves a story with no link (neograph/mixins/news.py:336). The steps before it are not checked.
- Ask shared and company watches in one request per story. The watch read uses those answers as its Ask step.
- Write the one-line record for each story that is not saved (A1).
- Test, repeated before changing provider (B8): known releases (a Fed decision, an inflation or jobs figure) reach the watch check when they carry no ticker and when they carry only an untracked ticker such as SPY. None is missed; the delay is recorded.

D3. Before facts are read from stories linked to several companies
- Put the fact's company in the fact ID. For a company-specific fact, the company in its ID must match its FOR_COMPANY link. A shared fact has no company in its ID and no such link. No separate company-ID field is needed. Today: du:{source}:{driver}:{scope} (driver_reference/core/driver_ids.py:298).
- Take the fiscal calendar from the fact's company. Today: from the source's company (driver_reference/core/driver_write_cli.py:420).
- Let the fact writer read a news story as a source, with no company, one or several (also needed for D2 and D5). Today it reads filings only (driver_reference/core/driver_neo4j_adapter.py:1) and sets aside any source without exactly one company (driver_write_cli.py:423).
- One job may read the whole story. A whole-story job is done only when every required company read is accounted for. If the work is split by company, each company has its own selection, lock, done mark and saved-result key, so one company's retry or result cannot block, overwrite or finish another's.
- Done marks: one per company for a full read; one per story and Driver for a watch read, which never marks the story as fully read (DRIVER_RULES.md 8.14).
- Two equal deals in one story stay two facts: where each stands in the text is part of its ID.
- Lookups: before saving, whether the fact matches a watch (watch read) or its Driver is known for its company (full read); after saving a fact from a source that has just arrived, which companies watch it (A7).

D4. Before a fact about an outside company is saved (A9)
- Database, once, on the owner's go: give every Company record the extra label Issuer, and make Issuer.id unique. Nothing else on those records changes.
- Every code path that can create a company record must find or create it by Issuer.id, never by the label Company; otherwise one company can get two records. Two paths can today: the company setup (neograph/Neo4jInitializer.py:368) and the link writer for news, filings and transcripts (neograph/Neo4jManager.py:1062).
- New: create an outside company's Issuer record when A9 allows it: SEC number, name and ticker from the SEC ticker list; fiscal_year_end_month and fiscal_year_end_day from the company's SEC profile, which the ticker list does not carry.
- New: when coverage of an outside company starts, add the label Company and the start time to its Issuer record before the normal setup runs (A9).
- Fix the record count that reads only a record's first label (neograph/Neo4jManager.py:786).
- Unchanged: a job that reads the label Company never sees an outside company (the earnings scanner, scripts/trade_ready_scanner.py:93).
- Tests: a nickname in the cited words (Google, Facebook, TSMC); two paths creating one company at the same time give one record; the SEC profile supplies the year-end (Microsoft: June 30); a quarter of a 52- or 53-week year is verified, not computed (Darden: the year-end gives February 28, the quarter ended February 22, 2026).

D5. Before the Learner saves a research article (A10)
- A small writer of its own. The feed path refuses a story with no ticker (benzinga/bz_news_schemas.py:56) and drops one with no tracked ticker (redisDB/BaseProcessor.py:166).
- New field source on a News record: "learner_research", written once. Empty means first saved by the feed, so the 348,670 saved stories need no change.
- Look up the URL first. ID of a new record: the feed's own ID when the address shows the story number; otherwise from the URL; otherwise from the saved text.
- Before saving, look up whether we already hold the document: by its address; for an sec.gov address by its SEC filing ID; for an earnings call by its call ID (ticker and call time).
- Publication time: copied by code from the fetched page, and only when the page gives an exact time with a time zone; no AI supplies it. A day with no time is never turned into a clock time (today benzinga/bz_news_schemas.py:295 makes it midnight UTC); the day stays in the article's own wording.
- Let a verified fact be saved with an empty time (today refused: driver_reference/core/driver_write_cli.py:1051).
- Open: who fetches the page and its date. It belongs with the to-do on who does the web search.
- Tests: the Learner saves story N and the feed later delivers N, giving one record; an address with no story number, giving two copies; on delivery, a fact the Learner did not list can still start a call; Massive's benzinga_id equals the number in the address, on real data; a page of an outside company's filing is saved as a research article and its fact is saved under that company; a filing we hold is not saved again; an earnings call we already hold is recognised by its call ID and not saved again; on a saved page of an earnings call the cited passage is reopened and the speaker is checked, and an analyst's question is not saved as the company's statement.

Not affected by these builds: single-ticker stories keep their link and their return formulas; filings and transcripts are saved, linked and priced as today; prices by date; tagged filing data; old guidance. 144 filings already link to two companies. Searches across all news must follow MENTIONS too (D1). The old Predictor and Learner readers do not see MENTIONS until their rewrite. The watch, call and repeat rules (A4 to A8) apply to feed stories, filings and transcripts, not to a research article (A10).

E. Evidence (measured; record in brackets)

- Database: 348,670 saved stories. 348,669 link to exactly one company, none to several. No story holds its ticker list.
- The feed's tags follow what a story is about (A5): of 1,303 saved headlines naming Nvidia, 42 are tagged with another company.
- Why no filter (A5): an old log holds 100 real stories with no tracked company, 52 with no ticker and 48 with only untracked tickers such as XOM, JPM and MSFT. "EIA Weekly Distillates Stocks 3.070M Barrel Draw..." had no ticker, channel or tag. The live feed brought 14 and 8 stories with no ticker on 2025-01-23 and 01-24. [benzinga/benzinga_news_errors.log]
- The Decider costs about 85 tokens per question; 9.09 cents bought 4.54 million tokens. [DriverWorkflow/DriverUpdateWorkflow.md, "Extra questions in the same grid"]
- The watch question (A5): on 140 real stories and 3 Driver names it found 15 of 15 real facts with 0 wrong yeses of 385 (420 questions: 15 where yes is right, 385 where no is right, 20 not scored). "Is this about [Driver]?" gave 2 wrong yeses. "Does this story report a change in [Driver]?" missed all 3 stories of a Fed hold. One run; cases picked and labeled by Fable. [Fable's notes folder, shared_watch_question_test_20261203]
- "Cannot be told" still allows the call (A8): on 50 real headline-only stories with no history, the Decider called 34 unclear. 29 of those arrived within 15 minutes of the announcement, and 1 was not timed (a misspelled name). Each of the 4 late ones had an earlier filing or story in our database. The Decider's three-way question is frozen there. [DriverWorkflow/ContextSearchEvidence/NewsFreshness50Headlines_20261203.md]
- The stronger model (A8): on ten real packets the Decider caught 2 of 3 repeats and dropped no new event; the clue question caught the third; Sonnet 5.5 was right on 10 of 10, in about 2 seconds and half a cent (pay-per-use equivalent) each. The clue question and the Sonnet prompt are frozen there. [DriverWorkflow/ContextSearchEvidence/NewsRepeatSonnetPilot_20261203.md]
- For the pending test (A8), our database holds 3,405 earnings headlines that arrived after the company's own 8-K the same day, and 1,308 dividend headlines (288 companies with two or more).
- Sector moves (for the Learner's instructions, section C): of 152,813 daily moves of 2.2 points or more against the market (796 companies, 831 trading days to 2026-04-27), 23% were under 2.2 points against the stock's own sector. In Energy, Utilities and Real Estate the sector moved the same way in 46% to 64% of such moves; in six other sectors in 11% to 22%. One run; cut-offs chosen by Fable. [live database, 2026-12-06]
- Updated stories (B7): of 348,670 saved stories, 340,699 (97.7%) have no update or one within 10 seconds of creation (195,374 within 2 seconds), 3,583 have one within 11 seconds to 5 minutes, and 4,388 a later one. This is the gap between the provider's two time stamps; it does not show whether the text changed. [live database, 2026-12-06]
- Added companies (B7): no case found. No saved story links to several companies; of 180 recent stories in the queue store, 1 is held in two versions, with the same ticker; in the old feed log no story's ticker list differed between copies. Intake rejected every message with several tickers, so an added ticker could not have left a trace. [live database; queue store; benzinga/benzinga_news_errors.log; 2026-12-06]
- No-ticker stories (B13): of the 24 distinct no-ticker headlines in benzinga/benzinga_news_errors.log (2025-01-23 and 01-24), 2 were market facts (an EIA weekly number, a Bank of Japan rate rise); the rest were commentary, politics, opinion, crypto and 2 test posts.

### CODEX

**Watchlist rule.** Use only watches already active at the live or replay cutoff, derived from `EXPLAINED_BY` links on each company’s qualifying daily moves. For a verified match from any source, use **Latest development or repeat** to decide whether to call each watching company.

- **Company-specific fact.** Match the verified fact to the earlier fact by Driver and subject (whose fact it is).
- **Shared fact.** Match watches based on genuinely shared facts for the same Driver. Market-wide events reach all matching watchers. Limited events reach only matching watchers identified as parties in the cited passage. If scope is unclear, save the fact without a watchlist call.

Put this [rule](../References/DRIVER_LearnerPredictor.md#predictor) under [Driver Central System (DCS) → After saving](DriverCentralSystem.md#6-not-decided-yet). Reference it from [DriverCreation → Terms and Way 2b](DriverCreation.md). Include the fact’s company in both watchlist definitions (none for a shared fact).

**DriverCreation → Feed news.** Use Decider’s tested question (Fable section A5) with the saved Driver name. Ask once per distinct active shared Driver on every feed story. Check a company-specific watch only when the feed tags the company to alert or the company the watch is about. Keep every new story with a tracked ticker. With none tracked, keep it only on a shared-watch yes.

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
2. **Outside research next.** Reuse the News record and fact links. Saving a research article adds no direct link from that article to a company. Keep the real publisher, distinguish external research from feed delivery and allow provider-only fields to be empty. As in feed news, `FOR_COMPANY` links each company-specific fact to its verified subject and is absent for shared facts. If the Learner ties Acme’s verified factory closure to Bolt’s qualifying move, Bolt watches closures at Acme. Checking that watch on a later feed story requires an Acme or Bolt tag.

   **Open for replay (B14).** Can later predictions in the same replay use a watch learned from an article the Learner finds on today’s web through Perplexity or another search service? Test the facts and figures against the original sources and verify that the cited versions were public before each replayed review. A new watch starts when that replay saves its explanation.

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
