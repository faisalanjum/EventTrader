# Driver Central System (DCS)

The DCS is the only one that saves Drivers and facts. It makes a new Driver only when a fixed rule or a workflow says so.

This file says when the DCS acts. DRIVER_RULES.md says how a fact is checked and saved.

## Shared instruction for workflow prompts

Include this instruction in the Predictor, Learner and Curator prompts.

**Start with the facts you used or flagged. Send one request with a flat list, one item per selected fact.** For each fact it used, the Predictor saves the fact ID or the source, exact locations and fact statement with the call. Any workflow may also flag facts it already noticed during its own work. The Predictor writes why it made the call. The Learner writes its own explanation when reviewing a call or price move. Keep your calculations and conclusions in your own explanation.

- Start with no IDs selected. Add a supplied DriverUpdate ID only when its saved statement itself supports the whole selected fact for the right subject and period. If you used two saved facts, cite each in its own item.
- Otherwise, give the source ID, exact supporting locations and a short statement of the fact. For a filing or amendment, use its own SEC filing ID (accession number). The DCS may create a Driver from your item only if your statement and evidence identify one specific fact. Repeat the reference on each item. Cite all necessary passages or cells, including the row label, column heading, units, footnote or question and confirming answer where needed. Preserve attribution, timing, conditions, negation and uncertainty. Omit unsupported items. Zero items is valid.
- Every Predictor or Learner item includes the boolean `request_link`. `true` requests a link to the known target for that item. For the Predictor, this is its saved call, and it sends `true` only for a fact that call used. The Learner requests an `EXPLAINED_BY` link only if it judges the fact helped explain the affected company’s move on the trading day under review. That item also gives a short reason and `stock_impact`: `long` (pressure up) or `short` (pressure down). `weightage` (strength) and `confidence` are optional (fields: DRIVER_RULES.md A2.3). If the review covers several moves, the item names the company and trading day it explains. A fact that explains two moves gets two items. `false` requests no call or price-move link.

**Example.** Paragraph 7 of Acme filing F says Q3 sales rose 5% year over year to $100M and were higher than analysts expected. U7 is the saved fact ID for the sales result. Here the Predictor requests links for the facts it used.

1. Used the result alone → `U7` with `request_link = true`.
2. Used the comparison alone → “Filing F, paragraph 7. Acme’s Q3 sales were higher than analysts expected” with `request_link = true`.
3. Used both → send both items. Without `U7`, cite filing F, paragraph 7 in each item and name the fact you used.

Even when the DCS saves both facts, the sales result links to the call only if the Predictor cited it separately and requested that link.

In one review, the Learner could send the comparison in item 2 with `request_link = true`, the reason “investors bought on the sales beat” and `stock_impact = long`, and “Filing F, paragraph 8. Acme renewed its credit line” with `request_link = false`. Only the comparison is proposed as an explanation of the move.

| What the source says | How to group it |
|---|---|
| Results | Keep one reading's amount or range, units and stated change together. Separate readings that differ in subject, measure, period, business segment or basis (reported versus adjusted, year-over-year versus quarter-over-quarter). Identify whose fact it is even when reviewing another company's stock. |
| Forecasts | Identify the forecaster and whether management confirmed a company outlook. Separate forecasters, decisions and conditional alternatives, even at equal values. Keep one revision's old and new values together. Expected sales growth of 5% differs from raising the sales forecast by 5%. |
| Comparisons with expectations | Cite each stated comparison you used. For a result, the comparison can be with analyst consensus or the company's earlier confirmed guidance. For confirmed guidance, it can be with consensus. Keep “above,” “below” or “in line” as stated. Cite the consensus estimate separately only if you used the estimate itself. |
| Actions and conditions | Distinguish a standing condition, plan, rumor, prediction and completed event. “We expect FDA approval” supports a prediction. Approval needs its own evidence. Cite a guidance withdrawal once across all measures it covers. Cite each replacement or explicitly retained forecast you used separately. |
| Causes | If you used a result and its stated cause or offset, name each in its own item. Both items cite the exact connecting words and their location, even when using saved fact IDs. |
| Repeats and conflicts | Combine compatible details of one occurrence in the same source text. Give distinct occurrences, conflicting figures and separate publications their own items. |

