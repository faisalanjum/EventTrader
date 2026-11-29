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
- **Predictor runs once per source and company:** once the Predictor has run on a source for a company (logged), it never runs on it again for that company, even if both of its triggers fire (a significant move and a watchlisted Driver detected; see Way 2c). A story naming two companies gets one run per company. A field records that a source was already run, for that company, by the Predictor or the Learner. When the Learner runs (its trigger) is TBD, a later concern.
- **Predictor and Learner:** each may create new Drivers and DriverUpdates, but need not. Only the Learner creates EXPLAINED_BY links, the only trusted Driver-to-price attributions.
- **Cause and offset links:** every way of creating Drivers may also create related DriverUpdates used for OFFSET_BY / CAUSED_BY links.

**Ways a Driver is created**
1. **Company seeding:** once, at the start, give each company an initial set of Drivers by borrowing Driver lists directly from at least 3 providers. It can also be a repeatable workflow, run for any company at any time.
   - **Fiscal AI KPIs:** we have a script and stored KPIs for most companies; these give only specific keywords.
   - **Perplexity finance API**
   - **Distill API**
2. **Predictor run:** the Predictor workflow has 2 triggers (a and b; a possible third, earnings releases, is in Open questions); c covers both firing on one source:
   - **a. Significant move (backward-looking):** a sealed bet. The Predictor runs over the source whose returns showed the significant move, as if returns were unknown, and makes a prediction. Along the way it may create new Drivers and DriverUpdates. In historical replay we filter for significant moves; live, we need a trigger for when a source's returns show a significant move. It runs only once returns are known, so this prediction is never used as an actual prediction.
   - **b. Watchlisted Driver detected (forward-looking):** we constantly look for each company's watchlisted Drivers. A detection triggers the Predictor, which records DriverUpdates for the watchlisted and other Drivers. It creates new Drivers if it finds ones that could drive the predicted move, or ones that explain the overall context (see Way 4). Used for actual predictions.
   - **c. Both triggers on one source:** live, returns aren't known yet, so the watchlisted trigger fires first, and that one run is an actual prediction. In historical replay (if the watchlisted trigger is used there; see Open questions), returns are already known, so the significant move is the trigger.
3. **Learner run:** fires after each Predictor run. It may create new Drivers and DriverUpdates, and creates EXPLAINED_BY links (a separate concern for now). TBD: its exact trigger and how long after the Predictor it runs, to get the most benefit and be ready to make the next predictions even better.
4. **Continued company context at earnings events (not yet decided):** a separate section of the Predictor workflow could ask it to create new Drivers and DriverUpdates that help us understand the company structurally or explain a Driver's context, even if they don't move prices right away. Alternatively, the curator agent (below) could do this.
5. **Guidance (parked; defined later as its own step):** every quarter, fetch guidance from all official filings and transcripts, whatever else happens, to create guidance Drivers and their DriverUpdates. Study the old Guidance/GuidanceUpdate triggers and update processes, and reuse as much as possible.
6. **Curator agent (TBD):** a catch-all, like a "dreaming" agent, that runs in the background on a schedule (say, once a day).

**Open questions (later concerns)**, one at a time, by number:
1. **Same information from several sources (settle before calling this design complete):**
   - Transcripts and news can add DriverUpdates to existing Drivers or create new Drivers. So the same DriverUpdate can be created more than once, each linked to a different source: two news stories, a news story and a transcript, a news story and an 8-K, and so on. The key case is the transcript and news right after an earnings event, which may repeat what the earnings event already said.
   - **Suggestion:** when a trigger fires on a later source that only repeats information the Predictor already ran on, skip the run, because it would be a waste. If the later source adds anything new, run the Predictor as usual.
   - **Open:** how to tell that information is only a repeat. One option is a filter that checks whether a similar or exact DriverUpdate already exists.
2. **Edited stories (TBD):** we keep only the latest version of a story. Open: should an edit lead to new DriverUpdates at all, is it worth the cost, and how would it? If allowed, "runs once per source and company" would block a new Predictor run on the same story. One option: count an edited version as a new source for that rule, and let the repeat check decide whether to run.
3. **Predictor calls linking to DriverUpdates (TBD):** should a call link to the DriverUpdates it used? Unlike EXPLAINED_BY links, these call links would not put Drivers on the watchlist and are not trusted attributions.
4. **After a Driver is created for a company for the first time** (decide when we finalize DriverUpdates; remind me once this Driver-creation file is finished). Two separate yes/no questions; we may do both, either or neither:
   - **a. Fill in its history?** Find it in every past source and record its past DriverUpdates. Then, when it's detected live, the Predictor can see how the stock moved the past times it appeared. Unsure whether that improves predictions, and whether it's worth the cost and the extra processes. Judge usefulness first: skip or delay anything unnecessary, but still think it through.
   - **b. Keep updating it from now on?** That means looking for it in every new source. If it's watchlisted (the Drivers we trade), we already look for it (Way 2b), so the same check can also record its DriverUpdates. If it's not, what we'd gain is still open.
5. **Earnings release as a third Predictor trigger (open):** should the Predictor also run at every earnings release, live and replay, even if neither trigger fires? Leaning yes, especially for live. Weigh its value against the cost.
6. **Watchlisted trigger in historical replay?** Should a watchlisted Driver trigger the Predictor during historical replay, or only live? See Way 2c.
7. **Research articles and companies (TBD; see to-do item 5):** a research article is one the Learner saves while researching a move. Later we decide whether it links to one company, several, or none. A source's returns are stored on its links to companies, so an article linked to no company has no returns. Once that decision is made, re-check the ground rule "Every source has returns".

**Also open, written where they belong** (read them there):

8. Watchlisted Driver definition: check it (Terms)
9. When the Learner runs (Ground rules; Way 3)
10. Context at earnings events: not yet decided (Way 4)
11. Guidance: parked (Way 5)
12. Curator agent: TBD (Way 6)
13. Separate Predictor workflows per source: later (Ground rules)
14. Same Driver name at another company: separate decision (Ground rules)
