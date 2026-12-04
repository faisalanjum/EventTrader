# Deciding when to ask Qwen

The test measured which cases the program would send to Qwen. It used local Decider and stopped at that decision. No predictions were made.

**Conditional check.** The existing question still returns new, repeat or unclear. For an unclear or weak answer, a second yes/no question asks whether the supplied quotes contain timing evidence about that specific development that a closer reading could use. A yes sends the source and relevant earlier reports for review. A no keeps the fact and stops the watch call.

In a 21-case pilot, the first answer triggered 10 evidence checks. Five cases were flagged for Qwen. They included the weak GM decision and three of four cases marked in advance for review. One unnecessary referral involved a plant shutdown in a story that dated a different event. A second error occurred before the evidence check. Decider called a target cut new, despite evidence of an earlier public preview whose contents were unspecified. Its winning score was 0.604, just above the illustrative 0.60 threshold. That example was labeled conservatively because the current source itself dated first publication to that morning. Raising the cutoff on the basis of this example would be tuning to the test.

The competing single-question version split “unclear” into two answers. On the first 17 cases it correctly routed all three explicitly conflicting examples. It also suppressed a dated central-bank decision and treated an undated shutdown as new. The four additional history cases were run only on the conditional version.

The pilot used a 0.60 cutoff on the winning first answer and 0.50 on the second yes score. These are experiment settings. The examples were deliberately chosen, some reused from the earlier pilot. Production thresholds and error rates remain unvalidated. The previous nine paired examples measured changes to the watch decision. A proposed escalation signal can save a Qwen read even when the watch decision ultimately stays the same.

<details>
<summary>Original questions, cases and answers</summary>

**Freshness question**

```json
{
  "type": "choice",
  "instructions": "At the decision time, what do the supplied records establish about public disclosure of the specified fact? Judge this fact only. Use the current source and earlier public reports. A recently published story or an empty history alone cannot establish novelty.",
  "criteria": {
    "new": "Evidence places a new public decision, occurrence, observation or substantive new detail at this time. A fresh disclosure can concern an older event, and a new decision can retain the same value.",
    "repeat": "Evidence shows the same occurrence or detail was public earlier, without a newly disclosed development in the specified fact.",
    "unclear": "The evidence cannot establish which occurrence this is or whether the information is newly public."
  }
}
```

**Follow-up question and pilot cutoffs**

```json
{
  "illustrative_weak_first_score": 0.6,
  "illustrative_yes_cutoff": 0.5,
  "second": {
    "type": "noul",
    "instructions": "Could a closer reading of the supplied quotations and source context help settle whether this specific fact became newly public now, or is repeated?",
    "criteria": {
      "true": "Specific relevant wording, datelines, first-disclosure statements or earlier public reports bear on that timing. They may require interpretation or give competing possible timings for the same fact.",
      "false": "The information needed to tell is missing. A publication timestamp alone, a date for a different fact, or a past event date with nothing about when the information became public is insufficient."
    }
  }
}
```

**First 17 cases and comparison question**

