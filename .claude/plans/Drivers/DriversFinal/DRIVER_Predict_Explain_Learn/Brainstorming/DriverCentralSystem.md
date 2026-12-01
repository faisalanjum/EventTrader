# Driver Central System (DCS)

The DCS is the only one that saves Drivers and facts. It makes a new Driver only when a fixed rule or a workflow says so.

This file says when the DCS acts. DRIVER_RULES.md says how a fact is checked and saved.

## Words

- **Fact:** one DriverUpdate. Example: "Q3 sales were $100M."
- **Source:** one filing with all its exhibits, one earnings-call transcript, one news story or one saved article. DRIVER_RULES.md calls this a "source event".
- **Known Driver:** a Driver we already track for this company. It has a saved fact for this company, or it is on this company's watchlist.
- **Watchlist:** the Drivers the Learner once tied to a price move of this company. The fact behind one may belong to another company (DRIVER_RULES.md Picture E).
- **Starting name:** a name on a company's starting list. The DCS gets the list once, when the company is set up, from 3 providers (Fiscal AI, Perplexity Finance, Distill). A starting name is not a Driver yet (DRIVER_RULES.md 2.36). It leaves the list when its Driver gets a first fact for this company.
- **Guidance:** the company's own forecast of a measure or condition, such as sales or margin (DRIVER_RULES.md 1.5). "We expect FDA approval" is not guidance; it is an action forecast (10.5). A forecast the company takes back is found the same way, but saved once as an action fact (4.18).
- **Passage:** one paragraph, or one table with its heading.
- **Pile:** the passages of one source that match one question.
- **Pointed passage:** a passage a workflow sends to the DCS to say "this mattered".
- **Link request:** a workflow asks the DCS to tie a saved fact to a call or a price move. A link to a price move is called EXPLAINED_BY.
- **Call:** one prediction by the Predictor: buy, sell or no trade. It is not an earnings call.

## 1. Who does what

**The DCS**

- Only the DCS saves Drivers, their facts and their links.
- Only the DCS has the five prompts, one for each fact type (DRIVER_RULES.md 1.5).
- The DCS never decides on its own that something new is worth a Driver. Section 2 says when it makes one.
- The DCS only works out two things: what a fact says, and which Driver it goes under.
- The DCS handles guidance and starting names itself. No workflow does that.

**The workflows: Predictor, Learner, Curator**

- A workflow does not need to know the Driver rules (DRIVER_RULES.md).
- A workflow can send the DCS only two things: a pointed passage, or a link request.
- **Predictor:** makes calls from what it is given. It has no "Part 1": it does not read sources to save facts. After a call, it can send pointed passages. It can also ask to link saved facts to that call.
- **Learner:** explains price moves. It can send pointed passages. It can ask for EXPLAINED_BY links. If it used an outside article, it first saves that article as a source.
- **Curator:** catches up from time to time. It can send pointed passages only.

## 2. When a new Driver is made

The DCS makes a new Driver in these cases only:

1. A starting name gets its first fact.
2. The company gives guidance, or takes guidance back.
3. A workflow sends a pointed passage.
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
    - For a known Driver's own prompt, the call also gets the Driver's meaning and its last fact: the latest one that was public before this source (allowed by DRIVER_RULES.md 1.14).
    - Every other call names the Driver blind (section 2).
6. **Place, check and save.** Done as DRIVER_RULES.md says (Picture A, 8.2, 8.14). Two things are special here:
    - The check also makes sure the fact is really about its pile's Driver, starting name, guidance or surprise. Example: a profit fact found in the sales pile does not count there.
    - A new Driver is made only in the cases of section 2.
7. **After saving.** Not decided yet. See section 6.

## 4. What the DCS does with a workflow's request

**A pointed passage**

1. The passage's source must be saved first. If the DCS has not gone through that source for this company yet, it does section 3 on it first.
2. The passage gets the five fact-type questions. It goes to the prompt of each fact type that got a yes.
3. Steps 5 and 6 of section 3 then run for every real fact in the passage. The check makes sure each fact is really stated in that passage.
4. A fact already saved from that source is not saved twice. It may gain a detail (DRIVER_RULES.md 5.3).
5. If the workflow asked for a link, it is saved in the same go, and only on the fact the workflow meant. If that is unclear, no link is saved (DRIVER_RULES.md 1.16).

**A link request**

- Code checks that the fact and the call or price move both exist. Then the DCS saves the link.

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
- **Requests.** What exactly a workflow's request holds, and the rules for call links and EXPLAINED_BY links.
- **Shared facts.** Facts that belong to several companies at once.
- **"As deterministic as possible."** That is the aim for the DCS. What it means is open.

## 7. Not tested yet

- Writing full, correct facts from piles.
- Whether a pile shows enough (headings, units, footnotes). If not, the call must be able to open the rest of the source.
- The fact-type questions on long sources: earnings releases and earnings-call transcripts. So far they were tested on one 10-Q and 12 news headlines.
- Whether a fact-type question should name the topic. Each way was tested once.
- The "guidance taken back" question.
- The right cut-off for each kind of source.

## 8. Where DRIVER_RULES.md still says something else

Where the two files disagree, this file is the newer decision. These rules there still need updating:

- **2.33 and 8.16:** they let any new source create a new Driver. Section 2 here allows only four cases.
- **1.14:** it lets a search name only a known Driver. Here a search also names a starting name.
- **8.16:** it looks back 12 months for a new metric Driver. Here that is still open (section 6, "Late Drivers").
