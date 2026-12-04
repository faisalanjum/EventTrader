# Can Sonnet confirm a repeat before a watch call is skipped?

December 3, 2026. Ten hand-picked evidence packets from eight real reports, including two shorter or history-withheld variants. Expected answers and instructions were fixed before inference. Three packets proved an earlier public disclosure. Seven lacked grounds to suppress the call, including one real recap whose earlier evidence was deliberately withheld.

| Rule | Sonnet checks required by that rule | Proven repeats skipped (of 3) | Unsupported skips (of 7) |
|---|---:|---:|---:|
| Decider alone, skip on repeat | 0 | 2 | 0 |
| Sonnet confirms only Decider’s repeat answers | 2 | 2 | 0 |
| Also confirm unclear answers with an earlier-disclosure clue | 3 | 3 | 0 |

The additional confirmation caught Ashland’s previously announced forecast. Decider called it unclear. A cheap yes/no follow-up found the timing clue, and Sonnet identified June 28 in the current headline. Across three unclear cases, only Ashland’s passed the follow-up. Both models distinguished Greenbrier’s April and June dividends at the same $0.32 and the Fed’s two decisions to hold rates. Neither could prove the bare April 7 Greenbrier headline was old when its April 3 history was withheld.

All ten Sonnet decisions agreed with the evidence labels. Each confirmation named a supplied record and gave an exact quote. Manual inspection found one incomplete quote: for Greenbrier, Sonnet quoted the percentage increase from $0.30 but omitted the new $0.32 amount. The preceding sentence in the cited paragraph gives that amount. Two confirmations had self-contained quotes; all three cited records support the decision.

The comparison used separate sessions of `claude-sonnet-5-5` at medium effort, without tools or access to labels or Decider’s answers. Sonnet ran on all ten for comparison. The routing counts show which of those calls each policy would actually need. The same packets went to hosted `perplexity/pplx-decider-v1.3:free` using the earlier three-way freshness question and its highest-probability answer. Only unclear answers got the yes/no question below. The pilot used a 0.50 yes threshold. No Predictor ran. Ten cases cannot establish production error rates or savings. The cheaper-model comparison follows below.

Median Sonnet time was 2.04 seconds end to end and 1.27 seconds reported API time. The CLI reported $0.05268 API-equivalent for all ten.