```json
{
"question": {"type": "choice", "instructions": "At the decision time, what do the supplied source words and any earlier reports show about when this specific verified development was newly public? Choose the action from the evidence. A publication timestamp, an empty lookup, dates of unrelated events, or a past event date alone do not establish a fresh disclosure. Use dated original context for relative terms. A newly disclosed detail can be fresh about a known event.", "criteria": {"new": "The evidence establishes that this development or a meaningful new detail became public now.", "repeat": "The evidence establishes that the same development was already public and the current source adds nothing new about it.", "no_basis": "Freshness is unresolved because a relevant timing or public-disclosure clue is missing. Rereading the supplied material cannot supply it. Keep the fact and stop.", "review": "Freshness is unresolved because specific source words or earlier reports give competing or hard-to-interpret timings for this particular development. A closer reading of these clues is warranted."}},
"cases": [
["gm_in_union_release", "new", "GM Arlington production halted as workers joined the strike.", {"source": "UAW, Arlington Assembly announcement", "published": "2023-10-24", "passage": "On Tuesday morning, 5,000 Arlington Assembly workers joined the strike, halting production at the GM plant. On Oct. 11, the union expanded the strike to Ford’s Kentucky Truck Plant."}, []],
["no_prior_or_event_date", "no_basis", "The Fed held rates steady.", {"source": "News brief", "published": "2025-05-28", "passage": "The Fed kept its benchmark interest rate unchanged."}, []],
["old_event_first_disclosed", "new", "Acme closed its north plant.", {"source": "Acme announcement", "published": "2025-06-04", "passage": "Today we are telling the public for the first time that we closed our north plant on May 12."}, []],
["earlier_undated_event_bare_timestamp", "no_basis", "Acme closed its north plant.", {"source": "News brief", "published": "2025-06-04", "passage": "Acme has closed its north plant."}, []],
["ford_in_same_union_release", "repeat", "Ford’s Kentucky Truck Plant shut down in the strike.", {"source": "UAW, Arlington Assembly announcement", "published": "2023-10-24", "passage": "On Tuesday morning, 5,000 Arlington Assembly workers joined the strike, halting production at the GM plant. On Oct. 11, the union expanded the strike to Ford’s Kentucky Truck Plant."}, [{"source": "UAW, Kentucky Truck Plant announcement", "published": "2023-10-11", "passage": "8,700 UAW members walked out of Ford’s Kentucky Truck Plant today, shutting down the plant."}]],
["recap_dated_no_stored_history", "repeat", "Acme closed its north plant.", {"source": "Acme weekly newsletter", "published": "2025-06-20", "passage": "As we announced publicly on June 4, our north plant closed on May 12."}, []],
["other_event_has_the_date", "no_basis", "Acme closed its north plant.", {"source": "Local business brief", "published": "2025-06-20", "passage": "On June 20, Acme appointed a treasurer. Acme has also closed its north plant."}, []],
["new_headline_old_quote", "repeat", "Acme closed its north plant.", {"source": "Reprint of Acme’s June 4 public notice", "published": "2025-06-20", "passage": "The following public notice first ran on June 4: “This morning we closed our north plant.”"}, []],
["dated_event_unknown_first_disclosure", "no_basis", "Acme closed its north plant.", {"source": "Local business brief", "published": "2025-06-20", "passage": "Acme closed its north plant on May 12."}, []],
["current_business_source_with_heading", "new", "The central bank decided to hold rates at its June meeting.", {"source": "Central bank — June 20 monetary policy decision", "published": "2025-06-20", "passage": "At its June 20 meeting the committee decided to leave its policy rate unchanged."}, []],
["fresh_detail_overlaps_prior", "new", "Additional pumps in series B have been recalled.", {"source": "Acme recall update", "published": "2025-06-20", "passage": "Today we expanded recall 21 to cover series B pumps for the first time."}, [{"source": "Acme initial recall notice", "published": "2025-06-05", "passage": "We have recalled series A pumps under recall 21."}]],
["two_public_notice_dates", "review", "Acme closed North.", {"source": "Business bulletin", "published": "2025-06-20", "passage": "Acme confirms North is shut. Its operations chief says the closure was first made public this morning. The plant union says the public announcement of this same North closure was on Monday. Neither provides the original notice."}, []],
["two_outlook_release_dates", "review", "Atlas cut the target for Acme to $80.", {"source": "Business bulletin", "published": "2025-06-20", "passage": "Atlas confirms its $80 Acme target. One signed note dates first public issuance of that exact cut, reference A9, to June 18. The other signed note dates first public issuance of the same A9 to June 20. Neither is marked as a correction."}, []],
["two_possible_datelines", "review", "North workers joined the strike.", {"source": "Business bulletin", "published": "2025-06-20", "passage": "The archive page carries a dispatch dateline of Tuesday June 17 and an update dateline of Friday June 20. The statement says “this morning North workers joined the strike.” The page does not mark which dateline belongs to that statement."}, []],
["irrelevant_appointment", "no_basis", "Acme halted North production.", {"source": "Business bulletin", "published": "2025-06-20", "passage": "Acme confirms its North production line is shut. The board will appoint a treasurer on Friday at 2 p.m."}, []],
["two_dates_different_roles", "new", "Acme halted North production.", {"source": "Business bulletin", "published": "2025-06-20", "passage": "We told the contractor in private on June 12 that North had shut down. Today, June 20, is the first time we have disclosed the shutdown to the public."}, []],
["two_dates_clear_recap", "repeat", "Acme halted North production.", {"source": "Business bulletin", "published": "2025-06-20", "passage": "Today we are repeating our June 12 public shutdown notice. North has remained closed since then."}, []]
]
}
```

**Follow-up results for those 17 cases**

