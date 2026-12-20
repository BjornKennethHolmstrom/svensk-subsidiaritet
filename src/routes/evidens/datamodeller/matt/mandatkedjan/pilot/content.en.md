# The Chain of Mandates: 2018 method pilot

## What the pilot showed about the protocol

**Status: method note.** The pilot tested [The Chain of Mandates](/evidens/datamodeller/matt/mandatkedjan/) version 0.2. Its purpose was to find weaknesses in the protocol and codebook, not to draw conclusions about school governance. No results here may be used as evidence for H4, C2 or any other hypothesis.

---

## What was coded

- **Material:** the Schools Inspectorate's quality review [*Kommuners styrning av gymnasieskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2018/kommuners-styrning-av-gymnasieskolan/slutrapport---kommuners-styrning-av-gymnasieskolan---2018.pdf) (2018). The review covers 27 municipalities and 3 upper secondary federations visited between October 2017 and January 2018. Principals, administrative leadership, committee leadership and the presidium of the municipal executive board were interviewed.
- **Scope:** decision types B2 (allocation between school units) and B3 (allocation within the school unit), levels N2–N4 and all six dimensions.
- **Chains:** a type chain for the reviewed providers (36 positions) and a provider chain for the Jämtland upper secondary federation (18 positions, B2 only).
- **Coder:** Claude. Twelve positions were double-coded by ChatGPT and DeepSeek (see below).

All codes are in the coding file `mandatkedjan-pilot-2018.csv`.

---

## Coverage

Coverage is the share of codes that are not X.

| Chain | Formal | Actual |
|---|---|---|
| Type chain | 15 of 36 (42%) | 25 of 36 (69%) |
| Jämtland upper secondary federation | 0 of 18 (0%) | 3 of 18 (17%) |

| Level in the type chain | Formal | Actual |
|---|---|---|
| N2 Committee | 8 of 12 | 7 of 12 |
| N3 Administration | 2 of 12 | 9 of 12 |
| N4 Principal | 5 of 12 | 9 of 12 |

Of the 25 actual codes in the type chain that were not X, **all 25 were coded 1**. No actual code became 2.

---

## Eight weaknesses in the protocol

**1. The scale collapses when there is only one source.** Under rules 2 and 3, actual code 2 requires a D3 item or two independent items. A single review can therefore never yield 2. In five positions, three in the type chain and two for Jämtland, the material clearly pointed to 2 but had to be coded 1. As a result every code became 1, and neither authority depth nor coherence between dimensions can be calculated. The protocol conflates *how strong* a code is with *how securely* it is evidenced.

**2. The law does not distinguish committee from administration.** The Education Act speaks of "the provider". Without local governing documents (D2), it cannot be determined formally whether a mandate lies at N2 or N3. Only 2 of 12 formal codes could therefore be set at the administrative level.

**3. Mandate and resources overlap for resource decisions.** When the decision *is about* resources, whether the level decides (M) and whether it controls the resources (R) become in practice the same question. The overlap was noted in three positions.

**4. A type chain describes a distribution, not a state.** The review reports patterns such as "18 of 30" or "half". Code 1 then took on two different meanings: that something is partly present at every provider, or fully present at half of them. The protocol has no way to keep these apart.

**5. The H4 flag looks only one way.** The flag captures mandates formally moved down but in practice kept above. The review's clearest pattern was the opposite: the provider follows up little, and responsibility in practice ends up with principals without support. This resembles what SOU 2014:5 described as the state "abdicating", but between provider and principal. The protocol has no flag for that pattern.

**6. The time points do not fit all material.** Material from 2017/18 fits none of T-1, T0 or T1. The time field needs to state the actual period.

**7. Provider chains cannot be built from thematic reviews.** The Jämtland federation is mentioned only as an example, and 15 of 18 actual codes became X. The protocol's own criterion, more than half of the actual codes being X, was triggered. Provider chains require the Schools Inspectorate's decisions per provider or local documents.

**8. The material was not read in full text.** The Schools Inspectorate's website could not be reached directly from the working environment. The report was therefore read through a tool that summarises the page. Page references and wording in the coding file must be checked against the report before any code is used for real.

---

## Double-coding

Twelve positions, stratified across levels and dimensions, were coded blind by ChatGPT and DeepSeek (free versions) from the same excerpts and legal provisions Claude used. Neither saw Claude's codes.

| | All three agree | Krippendorff's alpha, X as category | Alpha, X as missing |
|---|---|---|---|
| Formal codes | 9 of 12 | 0.69 | 0.69 |
| Actual codes | 9 of 12 | 0.20 | 0.48 |

**Actual codes: high agreement, low alpha.** All three coders set almost only 1, because the rule of two independent items applied to them too. DeepSeek wrote explicitly that the code stayed at 1 because the material is a single source. When almost all codes share one value, chance alone gives high agreement, and alpha becomes low and unstable. The double-coding thus confirms weakness 1: under version 0.2 agreement on actual codes cannot be measured.

**Formal codes: alpha just above the 0.67 threshold.** With twelve positions and three coders who are all language models, this is a rough measure, not a measurement of reliability.

**Where the coders differed, and what it taught us:**