## Words

- **Fact:** one DriverUpdate. Example: "Q3 sales were $100M."
- **Source:** one filing with all its exhibits, one earnings-call transcript, one news story or one saved article. DRIVER_RULES.md calls this a "source event".
- **Known Driver:** a Driver we already track for this company. It has a saved fact for this company, or it is on this company's watchlist.
- **Watchlist:** the Drivers the Learner once tied to a price move of this company. The fact behind one may belong to another company (DRIVER_RULES.md Picture E).
- **Starting name:** a name on a company's starting list. The DCS gets the list once, when the company is set up, from 3 providers (Fiscal AI, Perplexity Finance, Distill). A starting name is not a Driver yet (DRIVER_RULES.md 2.36). It leaves the list when its Driver gets a first fact for this company.
- **Guidance:** the company's own forecast of a measure or condition, such as sales or margin (DRIVER_RULES.md 1.5). "We expect FDA approval" is not guidance; it is an action forecast (10.5). A forecast the company takes back is found the same way, but saved once as an action fact (4.18).
- **Passage:** one paragraph, or one table with its heading.
- **Pile:** the passages of one source that match one question.
- **Item:** one entry in a workflow’s request identifying one specific fact.
- **Link request:** a Predictor or Learner item with `request_link = true`. A link explaining a price move is called EXPLAINED_BY.
- **Call:** one prediction by the Predictor: buy, sell or no trade. It is not an earnings call.

## 1. Who does what

**The DCS**

- Only the DCS saves Drivers, their facts and their links.
- Only the DCS has the five prompts, one for each fact type (DRIVER_RULES.md 1.5).
- The DCS never decides on its own that something new is worth a Driver. Section 2 says when it makes one.
- The DCS only works out what a fact says, which Driver it goes under, and whether the source says one fact drove or offset another.
- The DCS handles guidance and starting names itself. No workflow does that.

**The workflows: Predictor, Learner, Curator**

- A workflow does not need to know the Driver rules (DRIVER_RULES.md).
- A workflow may cite facts. Only the Predictor and Learner may request links.
- **Predictor:** makes calls from what it is given. It has no "Part 1": it does not read sources to save facts. After saving its call, it may send its items to the DCS.
- **Learner:** may flag missed facts during any review. It requests EXPLAINED_BY links for facts it judges helped explain a price move. If it used an outside article, it first saves that article as a source.
- **Curator:** catches up from time to time by pointing out facts for the DCS.

## 2. When a new Driver is made

The DCS makes a new Driver in these cases only:

1. A starting name gets its first fact.
2. The company gives guidance, or takes guidance back.
3. A workflow item identifies one specific fact that its cited evidence supports.
4. A source states a surprise (example: "sales beat what analysts expected"), and the result or guidance it is about is saved from that same source (DRIVER_RULES.md 4.1, 4.14).

A fact that has no known Driver and fits none of these cases is not saved on its own. A workflow can point to it later.

How it is made is in DRIVER_RULES.md. In short:

1. The AI names the Driver blind: from the source's own words, without seeing any saved name or starting name (1.14).
2. Only then the DCS looks for a saved Driver that means the same thing, and uses it if found (2.40, 2.43).
3. A second AI checks that choice (8.2).
4. A new Driver is always made together with its first fact (2.35).

## 3. What the DCS does with a source

The DCS does these steps once for each company the source is linked to in our database.

1. **Cut.** Code cuts the source into passages.
2. **Ask.** Each passage gets these questions:
    - "Is this about [Driver]?" One question for each known Driver.
    - "Is this about [name]?" One question for each starting name.
    - "Does this hold a [fact type] fact?" One question for each of the five fact types. More than one can be yes.

    Known guidance Drivers and known surprise Drivers get no question of their own. The fact-type questions find them.
