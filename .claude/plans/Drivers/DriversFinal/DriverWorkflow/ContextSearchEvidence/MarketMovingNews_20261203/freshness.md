# Freshness after a market-moving news flag

On December 3, 2026, the freshness check blocked 15 of 16 documented repeats among 18 alerts scoring at least 0.95. It kept both original company announcements. Three alerts passed, and two were followed by a stock move of at least 2.2 percentage points relative to SPY in the hour, session or day. Five other stocks reached that threshold after a repeat was blocked.

The test checked the main fact in each story. Qwen selected the fact and an exact quote. Decider verified the quote and checked when the fact became public using earlier news and SEC filings. Qwen reviewed uncertain timing when the evidence offered a clue. The models never received later prices. Other prediction triggers were outside this test. [Original news screen](README.md) · [Freshness questions and cutoffs](../NewsFreshnessPilot_20261203.md)

| News alert | Public evidence | Freshness decision | Qualifying move |
|---|---|---|---|
| [ANF](https://www.fool.com/investing/2026/11/25/abercrombie-fitch-grew-sales-for-the-16th-straight-quarter-as-earnings-jumped-62-heres-whats-behind-the-streak/?source=iedfolrf0000001) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1018840/000101884026000052/q32026pressrelease.htm) | Repeat | No |
| [APA](https://www.zacks.com/stock/news/3029614/apa-apa-q3-earnings-how-key-metrics-compare-to-wall-street-estimates?cid=CS-ZC-FT-fundamental_analysis%7Cnfm-3029614) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1841666/000184166626000063/exhibit9913q26earningsrele.htm) | Repeat | No |
| [BBY](https://www.zacks.com/stock/news/3034563/best-buy-bby-reports-q3-earnings-what-key-metrics-have-to-say?cid=CS-ZC-FT-fundamental_analysis%7Cnfm-3034563) | [Earlier report](https://www.sec.gov/Archives/edgar/data/764478/000076447826000045/bby-fy27q3xexx99.htm) | Repeat | No |
| [CRDO](https://www.zacks.com/stock/news/3038633/credo-q2-earnings-call-points-to-faster-growth-as-optics-ramp?cid=CS-ZC-FT-analyst_blog_plus%7Cearnings_call_takeaways-3038633) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1807794/000162828026076473/credoq22027ex-991.htm) | Repeat | Yes |
| [CRM](https://www.zacks.com/stock/news/3038962/compared-to-estimates-salesforce-crm-q3-earnings-a-look-at-key-metrics?cid=CS-ZC-FT-fundamental_analysis%7Cnfm-3038962) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1108524/000110852426000258/crm-q3fy27xexhibit991.htm) | Repeat | Yes |
| [DELL](https://www.zacks.com/stock/news/3034852/dell-technologies-dell-q3-earnings-how-key-metrics-compare-to-wall-street-estimates?cid=CS-ZC-FT-fundamental_analysis%7Cnfm-3034852) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1571996/000157199626000050/exhibit991earnings8kq3fy27.htm) | Repeat | Yes |
| [ESTC](https://www.zacks.com/stock/news/3033206/elastic-q2-earnings-call-takeaways-as-renewals-tilt-toward-q4?cid=CS-ZC-FT-analyst_blog_plus%7Cearnings_call_takeaways-3033206) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1707753/000170775326000067/a27q2erex991.htm) | Repeat | Yes |
| [HD](https://www.zacks.com/stock/news/3031957/home-depot-q3-earnings-call-flags-margin-pressure-as-sales-grow?cid=CS-ZC-FT-analyst_blog_plus%7Cearnings_call_takeaways-3031957) | [Earlier report](https://www.sec.gov/Archives/edgar/data/354950/000035495026000184/hd_exhibit991x11012026.htm) | Repeat | No |
| [INV](https://www.globenewswire.com/news-release/2026/12/02/3414292/0/en/innventure-inc-commences-voluntary-chapter-11-cases-to-conduct-court-supervised-sale-process.html) | [Issuer announcement](https://innventure.gcs-web.com/news-releases/news-release-details/innventure-inc-commences-voluntary-chapter-11-cases-conduct) | New | Yes |
| [KSCP](https://www.globenewswire.com/news-release/2026/12/02/3414172/0/en/knightscope-to-cut-operating-cash-costs-by-approximately-24-million-annually.html) | [Issuer announcement](https://www.globenewswire.com/news-release/2026/12/02/3414172/0/en/knightscope-to-cut-operating-cash-costs-by-approximately-24-million-annually.html) | New | Yes |
| [LOW](https://www.zacks.com/stock/news/3033240/lowe-s-mylow-assistant-strengthens-its-online-shopping-experience?cid=CS-ZC-FT-analyst_blog%7Crank_focused-3033240) | [Earlier report](https://www.sec.gov/Archives/edgar/data/60667/000006066726000126/exhibit991-10302026.htm) | Repeat | No |
| [MDB](https://www.zacks.com/stock/news/3038266/compared-to-estimates-mongodb-mdb-q3-earnings-a-look-at-key-metrics?cid=CS-ZC-FT-fundamental_analysis%7Cnfm-3038266) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1441816/000162828026076462/mdb-103126xex991xrelease.htm) | Repeat | Yes |
| [NU](https://www.zacks.com/stock/news/3029786/nu-q3-earnings-call-highlights-credit-growth-and-global-expansion?cid=CS-ZC-FT-analyst_blog_plus%7Cearnings_call_takeaways-3029786) | [Earlier report](https://www.zacks.com/stock/news/3029069/nu-holdings-ltd-nu-meets-q3-earnings-estimates?cid=CS-ZC-FT-fundamental_analysis%7Cyseop_template_4-3029069) | Repeat | No |
| [NVDA](https://www.fool.com/investing/2026/12/02/ceo-jensen-huang-reportedly-just-made-a-startling-revelation-here-s-how-it-could-impact-nvidia-stock/?source=iedfolrf0000001) | [Earlier report](https://democrats-foreignaffairs.house.gov/2026/12/meeks-issues-statement-on-transcribed-interview-with-nvidia-ceo-jensen-huang/) | New | No |
| [ONDS](https://www.zacks.com/stock/news/3029805/onds-q3-earnings-call-highlights-growth-targets-and-margin-pressures?cid=CS-ZC-FT-analyst_blog_plus%7Cearnings_call_takeaways-3029805) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1646188/000119312526457088/onds-ex99_1.htm) | Repeat | No |
| [PANW](https://www.zacks.com/stock/news/3032512/panw-q1-earnings-call-highlights-4-5-billion-ai-deal-and-outlook?cid=CS-ZC-FT-analyst_blog_plus%7Cearnings_call_takeaways-3032512) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1327567/000132756726000030/ex992pressrelease_november.htm) | Repeat | No |
| [SPCX](https://www.fool.com/investing/2026/11/18/anthropic-pay-spacex-120-billion-compute-ipo/?source=iedfolrf0000001) | [Earlier report](https://ipo.anthropic.com/documents/us/prospectus.pdf) | Repeat | No |
| [TSLA](https://www.fool.com/investing/2026/11/24/tesla-and-spacex-just-assembled-deal-teams-for-a-usd3-2-trillion-merger-here-s-what-investors-need-to-know/?source=iedfolrf0000001) | [Earlier report](https://www.sec.gov/Archives/edgar/data/1181412/000162828026066880/spcx-20260930.htm) | Repeat | No |

Nvidia’s earlier public statement was missed. Innventure’s issuer announcement matched the alert time, but its exact first public court-docket time could not be established.

## Separate quiet controls

At the original 0.35 cutoff, five stories were flagged even though two price providers confirmed stock moves under 0.1% in the specified windows. The same freshness check blocked all five. This small sample cannot establish a zero false-alarm rate.

| News alert | Quiet window | Freshness decision |
|---|---|---|
| [AZN](https://www.zacks.com/stock/news/3037424/azn-s-orpathys-tagrisso-combo-gets-fda-grants-priority-review?cid=CS-ZC-FT-analyst_blog%7Ccompany_news_medical_sector-3037424) | Hour | Repeat |
| [BXMT](https://www.fool.com/earnings/takeaways/2026/11/30/blackstone-mortgage-trust-3-key-takeaways-for-long-term-investors/?source=iedfolrf0000001) | Session, day | Unclear |
| [MNTN](https://www.globenewswire.com/news-release/2026/12/02/3414262/9788/en/shareholder-alert-bronstein-gewirtz-grossman-llc-announces-class-action-against-mntn-inc-nyse-mntn-investors-who-suffered-losses-are-encouraged-to-contact-the-firm.html) | Hour | Repeat |
| [NWPX](https://www.fool.com/earnings/takeaways/2026/12/01/nwpx-infrastructure-3-key-takeaways-for-long-term-investors/?source=iedfolrf0000001) | Session, day | Unclear |
| [TTE](https://www.fool.com/earnings/takeaways/2026/12/02/totalenergies-3-key-takeaways-for-long-term-investors/?source=iedfolrf0000001) | Day | Repeat |