| Position | Codes (Claude, ChatGPT, DeepSeek) | Cause | Change in version 0.3 |
|---|---|---|---|
| B2, principal, M actual | 1, 0, 0 | Claude raised the code for an isolated example of coordination. The others saw that the decision is usually made above. | Isolated participation gives 0, with a note. Claude changes its code. |
| B2, administration, In actual, and B3, administration, I actual | 1, X, 1 | The review says "the provider". ChatGPT judged it impossible to tell whether the administration itself acted. | The problem in weakness 2 applies to actual codes too. The level-determination rule covers both. |
| B3, committee, A formal | 1, 2, 0 | Unclear what accountability means for a level above the one deciding. | A above the deciding level means responsibility for follow-up. A general requirement in law gives 1. |
| B3, principal, K formal | X, 1, 1 | Claude did not count the general quality-work requirement as formal capacity. | The requirement gives formal code 1. Claude changes its code. |
| B3, principal, In formal | X, 2, 1 | Unclear whether the right to decide implies the right to raise the issue. | Formal In follows formal M. |

ChatGPT also gave confidence Low to code X. Version 0.3 states that X has no confidence.

## Changes in version 0.3

The changes are included in [version 0.3](/evidens/datamodeller/matt/mandatkedjan/). In addition to those following from the double-coding above:

| Weakness | Change |
|---|---|
| 1 | Separate the strength of a code from its confidence. A review based on its own interviews or document studies at the coded level may give actual code 2, but with at most Medium confidence. High confidence requires two independent items. |
| 2 | When the law speaks only of "the provider", the formal code may be set at both N2 and N3, with the note "not divided in law". |
| 3 | For resource decisions, R is defined as the resources needed to *implement and follow up* the decision, such as time and support functions, not the resources being allocated. |
| 4 | Type chains code the typical provider (median), and a new field, *spread*, states the share of providers the pattern applies to, where the review reports it. |
| 5 | A new flag, *left responsibility*, is set when the higher level has formal responsibility but low actual follow-up and initiative, while the lower level has higher actual initiative or accountability. It is linked to H4 as its opposite side. |
| 6 | The time field states the actual period. T-1, T0 and T1 become a separate field. |
| 7 | Provider chains are coded only from material concerning the individual provider. |
| 8 | Real coding requires the reports' full text. |

---

## Check-coding of version 0.3

The same twelve positions were recoded by ChatGPT and DeepSeek, in new chats, with the rules of version 0.3. Claude's new codes are not counted, since Claude had already seen the other coders' answers.

| ChatGPT and DeepSeek | Version 0.2 | Version 0.3 |
|---|---|---|
| Formal codes agreeing | 10 of 12 | 11 of 12 |
| Actual codes agreeing | 10 of 12 | 10 of 12 |
| Alpha, formal codes | 0.78 | 0.89 |
| Alpha, actual codes | 0.45 | 0.73 |
| Values used by the actual codes | 0, 1, X | 0, 1, 2, X |

**The scale now works.** Two positions received actual code 2 from both coders, both on the principal's mandate and initiative within the school. Three positions received 0. This makes the derived measures possible to calculate.

**Remaining disagreement** concerned accountability at administrative level (1 against X) and the committee's actual accountability (1 against 0). The first is the same level problem as before; ChatGPT followed the level-determination rule, DeepSeek set X. In the second, 1 fits the anchor better, since follow-up happens but without effect, and 0 requires that no follow-up takes place.

**An error in the check material, not in the protocol.** The material abbreviated N2 as "committee". Both coders therefore set 0 for the committee's mandate between school units, although the municipal council decides the principles of allocation. In the protocol the municipal council is part of N2, and the code would then have been 1. Material for future checks gives the levels in full.

**Spread** was sometimes filled in with shares that do not concern providers, for example the share of principals with short tenure. The protocol was clarified before freezing.

The protocol was frozen as version 0.3 on 20 December 2026.

## Check against the full text

When the report could later be read in full, excerpts E1–E11 were checked. The page references hold. Two errors were found:

- **The figure on principals' tenure** (about 70 per cent less than five years) comes from another review, the Schools Inspectorate's *Helhet i utbildningen på gymnasiets yrkesprogram* (2017), which the report cites on p. 33. It is therefore not the review's own finding, and the position principal, capacity for allocation within the unit should have been coded X.
- **On the Jämtland federation** the full text contains more than the summary gave: an allocation model in three parts that includes principals' assessment of resource needs (p. 16), its own teaching material (p. 18) and a goal structure where analysis led to measures (p. 24). The federation's low coverage was thus partly due to weakness 8, not only weakness 7.

The pilot coding has not been changed afterwards. The errors are reported here.

## What the material hinted at, without counting as a result

The pattern in point 5 is the most interesting thing that emerged, and it should be tested in the real coding, not drawn as a conclusion here. If it holds, the problem with decentralisation is not only that mandates get stuck above (H4). Responsibility can also be pushed down without capacity and support following. That fits the core question of the recursive test in the [school case](/evidens/fall/sverige/skoldecentralisering/), but from the other direction.

With both check coders' codes, the new left-responsibility flag is set for decision type B3: the committee has formal accountability but actual code at most 1, while the principal's actual initiative is coded 2. The principal's resources and capacity are coded 1, so the flag becomes *left responsibility without support*. This shows that the flag can be calculated, nothing more.

---

## Next steps

1. **The real coding** is done on the 2015 and 2021 reviews, in full text.

---

*Method note, December 2026.*