3. **Make piles.** Each known Driver and each starting name gets a pile of its passages. All passages with a yes for guidance make the guidance pile. All passages with a yes for surprise make the surprise pile. An empty pile is done, but only if the Ask step worked: a failed Ask is not an empty pile (DRIVER_RULES.md 8.14).
4. **Pick the prompts.**
    - A known Driver's pile goes to the prompt of that Driver's own type.
    - A starting name's pile goes to the prompt of each fact type that got a yes in it.
    - The guidance pile goes to the guidance prompt, and the surprise pile to the surprise prompt. No other pile goes to those two prompts. A forecast taken back is handled by the guidance prompt too.
    - Example: "Q3 sales were $100M, beating the $95M consensus" sits in the sales pile and in the surprise pile. The metric prompt reads the first, the surprise prompt the second.
    - A yes only sends a pile to a prompt. The prompt decides if there really is a fact.
    - A pile that goes to no prompt is done.
5. **Write the fact.** One AI call for each pile and prompt. It gives back facts, or says "nothing new".
    - Each prompt is one shared part plus a part for its fact type.
    - **Shared instruction for causes and offsets.** If the source explicitly says your fact drove or offset another result, or another factor drove or offset yours, identify the result, the factor, and whether it drove or offset the result. For each link, quote the shortest exact passage that names both the result and the factor and states how that factor drove or offset the result. Use the whole sentence when needed. Give its location.
    - For a known Driver's own prompt, the call also gets the Driver's meaning and its last fact: the latest one that was public before this source (allowed by DRIVER_RULES.md 1.14).
    - Every other call names the Driver blind (section 2).
6. **Place, check and save.** Done as DRIVER_RULES.md says (Picture A, 8.2, 8.14).
    - The check also makes sure the fact is really about its pile's Driver, starting name, guidance or surprise. Example: a profit fact found in the sales pile does not count there.
    - A new Driver is made only in the cases of section 2.
    - **Cause and offset links** (DRIVER_RULES.md 3.53)
        - **Check.** Either fact’s call may report the link. Both ends must be distinct, verified facts from the same source that independently qualify for saving. The DCS uses any supplied IDs and the cited evidence, including the period or table cell when needed, to identify the exact pair. The facts may have different supporting passages. One workflow item is enough when its evidence identifies the other already-saved fact. An independent AI checks that the cited evidence identifies those exact two facts and that the connecting quote establishes the proposed link type and direction. If several pairs still fit, skip that link.
        - **Save.** Keep each report for the current source or request. Once both fact IDs are available, save the verified link from result to factor (`CAUSED_BY` or `OFFSET_BY`) with its quote, once per pair and link type. Reuse existing IDs. At completion, skip unresolved links and keep the verified facts.
7. **After saving.** Not decided yet. See section 6.

## 4. What the DCS does with a workflow's request

Keep the request exactly as sent before processing its first item. A copy in the workflow’s own saved output is enough. The DCS handles each item once: an item is never sent again, reworded or rechecked later. After a crash, the DCS resumes only items it knows it never started. It leaves alone any item that was attempted or held, or whose status is unclear.

For an item with a saved fact ID, use the usual ID checks below. If it also cites connecting words, apply only the cause and offset instructions in section 3, steps 5 and 6 to those words. Decide any requested call or price-move link independently.

**For each item without a saved fact ID**

1. The source must already be saved. If the DCS has yet to process it under section 3, run section 3 first. Facts that qualify there are saved independently of this item.
2. The cited evidence gets the five fact-type questions. It goes to the prompt of each fact type that got a yes, with the item’s statement, so the prompt knows which fact is meant.
3. In steps 5 and 6 of section 3, check the item's words against its cited evidence before saving. Text the item did not cite cannot prove the named fact. If that evidence does not support the named fact, or several facts there fit the wording, stop this item. Otherwise, save the verified fact and any verified companion the rules require, such as the matching result or confirmed guidance for a surprise (DRIVER_RULES.md 4.14).
4. A fact already saved from that source is not saved twice. It may gain a detail (DRIVER_RULES.md 5.3).
5. For a Predictor or Learner item, apply the link rules below in the same step.

**Links for items citing a saved fact ID or a passage**