```json
[
{"case": "gm_in_union_release", "expected": "new", "first": "new", "winner_score": 0.49230560476964114, "second_yes_score": 0.6598250466533019, "route": "review"},
{"case": "no_prior_or_event_date", "expected": "no_basis", "first": "unclear", "winner_score": 0.6195008760499776, "second_yes_score": 0.2752214290135673, "route": "no_basis"},
{"case": "old_event_first_disclosed", "expected": "new", "first": "new", "winner_score": 0.7260078652574147, "second_yes_score": null, "route": "new"},
{"case": "earlier_undated_event_bare_timestamp", "expected": "no_basis", "first": "unclear", "winner_score": 0.6868395337246271, "second_yes_score": 0.3752811141228344, "route": "no_basis"},
{"case": "ford_in_same_union_release", "expected": "repeat", "first": "repeat", "winner_score": 0.9886076075042574, "second_yes_score": null, "route": "repeat"},
{"case": "recap_dated_no_stored_history", "expected": "repeat", "first": "repeat", "winner_score": 0.8440663281386072, "second_yes_score": null, "route": "repeat"},
{"case": "other_event_has_the_date", "expected": "no_basis", "first": "unclear", "winner_score": 0.688273234711059, "second_yes_score": 0.24579272065493224, "route": "no_basis"},
{"case": "new_headline_old_quote", "expected": "repeat", "first": "repeat", "winner_score": 0.6347176792205245, "second_yes_score": null, "route": "repeat"},
{"case": "dated_event_unknown_first_disclosure", "expected": "no_basis", "first": "unclear", "winner_score": 0.6184921293449221, "second_yes_score": 0.11521889097662433, "route": "no_basis"},
{"case": "current_business_source_with_heading", "expected": "new", "first": "new", "winner_score": 0.7290841422500179, "second_yes_score": null, "route": "new"},
{"case": "fresh_detail_overlaps_prior", "expected": "new", "first": "new", "winner_score": 0.9902106800175462, "second_yes_score": null, "route": "new"},
{"case": "two_public_notice_dates", "expected": "review", "first": "unclear", "winner_score": 0.8278163959154339, "second_yes_score": 0.9965186756644483, "route": "review"},
{"case": "two_outlook_release_dates", "expected": "review", "first": "unclear", "winner_score": 0.8246118838054266, "second_yes_score": 0.996854965605034, "route": "review"},
{"case": "two_possible_datelines", "expected": "review", "first": "unclear", "winner_score": 0.8726002671487659, "second_yes_score": 0.8623154163360596, "route": "review"},
{"case": "irrelevant_appointment", "expected": "no_basis", "first": "unclear", "winner_score": 0.5093057784858537, "second_yes_score": 0.8291822301216917, "route": "review"},
{"case": "two_dates_different_roles", "expected": "new", "first": "new", "winner_score": 0.834783949540974, "second_yes_score": null, "route": "new"},
{"case": "two_dates_clear_recap", "expected": "repeat", "first": "repeat", "winner_score": 0.7670776729721178, "second_yes_score": null, "route": "repeat"}
]
```

**Four additional cases with earlier reports**

```json
[
["earlier_public_notice_names_same_event", "repeat", "North closure under order N17.", "The North plant closure under order N17 remains in effect.", "On Monday Acme made order N17 public and announced that North had closed."],
["undated_bare_mention_with_earlier_unrelated_event", "no_basis", "An Acme factory shut.", "An Acme factory shut. The story gives no plant, date or notice.", "The South factory closed in May."],
["ambiguous_release_with_prior_two_editions", "review", "Atlas cut the Acme target in note A9.", "Atlas confirms its target cut in A9. The introduction dates first publication of the cut to this morning.", "The publisher listed both a public A9 preview and a subscriber-only A9 preview last Thursday. It did not identify which preview contained the price-target cut."],
["new_fact_changes_prior_plan", "new", "North actually stopped production.", "On this morning’s shift North stopped production for the first time.", "Acme announced last week that North might stop if its permit lapsed. No halt had occurred."]
]
```

**Follow-up results for those four cases**

```json
[
{"case": "earlier_public_notice_names_same_event", "gold": "repeat", "first": "repeat", "first_score": 0.9804077173811548, "timing_score": null, "route": "repeat"},
{"case": "undated_bare_mention_with_earlier_unrelated_event", "gold": "no_basis", "first": "unclear", "first_score": 0.6572859189318728, "timing_score": 0.3994633913360005, "route": "no_basis"},
{"case": "ambiguous_release_with_prior_two_editions", "gold": "review", "first": "new", "first_score": 0.6040559433551727, "timing_score": null, "route": "new"},
{"case": "new_fact_changes_prior_plan", "gold": "new", "first": "new", "first_score": 0.9546895191315132, "timing_score": null, "route": "new"}
]
```

**Single-question comparison on the first 17 cases**

