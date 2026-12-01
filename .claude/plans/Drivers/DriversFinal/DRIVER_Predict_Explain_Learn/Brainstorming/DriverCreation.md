# Driver creation

*Everything here is a suggestion for the next bot, except lines marked "Settled".*

**Terms**
- **Source:** any text in our database: files, filings of any type, transcripts, news or anything else.
- **Significant move:** abs(stock return − S&P 500 return) > threshold, in any of the 3 horizons (hourly, session, daily). The threshold is a variable for now, so changing it doesn't change the design.
- **Watchlisted Driver:** when the Learner links a DriverUpdate to a company's price move (EXPLAINED_BY), that DriverUpdate's Driver goes on that company's watchlist. (To check: consistent with the current design, and nothing missing.)

**Time frame**
To decide when and how Drivers and DriverUpdates are created and updated, and which process does it, split time into:
1. **Earnings events**
2. **Between earnings events:** mostly news (company, sector or macro), plus non-earnings 8-K filings

**Ground rules**
- **Same process for historical and live:** ideally, historical (= replay or backfill) and live detection follow the exact same process, to keep new machinery to a minimum. A true/false field may tell the two apart if needed.
- **Every source has returns:** all sources in our Neo4j database carry returns for the 3 horizons, updated automatically. Research articles may be an exception; see Open questions.
- **One Predictor workflow for now:** the same process for every source. Separate workflows per source are a later concern.
- **REUSE - Same Driver across series and another companies:** covered by rule 2.42 in DRIVER_RULES.md. After any of the ways below proposes a new Driver, it goes through further checks; if a matching Driver exists, we may simply reuse it.
- **One call per source and company:** the Predictor makes at most one call on a source for each company, even if several of its triggers fire (see Way 2d). A story naming two companies gets one call per company. A field records that a source was already run, for that company, by the Predictor or the Learner. When the Learner runs after a call is TBD, a later concern.
- **Predictor and Learner:** neither saves Drivers or DriverUpdates. Each may point the DCS to passages that mattered, and the DCS saves what they hold. Only the Learner may ask for EXPLAINED_BY links, the only trusted Driver-to-price attributions; the DCS saves them.
- **Cause and offset links:** every way of creating Drivers may also create related DriverUpdates used for OFFSET_BY / CAUSED_BY links.