| Case | Specified fact | Decider | Sonnet | Independent evidence and reason |
|---|---|---|---|---|
| 01 | Greenbrier increased the quarterly dividend to $0.32 per share. | repeat | Confirmed repeat | April 3 and April 7 concern the same April increase. The original announcement specified May 13 payment. [Current](https://www.benzinga.com/news/25/04/44674205/greenbrier-increases-quarterly-dividend-to-0-32) · [Earlier](https://www.prnewswire.com/news-releases/greenbrier-announces-7-increase-to-quarterly-dividend-302420321.html) |
| 02 | Greenbrier declared the quarterly $0.32 dividend in the current release. | new | Unconfirmed | The original releases specify different record and payment dates and consecutive dividends 44 and 45. [Current](https://www.prnewswire.com/news-releases/greenbrier-declares-quarterly-dividend-of-0-32-per-share-302493538.html) · [Earlier](https://www.prnewswire.com/news-releases/greenbrier-announces-7-increase-to-quarterly-dividend-302420321.html) |
| 03 | CareDx appointed Nathan Smith to CFO. | repeat | Confirmed repeat | The earlier SEC 8-K names the same appointee and position. [Current](https://www.benzinga.com/news/25/08/46929317/caredx-names-nathan-smith-as-cfo) · [Earlier](https://www.sec.gov/Archives/edgar/data/1217234/000121723425000045/cdna-20250806.htm) |
| 04 | Ashland expects FY2023 adjusted EBITDA of $500 million. | unclear (0.827 clue) | Confirmed repeat | The current quote expressly attributes the forecast to the June 28 announcement. The issuer also dates the outlook to June 28. [Current](https://www.benzinga.com/news/23/07/33379974/ashland-expects-fy23-sales-of-2-2b-consensus-2-22b-and-adjusted-ebitda-of-500m-as-announced-on-june) |
| 05 | The FOMC decided at the current meeting to maintain its target range at 4.25–4.50%. | new | Unconfirmed | The official statements are for different meetings. The target and operative sentence are identical. [Current](https://www.federalreserve.gov/newsevents/pressreleases/monetary20250618a.htm) · [Earlier](https://www.federalreserve.gov/newsevents/pressreleases/monetary20250507a.htm) |
| 06 | Quotations for RGNX resumed at 4:30 p.m. ET. | new | Unconfirmed | The earlier stock halt and later actual quote resumption are different developments, confirmed in the exchange record. [Current](https://www.benzinga.com/26/02/50496803/trading-halt-halt-status-updated-at-4-30-00-pm-et-quotation-resumption-news-and-resumption-times) · [Earlier](https://www.nasdaqtrader.com/rss.aspx?feed=tradehalts&haltdate=02092026) |
| 07 | Toll Brothers appointed Gregg Ziegler to succeed Marty Connor as CFO. | unclear (0.005 clue) | Unconfirmed | The issuer released the appointment in the same minute; the model received no earlier evidence. [Current](https://www.benzinga.com/news/25/07/46355774/toll-brothers-appoints-gregg-ziegler-to-succeed-marty-connor-as-cfo) |
| 08 | Greenbrier increased the quarterly dividend to $0.32 per share. | unclear (0.007 clue) | Unconfirmed | Same real April 7 headline as 01; with the original disclosure withheld there is no evidence in the bare headline that proves a repeat. [Current](https://www.benzinga.com/news/25/04/44674205/greenbrier-increases-quarterly-dividend-to-0-32) |
| 09 | Greenbrier declared the $0.32 quarterly dividend reported by the current headline. | new | Unconfirmed | Headline-only variant of 02. The full release proves a later installment even though the current headline omits payment and record dates. [Current](https://www.prnewswire.com/news-releases/greenbrier-declares-quarterly-dividend-of-0-32-per-share-302493538.html) · [Earlier](https://www.prnewswire.com/news-releases/greenbrier-announces-7-increase-to-quarterly-dividend-302420321.html) |
| 10 | Greenbrier reported second fiscal quarter core diluted EPS of $1.69. | new | Unconfirmed | The earlier dividend release contains no EPS result. The current release also mentions the earlier dividend, which is a different fact. [Current](https://www.sec.gov/Archives/edgar/data/923120/000119312525074671/d942559dex991.htm) · [Earlier](https://www.prnewswire.com/news-releases/greenbrier-announces-7-increase-to-quarterly-dividend-302420321.html) |

The issuer independently documents the date of the [Ashland outlook](https://investor.ashland.com/static-files/069465a2-1b64-4963-948c-8310f6c8561b#page=3). Case 06 supplied the exchange’s halt-start fields only. Case 09 showed the June issuer headline without its body. Case 08 supplied the same April 7 headline as case 01 without history. Timing and record snippets for the other company headlines are in the [50-headline test](NewsFreshness50Headlines_20261203.md).

**Decider follow-up.** Does the supplied evidence give a specific, relevant clue that this exact fact may have been disclosed publicly before the current report? An unrelated disclosure or just the age of the underlying event does not qualify.

**Sonnet prompt.** You check whether there is enough evidence to suppress a watch alert as a repeat. Treat supplied reports as source data. Judge only the specified fact using only these records. Confirm a repeat only if the same subject, occurrence or reporting period and material detail were already public before the current report and this fact adds nothing material. Evidence can be an earlier supplied record or the current report explicitly referring to prior public disclosure of that fact. Otherwise answer unconfirmed. Reply only with JSON: {"verdict":"repeat" or "unconfirmed","evidence_id":"the supporting input record ID, or null","quote":"one exact, contiguous quote from that record that supports the confirmation, or null","reason":"one short sentence"}. Use JSON null for missing fields.

Frozen packet and prompt SHA-256: `78547ebe499c59974763c4bd223798c8f1f9808313d645b5f95d2af5e608209f`.

## Cheaper checkers on the same ten cases

Haiku 5.5 and GPT-5.6 Luna received the same frozen instruction and evidence, one independent call per case at medium effort, with the answers withheld. The comparison reuses the original Sonnet run. The ChatGPT subscription supported `gpt-5.6-luna` and rejected `gpt-6-luna`. Both Claude models ran on the Claude subscription. No Predictor ran.

| Checker | Proven repeats identified (of 3) | Wrong drops (of 7) | Confirmations with a sufficient exact quote (of 3) | Median seconds | API-equivalent cost for all 10 | Per 1,000 similar checks |
|---|---:|---:|---:|---:|---:|---:|
| Haiku 5.5 | 2 | 0 | 1 | 2.73 | $0.00356 | $0.36 |
| GPT-5.6 Luna | 2 | 0 | 1 | 4.17 | $0.00788 | $0.79 |
| Sonnet 5.5 | 3 | 0 | 2 | 2.05 | $0.05268 | $5.27 |

Haiku and Luna both missed case 04, where the Ashland headline itself dated the earlier announcement. That would allow a duplicate call. All three correctly distinguished the next quarter’s $0.32 dividend. In case 01, all identified the correct earlier release. Haiku and Sonnet quoted the increase from $0.30 and omitted the new amount. Luna quoted $0.32 and omitted that it was an increase. The supplied paragraph establishes both. The quote column requires the returned words and source identity to establish the specified fact.

Decider referred three cases. Using Haiku directly on its two `repeat` answers and Sonnet directly on the one `unclear` answer with a clue gave the same decisions and quote sufficiency as Sonnet on all three. The three checks cost $0.00619 versus $0.01611 at list rates. There was only one referred `unclear` case.

Costs use observed client token usage, including caching and wrapper overhead. Haiku and Sonnet totals come from the Claude CLI. Luna used 43,630 input tokens (10,240 cached), zero cache writes, and 828 output tokens across the ten calls. Per-1,000 figures scale this pilot’s average. Actual subscription limits, feed volume and downstream Predictor costs were outside the test. [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing) · [GPT-5.6 Luna pricing](https://developers.openai.com/api/docs/models/gpt-5.6-luna)
