# Can one extra news question trigger a live prediction?

**Keep it as a research idea.** On 208 later stories with prices for all three windows, Decider flagged 66. A qualifying move followed 29 flags. It missed 44 of the 73 movers. Picking a story at random from the same group would find a mover 35% of the time, compared with 44% among flagged stories.

## Blind test

Each row contains 20 cases across 20 companies, with five rises, five falls and ten quiet stocks. The same story can qualify in more than one row. The three rows contain 47 distinct stories across 41 companies.

| Window | Rises caught | Falls caught | False alarms on quiet stocks | Correct in tuning | Correct on unseen stories |
|---|---:|---:|---:|---:|---:|
| Hour | 1/5 | 1/5 | 1/10 | 71/100 | 11/20 |
| Session | 2/5 | 2/5 | 1/10 | 62/100 | 13/20 |
| Day | 0/5 | 2/5 | 2/10 | 58/100 | 10/20 |

A second price provider confirmed 55 of the 60 original price labels. One near-flat stock crossed the 0.1% boundary on the second feed in three windows. Two windows of another story lacked a matching price bar. A separate check filled those five slots from four other stories, chosen using prices alone and the frozen predictions. With all 20 labels per window confirmed by both providers, **movers caught stayed at 2/10, 4/10 and 2/10**. False alarms were 2/10, 2/10 and 3/10.

Two cases show the difference between judging a headline and predicting a return. Decider flagged an FDA priority-review story about AstraZeneca. The stock rose only 0.03% in the measured hour. It skipped a general investment article about Nutanix, whose stock subsequently fell 4.76%. Both providers agreed on these labels. Returns measure what followed publication. Attributing the move to a particular story requires separate evidence. [AstraZeneca story](https://www.zacks.com/stock/news/3037424/azn-s-orpathys-tagrisso-combo-gets-fda-grants-priority-review) · [Nutanix story](https://www.zacks.com/stock/news/3035167/nutanix-ntnx-is-a-top-ranked-growth-stock-should-you-buy)

## How the test worked

- **Samples.** Each horizon had 25 rising, 25 falling and 50 quiet stocks for tuning. Across the three panels, this was 207 distinct stories. Thirty came from the project's Benzinga archive. The other 177 were published November 13–24, 2026 on Massive's news feed. Selection deliberately sought routine-looking movers and important-looking quiet stories, limited each company to one story per date per panel and favored different issuers. The blind panels included 9, 8 and 8 such difficult cases respectively. No title or article URL in those panels appeared in tuning. [Massive news sources](https://massive.com/knowledge-base/article/where-does-massive-source-ticker-news-from)
- **Training exposure.** All blind articles appeared November 25–December 2, 2026. The project had already received the identical hosted Decider model ID on November 24 at 3:47 a.m. EST. The underlying weights had also been published earlier. Older events discussed in a new article may still be familiar to the model. [Dated model receipt](../../Experiments/SELECTED/2026-11-23_decider_production_trial/empty_followup/openrouter_access.json) · [Public weights](https://huggingface.co/perplexity-ai/pplx-decider-v1.3/commit/9c2ebb27470d3dec2ad7ab727727e40d142c7213)
- **Prices.** Entry used the open of the first observed stock and SPY minute after publication, within three minutes. Exit used the last completed minute ending at or immediately before the project's chosen cutoff. The hour ends 60 minutes after the story. For a regular-hours story, session and day end at the same close. For a premarket or after-hours story, session ends five minutes after the relevant regular open, and day ends at its close. All returns start after publication. In the broader blind sample, 49 of 208 stories had three distinct endpoints. The recent prices came from Yahoo Finance minute bars, with the second check using Massive. The archive used Massive minute bars. [Project windows](../../../../../../../utils/market_session.py#L239) · [Prediction grading](../../../DRIVER_Predict_Explain_Learn/References/DRIVER_LearnerPredictor.md#grading)
- **Labels.** In the balanced panels, both the stock return and its difference from SPY had to reach 2.2% and 2.2 percentage points in the same direction for a clear rise or fall. A quiet stock moved less than 0.1% in absolute terms and stayed below the 2.2-point threshold versus SPY at the endpoint. We also checked the minute-by-minute path. None of the 30 quiet blind slots crossed the 2.2-point threshold on observed synchronized minute closes during its window. Prices can still move between observations.
- **Inputs.** Decider received the ticker, publication time, trading session and article text. For Benzinga this included the saved headline, teaser and body, restricted to stories whose creation and update times agreed. Massive supplied the headline and description. Price returns, provider sentiment and outcome labels were withheld. Of the 47 blind stories, original publisher pages independently confirmed the exact publication minute for 13 and the date for another 23. Eleven pages denied access. First feed-receipt times and the original revision of every description could not be verified.
- **Tuning.** We tested eight general questions and 19 score cutoffs per question on earlier stories. We chose the version that best balanced catching a move in any window with skipping stocks that had no qualifying move in any window. One threshold applied to all three. Among the 166 tuning stories with all three prices, the winning version identified 53 of 92 movers and skipped 52 of 74 others. Even trying every observed score as a cutoff, the best raw score across all eight prompts was 107/166. The prompt and threshold were frozen at 5:32 p.m. EST, December 3, before any blind predictions. [Exact prompts, scores and selection](results.json)

### Winning question

> Would a trader reading this at publication learn something unexpected and consequential enough to reprice the named stock now? Assess the size relative to this business and what is still news after any reaction already described. Count an unexpected change in the economics or odds of a near-term outcome; routine reminders, repeated figures, and retrospective opinions alone are weak evidence.

The yes cutoff was **0.35**. The hosted model was `perplexity/pplx-decider-v1.3-20261112`. Each main request included the proposed question alongside the existing oil-price and Fed-rate questions. Adding it cost a median 87 extra input tokens in the paired test. None of the 94 existing watch answers crossed 0.33 or 0.50. Running the new question alone changed 3 of 47 alert decisions. Using only the headline changed 9. These checks cover two example watches. The free endpoint reported $0 across 2,022 measured requests.

## What the broader sample establishes

The later feed contained 3,323 articles, including 1,522 tagged to exactly one ticker. Of those, 984 met the trading-time and symbol conditions, 346 had at least one measurable window, and 208 across 144 issuers had all three. We scored every one of those 208, including intermediate returns, with a qualifying move defined as an absolute stock-minus-SPY difference of at least 2.2 percentage points at any endpoint. The 208 overlap the balanced panels. The results apply to single-stock news with observable prices. Untagged macro news and incremental alerts beyond each company's actual watchlist remain untested.

| Any qualifying move | Moved | Did not move enough | Total |
|---|---:|---:|---:|
| Flagged | 29 | 37 | 66 |
| Skipped | 44 | 98 | 142 |

That gives **40% of movers caught** and **44% of alerts followed by a move**. Approximate 95% intervals are 29–51% and 33–56%. Repeated company-days can make those intervals optimistic. A lower threshold of 0.20 would have caught 40 movers but produced 53 false alerts. This comparison leaves the frozen threshold unchanged.

The case sheet includes publication and entry times, actual stock and SPY prices, outcomes, scores and source links. The results file includes every prompt, cutoff, sample hash and the independent price checks. [Case sheet](case_results.csv) · [Full results](results.json)