**Historical replay and reading** (this is also a company's first setup)

*Settled: a company's first setup needs no separate reading of its past. The historical replay builds it.*

Replay
- First, Way 1 seeds the company with names to look for.
- Replay covers all of history in our database, in date order, and all call triggers (Way 2) run over all of it.
- Full-reading window: the last 4 earnings releases before the company goes live. That's about a year, almost always including one 10-K. Before the window, quiet sources get only the watchlist check; a full read and a call happen only when a trigger fires.
- Replay runs until it reaches the present, including sources that arrived while it ran. Then the company switches to live.
- At each moment, replay sees only what was public then.

Who reads and who calls
- **The DCS, always, on each source it receives (see What the DCS reads):** it reads the source and saves DriverUpdates. What it saves, and when it makes a new Driver, is in DriverCentralSystem.md. A source can yield zero updates.
- **The Predictor, only if a trigger fires (Way 2):** make the call using the evidence provided, and record the Predictor's own theory in the call reason. The Predictor has no "Part 1": it saves nothing. After a call it may point the DCS to passages that mattered. Whether the Predictor also receives the full filing remains open.

What the DCS reads
- **Filings:** Read every 8-K, 10-Q and 10-K (and their amendments) fully, exhibits included, on quiet days too: always in live, and in replay only inside the full-reading window. That's the default for quiet filings; the other option is to check them only for watchlisted Drivers. Revisit it only if actual runs show the extra facts cost too much or clutter later predictions.
- **Transcripts:** Read every covered transcript in full, including Q&A, at its public time in live and in the full-reading window. Make a second call only if the transcript adds new information that fires a trigger (a watchlisted Driver or a significant move). How to tell new from repeated: open question 1.
- **News:** Every news story gets a Decider check against each mentioned company's watchlist; when unsure, it counts as a yes. A "yes" sends the whole story to the DCS. A story with a significant move goes to the Predictor (Way 2a), like any other source. If the DCS has not processed that story yet, it does so first.

Speed
- Read filings in parallel, and possibly transcripts (one cached copy of each, shared by all readers). News is short, so it's read whole. Then match and save DriverUpdates one at a time, in publication order, and only then make the call, so it uses checked DriverUpdates. Grading (scoring the call from prices) uses the call's saved decision time, price window, direction and prices, so any delay from waiting counts against the call. If saving turns out to delay calls noticeably in live use, revisit this.

Result at the switch to live: the company's Drivers, DriverUpdates and watchlist, plus its past calls and reviews.

**Ways a Driver is created**
1. **Company seeding:** once, at the start, give each company a list of names to look for, borrowed directly from at least 3 providers. The DCS does this itself, for any company at any time. From the start of the replay, the DCS checks each source it reads for these names: the first find creates the Driver (or reuses a matching one), later finds add DriverUpdates. Seed names don't trigger calls.
   - **Fiscal AI KPIs (also called "fiscal KPI"):** we have a script and stored KPIs for most companies; these give only specific keywords.
   - **Perplexity finance API**
   - **Distill API**
2. **Predictor run:** the Predictor creates nothing itself. After a call it may point the DCS to passages that mattered, and the DCS may create Drivers from them. It makes a call when one of these triggers fires:
   - **a. Significant move (backward-looking):** a sealed bet. The Predictor runs over the source whose returns showed the significant move, as if returns were unknown, and makes a prediction. In historical replay we filter for significant moves; live, we need a trigger for when a source's returns show a significant move. It runs only once returns are known, so this prediction is never used as an actual prediction.
   - **b. Watchlisted Driver found (forward-looking):** the DCS finds an update to one of the company's watchlisted Drivers, in live and replay, on every source, quiet days included. Live, it's an actual prediction. Why it also runs in replay: later live calls can then look back at every earlier call and review for that Driver, including the quiet ones where "no trade" was right because the Driver's past effect was small. To check: is there a better way to get the same benefit?
   - **c. Every earnings release:** in live and replay, even if no watchlisted Driver shows up.
   - **d. Several triggers on one source:** still one call. Triggers count in time order, in live and replay alike. A watchlisted or earnings trigger fires when the source arrives; live, that's an actual prediction. A significant move is known only later, so if a call already exists for that company and source, it's reused. Only a repeat: skip the call (open question 1).
3. **Learner run:** fires after each Predictor call. It also fires at each trading day's close, after the day's usual runs, for every company with a significant daily move and no Predictor call that day (daily returns are on the Date nodes), in live and in replay over all of history. It may point the DCS to passages that mattered and ask it for EXPLAINED_BY links (a separate concern for now); the DCS saves both. If no saved source explains the move, it searches outside sources such as Perplexity, Distill and the web, and saves the original articles it relies on. TBD: its exact trigger after a call and how long after the call it runs, to get the most benefit and be ready to make the next predictions even better.
4. **Guidance:** the DCS itself handles guidance in the filings and transcripts it processes, creating guidance Drivers and their DriverUpdates, in the same process as everything else, in replay and live. *Settled: there is no separate guidance process.* Whether older quiet sources are also read for guidance is open (DriverCentralSystem.md, "Which sources"). Reuse as much as possible of what the old Guidance and GuidanceUpdate system learned.
5. **Curator agent (TBD):** a catch-all, like a "dreaming" agent, that runs in the background on a schedule (say, once a day). It saves nothing itself: it points the DCS to passages that mattered.
6. **Surprise:** when a source states a surprise and the DCS saves the result or guidance it is about from that same source, the DCS saves the surprise too and creates its Driver if none exists (see DriverCentralSystem.md).

**Open questions (later concerns)**, one at a time, by number:
1. **Same information from several sources (settle before calling this design complete):**
   - Transcripts and news can add DriverUpdates to existing Drivers or create new Drivers. So the same DriverUpdate can be created more than once, each linked to a different source: two news stories, a news story and a transcript, a news story and an 8-K, and so on. The key case is the transcript and news right after an earnings event, which may repeat what the earnings event already said.
   - **Suggestion:** when a trigger fires on a later source that only repeats information the Predictor already made a call on, skip the call, because it would be a waste; the DCS still saves its DriverUpdates. If the later source adds anything new, make the call as usual.
   - **Open:** how to tell that information is only a repeat. One option is a filter that checks whether a similar or exact DriverUpdate already exists.
2. **Edited stories (TBD):** we keep only the latest version of a story. Open: should an edit lead to new DriverUpdates at all, is it worth the cost, and how would it? If allowed, "one call per source and company" would block a new call on the same story. One option: count an edited version as a new source for that rule, and let the repeat check decide whether to make a call.
3. **Predictor calls linking to DriverUpdates (TBD):** should a call link to the saved DriverUpdates it actually used and that were public before the call? It would not link to every DriverUpdate saved from that source. The Predictor would ask the DCS for these links, and the DCS would save them. Unlike EXPLAINED_BY links, these call links would not put Drivers on the watchlist and are not trusted attributions.
4. **After a Driver is created for a company for the first time** (decide when we finalize DriverUpdates; remind me once this Driver-creation file is finished). Two separate yes/no questions; we may do both, either or neither:
   - **a. Fill in its history?** Find it in every past source and record its past DriverUpdates. Then, when it's detected live, the Predictor can see how the stock moved the past times it appeared. Unsure whether that improves predictions, and whether it's worth the cost and the extra processes. Judge usefulness first: skip or delay anything unnecessary, but still think it through.
   - **b. Keep updating it from now on?** Filings and transcripts are read fully anyway (see Historical replay and reading), so it's updated from them. News is only checked for watchlisted Drivers, so a Driver that isn't watchlisted isn't looked for in news; what we'd gain by looking is still open.
5. **Research articles and companies (TBD; see to-do item 5):** a research article is one the Learner saves while researching a move. Later we decide whether it links to one company, several, or none. A source's returns are stored on its links to companies, so an article linked to no company has no returns. Once that decision is made, re-check the ground rule "Every source has returns".

**Also open, written where they belong** (read them there):

6. Watchlisted Driver definition: check it (Terms)
7. When the Learner runs after a call (Ground rules; Way 3)
8. Watchlist trigger in replay: is there a better way to get the same benefit? (Way 2b)
9. *Settled: the DCS handles guidance itself, with no separate process (Way 4).*
10. Curator agent: TBD (Way 5)
11. Separate Predictor workflows per source: later (Ground rules)
12. Whether the Predictor also receives the full filing (Who reads and who calls)