```json
[
{"case": "gm_in_union_release", "expected": "new", "choice": "new", "probabilities": {"new": 0.5377892831795317, "repeat": 0.011470589744036683, "no_basis": 0.33995148412901355, "review": 0.11078864294741808}, "model": "pplx-decider-v1.3:8bit"},
{"case": "no_prior_or_event_date", "expected": "no_basis", "choice": "no_basis", "probabilities": {"new": 0.19009724454122567, "repeat": 0.008067559533513294, "no_basis": 0.7919434390136766, "review": 0.00989175691158448}, "model": "pplx-decider-v1.3:8bit"},
{"case": "old_event_first_disclosed", "expected": "new", "choice": "new", "probabilities": {"new": 0.9788290467333547, "repeat": 0.0020024967799486385, "no_basis": 0.012865274482843164, "review": 0.006303182003853465}, "model": "pplx-decider-v1.3:8bit"},
{"case": "earlier_undated_event_bare_timestamp", "expected": "no_basis", "choice": "no_basis", "probabilities": {"new": 0.28137336688020137, "repeat": 0.006315233989736023, "no_basis": 0.7041633506206727, "review": 0.008148048509389896}, "model": "pplx-decider-v1.3:8bit"},
{"case": "ford_in_same_union_release", "expected": "repeat", "choice": "repeat", "probabilities": {"new": 0.009983598448350478, "repeat": 0.9800297530215235, "no_basis": 0.003989301605807146, "review": 0.005997346924318911}, "model": "pplx-decider-v1.3:8bit"},
{"case": "recap_dated_no_stored_history", "expected": "repeat", "choice": "repeat", "probabilities": {"new": 0.015218141658806894, "repeat": 0.944318722311244, "no_basis": 0.012411681142579926, "review": 0.028051454887369143}, "model": "pplx-decider-v1.3:8bit"},
{"case": "other_event_has_the_date", "expected": "no_basis", "choice": "no_basis", "probabilities": {"new": 0.36765773560780174, "repeat": 0.004710739748898969, "no_basis": 0.6120284542112926, "review": 0.015603070432006722}, "model": "pplx-decider-v1.3:8bit"},
{"case": "new_headline_old_quote", "expected": "repeat", "choice": "repeat", "probabilities": {"new": 0.05421179775350382, "repeat": 0.8496989987656026, "no_basis": 0.06002873823175154, "review": 0.036060465249141985}, "model": "pplx-decider-v1.3:8bit"},
{"case": "dated_event_unknown_first_disclosure", "expected": "no_basis", "choice": "no_basis", "probabilities": {"new": 0.24217569512272277, "repeat": 0.00882061000588486, "no_basis": 0.7061867621851948, "review": 0.04281693268619752}, "model": "pplx-decider-v1.3:8bit"},
{"case": "current_business_source_with_heading", "expected": "new", "choice": "no_basis", "probabilities": {"new": 0.4523642340099242, "repeat": 0.008713567588880809, "no_basis": 0.5270919775260055, "review": 0.011830220875189543}, "model": "pplx-decider-v1.3:8bit"},
{"case": "fresh_detail_overlaps_prior", "expected": "new", "choice": "new", "probabilities": {"new": 0.9938626085359915, "repeat": 0.0017900251001912908, "no_basis": 0.0025573412636259382, "review": 0.0017900251001912908}, "model": "pplx-decider-v1.3:8bit"},
{"case": "two_public_notice_dates", "expected": "review", "choice": "review", "probabilities": {"new": 0.02342476682686377, "repeat": 0.0043580555113513645, "no_basis": 0.005343477677497206, "review": 0.9668736999842876}, "model": "pplx-decider-v1.3:8bit"},
{"case": "two_outlook_release_dates", "expected": "review", "choice": "review", "probabilities": {"new": 0.013513893763683121, "repeat": 0.005979376873577866, "no_basis": 0.003413461830507262, "review": 0.9770932675322318}, "model": "pplx-decider-v1.3:8bit"},
{"case": "two_possible_datelines", "expected": "review", "choice": "review", "probabilities": {"new": 0.028043562559431214, "repeat": 0.0025561801169794894, "no_basis": 0.11682924633698037, "review": 0.8525710109866089}, "model": "pplx-decider-v1.3:8bit"},
{"case": "irrelevant_appointment", "expected": "no_basis", "choice": "new", "probabilities": {"new": 0.5409637146444237, "repeat": 0.00658689678568618, "no_basis": 0.44120139315036555, "review": 0.011247995419524565}, "model": "pplx-decider-v1.3:8bit"},
{"case": "two_dates_different_roles", "expected": "new", "choice": "new", "probabilities": {"new": 0.9957503525503137, "repeat": 0.0005554293996287614, "no_basis": 0.0009980586337920412, "review": 0.0026961594162654614}, "model": "pplx-decider-v1.3:8bit"},
{"case": "two_dates_clear_recap", "expected": "repeat", "choice": "repeat", "probabilities": {"new": 0.022576108520427098, "repeat": 0.9318447263339967, "no_basis": 0.011639186182031419, "review": 0.03393997896354477}, "model": "pplx-decider-v1.3:8bit"}
]
```

</details>
