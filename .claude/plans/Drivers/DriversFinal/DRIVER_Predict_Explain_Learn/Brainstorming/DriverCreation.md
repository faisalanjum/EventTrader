# Driver creation

*Everything here is a suggestion for the next bot; nothing is decided.*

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
- **Same Driver name at another company:** a separate decision that doesn't affect the design below. After any of the ways below proposes a new Driver, it goes through further checks; if a matching Driver exists, we may simply reuse it.
- **Predictor runs once per source and company:** once the Predictor has run on a source for a company (logged), it never runs on it again for that company, even if several of its triggers fire (see Way 2d). A story naming two companies gets one run per company. A field records that a source was already run, for that company, by the Predictor or the Learner. When the Learner runs (its trigger) is TBD, a later concern.
- **Predictor and Learner:** each may create new Drivers and DriverUpdates, but need not. Only the Learner creates EXPLAINED_BY links, the only trusted Driver-to-price attributions.
- **Cause and offset links:** every way of creating Drivers may also create related DriverUpdates used for OFFSET_BY / CAUSED_BY links.

**Historical replay and reading** (this is also a company's first setup)

*Settled: a company's first setup needs no separate reading of its past. The historical replay builds it.*

Replay
- First, Way 1 seeds the company with names to look for.
- Start 4 earnings releases before the company goes live. That's about a year, almost always including one 10-K.
- Exception: the significant-move trigger (Way 2a) runs over all of history in our database, not just this window.
- Replay runs until it reaches the present, including sources that arrived while it ran. Then the company switches to live.
- At each moment, replay sees only what was public then.

The Predictor workflow's two parts
- **Part 1, always, on each source it receives (see What part 1 reads):** read the source and record DriverUpdates, using the DriverUpdate workflow. Apply the Driver definition and fact rules in DRIVER_RULES.md to save eligible updates, including those outside the watchlist. Keep an eligible fact if its importance is uncertain. Use the usual checks to reuse or create a Driver. A source can yield zero updates.
- **Part 2, only if a trigger fires (Way 2):** make the call. Each call links to the saved facts relevant to that decision that were public before the call (to be reviewed: open question 3).

What part 1 reads
- **Filings:** Read every 8-K, 10-Q and 10-K, including on quiet days, in live and replay.
  - Default: read quiet filings fully. The other option is to check them only for watchlisted Drivers. Revisit it only if actual runs show the extra facts cost too much or clutter later predictions.
- **Transcripts:** Read every covered transcript in full, including Q&A, at its public time in live and replay. Make a second call only if the transcript adds new information that fires a trigger (a watchlisted Driver or a significant move). How to tell new from repeated: open question 1.
- **News:** Every news story gets a Decider check against each mentioned company's watchlist; when unsure, it counts as a yes. A "yes" sends the whole story to part 1. A story with a significant move goes to the Predictor (Way 2a), like any other source.

Speed
- Read filings in parallel, and possibly transcripts (one cached copy of each, shared by all readers). News is short, so it's read whole. Then match and save DriverUpdates one at a time, so two sources can't create the same new Driver twice, and only then make the call, so it uses checked DriverUpdates. Grading (scoring the call from prices) uses the call's saved decision time, price window, direction and prices, so any delay from waiting counts against the call. If saving turns out to delay calls noticeably in live use, revisit this.

Result at the switch to live: the company's Drivers, DriverUpdates and watchlist, plus its past calls and reviews.

**Ways a Driver is created**
1. **Company seeding:** once, at the start, give each company a list of names to look for, borrowed directly from at least 3 providers. It can also be a repeatable workflow, run for any company at any time. From the start of the replay, part 1 checks each source it reads for these names: the first find creates the Driver, later finds add DriverUpdates. Seed names don't trigger calls.
   - **Fiscal AI KPIs:** we have a script and stored KPIs for most companies; these give only specific keywords.
   - **Perplexity finance API**
   - **Distill API**
2. **Predictor run:** part 1 reads the sources listed in Historical replay and reading and may create Drivers. Part 2 makes a call when one of these triggers fires:
   - **a. Significant move (backward-looking):** a sealed bet. The Predictor runs over the source whose returns showed the significant move, as if returns were unknown, and makes a prediction. Along the way it may create new Drivers and DriverUpdates. In historical replay we filter for significant moves; live, we need a trigger for when a source's returns show a significant move. It runs only once returns are known, so this prediction is never used as an actual prediction.
   - **b. Watchlisted Driver found (forward-looking):** part 1 finds an update to one of the company's watchlisted Drivers, in live and replay, on every source, quiet days included. Along the way it may create new Drivers, including ones that explain the overall context. Live, it's an actual prediction. Why it also runs in replay: later live calls can then look back at every earlier call and review for that Driver, including the quiet ones where "no trade" was right because the Driver's past effect was small. To check: is there a better way to get the same benefit?
   - **c. Every earnings release:** in live and replay, even if no watchlisted Driver shows up.
   - **d. Several triggers on one source:** still one run. Live, returns aren't known yet, so the watchlisted or earnings trigger fires first, and that one run is an actual prediction. In replay, returns are already known, so the significant move is the trigger. Only a repeat: skip (open question 1).
3. **Learner run:** fires after each Predictor call. It may create new Drivers and DriverUpdates, and creates EXPLAINED_BY links (a separate concern for now). If no saved source explains the move, it searches outside sources such as Perplexity, Distill and the web, and saves the original articles it relies on. TBD: its exact trigger and how long after the call it runs, to get the most benefit and be ready to make the next predictions even better.
4. **Guidance (parked):** fetch guidance from all official filings and transcripts to create guidance Drivers and their DriverUpdates. Open whether it runs inside the same process as everything else (part 1, in replay and live) or as a separate process. Decide after studying how the old Guidance and GuidanceUpdate system ran, and reuse as much of it as possible.
5. **Curator agent (TBD):** a catch-all, like a "dreaming" agent, that runs in the background on a schedule (say, once a day).

**Open questions (later concerns)**, one at a time, by number:
1. **Same information from several sources (settle before calling this design complete):**
   - Transcripts and news can add DriverUpdates to existing Drivers or create new Drivers. So the same DriverUpdate can be created more than once, each linked to a different source: two news stories, a news story and a transcript, a news story and an 8-K, and so on. The key case is the transcript and news right after an earnings event, which may repeat what the earnings event already said.
   - **Suggestion:** when a trigger fires on a later source that only repeats information the Predictor already ran on, skip the run, because it would be a waste. If the later source adds anything new, run the Predictor as usual.
   - **Open:** how to tell that information is only a repeat. One option is a filter that checks whether a similar or exact DriverUpdate already exists.
2. **Edited stories (TBD):** we keep only the latest version of a story. Open: should an edit lead to new DriverUpdates at all, is it worth the cost, and how would it? If allowed, "runs once per source and company" would block a new Predictor run on the same story. One option: count an edited version as a new source for that rule, and let the repeat check decide whether to run.
3. **Predictor calls linking to DriverUpdates (TBD):** should a call link to the DriverUpdates it used? Unlike EXPLAINED_BY links, these call links would not put Drivers on the watchlist and are not trusted attributions.
4. **After a Driver is created for a company for the first time** (decide when we finalize DriverUpdates; remind me once this Driver-creation file is finished). Two separate yes/no questions; we may do both, either or neither:
   - **a. Fill in its history?** Find it in every past source and record its past DriverUpdates. Then, when it's detected live, the Predictor can see how the stock moved the past times it appeared. Unsure whether that improves predictions, and whether it's worth the cost and the extra processes. Judge usefulness first: skip or delay anything unnecessary, but still think it through.
   - **b. Keep updating it from now on?** Filings and transcripts are read fully anyway (see Historical replay and reading), so it's updated from them. News is only checked for watchlisted Drivers, so a Driver that isn't watchlisted isn't looked for in news; what we'd gain by looking is still open.
5. **Research articles and companies (TBD; see to-do item 5):** a research article is one the Learner saves while researching a move. Later we decide whether it links to one company, several, or none. A source's returns are stored on its links to companies, so an article linked to no company has no returns. Once that decision is made, re-check the ground rule "Every source has returns".
6. **Full history for the watchlist trigger too?** Should the watchlisted trigger (Way 2b) also run over all of history, or only the 4-release window? (To discuss.)

**Also open, written where they belong** (read them there):

7. Watchlisted Driver definition: check it (Terms)
8. When the Learner runs (Ground rules; Way 3)
9. Watchlist trigger in replay: is there a better way to get the same benefit? (Way 2b)
10. Guidance: same process or a separate one? (Way 4)
11. Curator agent: TBD (Way 5)
12. Separate Predictor workflows per source: later (Ground rules)
13. Same Driver name at another company: separate decision (Ground rules)