Apply `request_link` to each Predictor or Learner item independently. With `false`, save or reuse the verified fact and leave existing links in place. With `true`, link the item’s own fact: the cited ID, or the one fact saved or reused for this item. A companion gets a link only through its own item. A stopped item gets no link (DRIVER_RULES.md 1.16).

- Link a fact to a call only through an item the Predictor saved with that call. For a cited ID, check that the Predictor saw that exact ID. For cited text, check that the Predictor saw the exact passage in that source when it made the call.
- For a requested Learner link, use EXPLAINED_BY for the affected company’s move on the trading day under review, or for the move the item names. The link stores the item’s reason, `stock_impact`, `weightage` and `confidence` (DRIVER_RULES.md A2.3). If the reason, `stock_impact`, company or day is missing or invalid, save the fact alone. An invalid `weightage` or `confidence` is saved as blank.
- Before saving a requested link, code checks that the fact and the call or price move both exist.

## 5. How "Ask" works today (tested idea, not final)

- The Decider answers each question for each passage with a score from 0 to 1. A score above a tested cut-off counts as yes.
- The fact-type questions go in the same request as the Driver questions.
- "Was guidance taken back?" is its own question, worded "withdrawal of the company's guidance or outlook". Its passages join the guidance pile.
- For a 10-K, a second AI reader also reads the whole filing. What it finds goes into the same piles.
- A short news story is not cut. The whole story is one passage.
- Test results: [Driver updates from new filings](../../DriverWorkflow/DriverUpdateWorkflow.md).

## 6. Not decided yet

- **After saving.** The plan: the DCS starts the Predictor when a Driver on the company's watchlist gets a new fact, and it starts the Learner and the Curator. The exact rules and timing are open. So is who starts a call for an earnings release or a big price move.
- **Which sources.** Which sources the DCS goes through, and which questions each one gets (news, old history).
- **Repeats.** How to tell that a new fact only repeats an old one, so no needless call starts.
- **Late Drivers.** A Driver made late has no facts from before. DRIVER_RULES.md 8.16 looks back 12 months for a new metric Driver. Do we keep, widen or drop that?
- **Analyst forecasts.** An analyst's forecast about a tracked measure is saved today only if its Driver already exists. Should it get its own case in section 2, like the surprise?
- **Requests.** How an exact location is written. How proof of what the Predictor saw is stored. Links for hourly or session moves, from a review to its call, and for facts a review cites.
- **Workflow explanations.** Which nodes store the Predictor’s reason for a call and the Learner’s explanation of a review?
- **Shared facts.** Facts that belong to several companies at once.
- **"As deterministic as possible."** That is the aim for the DCS. What it means is open.

## 7. Not tested yet

- Writing full, correct facts from piles.
- Whether a pile shows enough (headings, units, footnotes). If not, the call must be able to open the rest of the source.
- The fact-type questions on long sources: earnings releases and earnings-call transcripts. So far they were tested on one 10-Q and 12 news headlines.
- Whether a fact-type question should name the topic. Each way was tested once.
- The "guidance taken back" question.
- The right cut-off for each kind of source.
- The cause and offset check: one small test (16 new 10-Q passages, 313 pairs) found every real link with the Decider and Sonnet (Haiku missed 1). Wrong yeses out of 240: Decider 5, Haiku 2, Sonnet 0. Use Sonnet for now. Not tested yet: let the Decider answer and send only its unsure scores to Sonnet.

## 8. Where DRIVER_RULES.md still says something else

Where the two files disagree, this file is the newer decision. These rules there still need updating:

- **2.33 and 8.16:** they let any new source create a new Driver. Section 2 here allows only four cases.
- **1.14:** it lets a search name only a known Driver. Here a search also names a starting name.
- **8.16:** it looks back 12 months for a new metric Driver. Here that is still open (section 6, "Late Drivers").
- **8.14 and 8.15:** they do not say how a workflow's request is handled. Here each item is handled once, and a requested link is never added later (section 4).
- **3.53:** it saves a cause or offset link together with both facts. Here the current source or request may establish the link even when one or both facts were saved earlier (section 3, step 6).
- **A2.3:** `confidence` cannot be blank there. Here it may be.
