# The Chain of Mandates: first application

## Municipal providers of compulsory school, 1991–2021

**Status: coded under version 0.3 and recoded under [version 0.4](/evidens/datamodeller/matt/mandatkedjan/), double-coded in both rounds.** The results under version 0.4 apply and are reported first. Agreement is above the threshold for formal codes and at the threshold for actual codes.

---

## Recoding and double-coding under version 0.4

The whole application was recoded under [version 0.4](/evidens/datamodeller/matt/mandatkedjan/). Then 52 positions were coded blind by DeepSeek: the 29 from the previous round and 23 new ones. The material was the reports' own text, split into three packages, one per source. In two packages DeepSeek could only read the first 83 per cent of the file. What fell away were the last pages: in SI2021 from about p. 35, in SI2015 from about p. 37. None of the disagreements concern positions based on those pages.

| | Match | Alpha, X as category | Alpha, X as missing |
|---|---|---|---|
| Actual codes, all 52 | 42 | 0.62 | 0.67 |
| Actual codes, without the 1990s (46) | 40 | 0.73 | 0.67 |
| Actual codes, same 29 as the previous round | 24 | 0.65 | 0.67 |
| Actual codes, 23 new | 18 | 0.54 | not computable |
| Formal codes, all 52 | 43 | 0.75 | 0.90 |

Compared with version 0.3 (0.45 for actual and 0.22 for formal codes), agreement has risen clearly. For formal codes it is above the 0.67 threshold. For actual codes it is at the threshold: above it without the 1990s, just below with them. The protocol was frozen as version 0.4 after three clarifications.

### Adjudication

The ten disagreements on actual codes were reviewed. In six of them DeepSeek had better support in the rules, and Claude's code was changed:

- "Many" providers gives at most 1 under the line for code 2. This concerns the allocation model in 2013/14.
- The content of school plans is a local governing document, and an actual code may not be set from such a document alone. This concerns three positions for the 1990s.
- The majority in SI2021 p. 17 concerns delegated tasks in general, not follow-up. This concerns the principal's mandate in 2020/21.
- The budget demands in SI2015 p. 34 do not concern allocation within the unit.

In three cases Claude's code was kept. That the boundary between politics and profession has been clarified (SI2021 pp. 6, 13–14) does not show that the principal actually decides allocation within the unit. That two thirds have clear reporting requirements (p. 22) concerns reporting to whoever delegated, not to the committee. Control of delegated tasks (pp. 28, 31) does not concern the principal's allocation within the unit, which the principal holds by law, not by delegation.

Of the nine formal disagreements, three led to clarifications in the protocol, and pupils' formal initiative was lowered from 2 to 1. In the other cases DeepSeek did not follow a rule, for example that matters of quality may not be delegated.

### What adjudication leaves

After adjudication a single actual 2 remains among 43 set actual codes: that most school directors are well informed in 2020/21 (SI2021 p. 6). The rest are ones, except three zeros.

**The scale has nearly collapsed again, but for a different reason than in the pilot.** The reviews rarely say that something applies to more than half of providers. They are designed to find areas for development and therefore mostly report shares such as "several" or "a third". With a strict line, nearly everything becomes "partly". Agreement rises, but the protocol distinguishes less between levels and periods.

| Coverage under version 0.4 | Formal | Actual |
|---|---|---|
| 1991–2006 | 12 of 24 | 2 of 24 |
| 2013/14 | 40 of 60 | 25 of 60 |
| 2020/21 | 41 of 60 | 16 of 60 |

**What holds:**
- The committee scores "partly" on everything in follow-up in both periods, with a gap of 1 against the formal on mandate, information, initiative and accountability. Both coders agree.
- The administration takes part in practice (1) in follow-up decisions that formally may not be delegated (0), in both periods. This may be preparation rather than decision.
- In 2013/14 providers do not follow up whether allocation between schools affects results (A 0). Both coders agree.

**What does not hold:**
- The shift in the administration's role. The administration gets 1 on mandate and initiative in both periods; what remains is that information gathers there in 2020/21 (I 2).
- Authority depth. No level reaches the threshold in any period.
- The left-responsibility flags in 2020/21. They disappear. No flag is set in any period.

### Conclusion on the method

Secondary analysis of the Schools Inspectorate's thematic reviews gives a coarse profile that can be coded consistently, but that distinguishes almost only between "partly" and "unknown". It cannot test H4. The consistent gap at committee level is compatible with C2, but rests on secondary material and does not change the confidence. To see where mandate actually lies, provider chains from municipalities' own documents are needed.

All codes under version 0.4 are in `mandatkedjan-tillampning-1-v04.csv`, and the comparison between coders in `mandatkedjan-tillampning-1-v04-dubbelkodning.csv`.

---

*The sections below report the original coding under version 0.3 and its double-coding. They remain for traceability.*

## In brief (version 0.3)

- **The material only suffices for follow-up (B5).** More than half of all actual codes are X in every period, which is the protocol's own warning sign. Follow-up and measures at levels N2–N4 are the exception: 14 of 18 and 15 of 18 codes are set there.
- **The political level scores "partly" on everything.** In both periods the committee is coded 1 on all five coded dimensions of follow-up, while the law gives it 2 on four of them.
- **The administration's role shifts.** In 2013/14 the administration decides on measures but follows national signals. In 2020/21 the school director sets the agenda and often proposes what should be delegated to them.
- **H4 cannot be tested with this material.** Allocation within the school unit, where nested centralisation should show, is almost entirely uncoded, and delegation orders are missing.
- **The left-responsibility flag is triggered twice in 2020/21**, but cannot distinguish responsibility that is abandoned from responsibility that is entrusted.
- **Double-coding gave too little agreement**: 20 of 29 actual codes match, but alpha is 0.45. Disagreement concerns mainly mandate and initiative, and two of the patterns above rest partly on contested codes.

---

## What was coded

| ID | Source | Period | Providers | How it is used |
|---|---|---|---|---|
| IFAU2014 | IFAU, [report 2014:25](https://www.ifau.se/globalassets/pdf/se/2014/r-2014-25-decentralisering-skolval-och-friskolor.pdf), ch. 8–9 | 1991–2006 | School plans of 69 municipalities; resource outcomes in all municipalities | Political level and administration, for B2 and B5 |
| SI2015 | Schools Inspectorate, [report 2015:01](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2015/huvudmannens-styrning/slutrapport---huvudmannens-styrning-av-grundskolan.pdf) | Visits Nov 2013–Mar 2014 | 19 municipal and 17 independent; only the municipal ones are coded | B2, B3 and B5 |
| SI2021 | Schools Inspectorate, [*Huvudmannens styrning genom tydlighet i delegering och uppföljning*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2021/huvudmannens-styrning/hm-styrning-rapport.pdf) | 2020–2021 | 33 municipal | B2, B3 and B5 |
| SV2018 | National Agency for Education, [memo on providers' local governance](https://skolverket.se/download/18.6bfaca41169863e6a65d3cb/1553967992536/pdf396) | 2018 | 10 selected | **Not coded.** The sample consists of providers that have actively developed their governance or consider it effective themselves. It cannot yield a type chain. |

The coding covers 144 positions in a type chain for municipal providers: committee (N2), administration (N3), principal (N4) and, for follow-up, pupils' collective influence (N6). For the 1990s only committee and administration are coded. All codes are in the coding file `mandatkedjan-tillampning-1.csv`.

**The law changed between periods**, and the formal codes follow it:

- The requirement that municipalities allocate resources according to pupils' needs, and the principal's responsibility to do so within the unit, entered into force on 1 July 2014 (SFS 2014:458). That was *after* the SI2015 visits.
- The requirement of a school director entered into force on 1 July 2018 (SFS 2018:608). The director is to assist the provider, and according to the preparatory works inform those ultimately responsible when their powers are not enough.

The legal text is taken from the statutes themselves where possible, and otherwise from the reviews' reproduction of it. The Local Government Act for the two earlier periods (1991:900) has not been checked.

---

## Coverage

Coverage is the share of codes that are not X.

| Period | Formal | Actual |
|---|---|---|
| 1991–2006 | 8 of 24 | 5 of 24 |
| 2013/14 | 36 of 60 | 27 of 60 |
| 2020/21 | 38 of 60 | 16 of 60 |

| Actual, by decision type | 2013/14 | 2020/21 |
|---|---|---|
| B2 Allocation between school units | 11 of 18 | 1 of 18 |
| B3 Allocation within the school unit | 2 of 18 | 0 of 18 |
| B5 Follow-up and measures, N2–N4 | 14 of 18 | 15 of 18 |
| B5, pupils' influence (N6) | 0 of 6 | 0 of 6 |

**The scale is now used.** Among the actual codes there are 3 zeros, 37 ones and 8 twos. In the pilot every actual code was 1.

**The reviews did not ask what the protocol looks for.** SI2015 explicitly did not examine the division of responsibility within the provider (p. 41) or resource allocation as such (p. 27). SI2021 examined the process of delegation, not what was delegated (p. 11). Allocation within the school therefore ends up almost entirely X.

---

## What the coding shows

These are patterns in an unchecked coding, not conclusions.

### 1. The political level is "partly" on everything in follow-up

| B5, committee (N2) | M | I | K | In | A |
|---|---|---|---|---|---|
| Formal | 2 | 2 | 1 | 2 | 2 |
| Actual 2013/14 | 1 | 1 | 1 | 1 | 1 |
| Actual 2020/21 | 1 | 1 | 1 | 1 | 1 |

The gap between formal and actual is 1 on mandate, information, initiative and accountability, and it is the same in both periods. One example: the committee has the right to decide which delegated decisions are to be reported to it, but none of the 33 committees in 2020/21 had used that right (SI2021 p. 31). Several politicians say they are part-time politicians, and some describe themselves as highly dependent on the school director (p. 36).

### 2. The administration's role shifts

| B5, administration (N3), actual | M | I | K | In | A |
|---|---|---|---|---|---|
| 2013/14 | 2 | 1 | 1 | 1 | 1 |
| 2020/21 | 1 | 2 | 1 | 2 | 1 |

In 2013/14 development measures are often described as annual commitments made by the administration, but they follow regional or national signals more often than the provider's own analysis (SI2015 pp. 24, 26). In 2020/21 the school director is well informed and often proposes what should be delegated to them and which reporting requirements should apply. The review calls this delegation "in reverse order" (SI2021 pp. 6, 18–19, 33). Which follow-up decisions the director makes is not reported.

The pattern resembles what research has described as officials gaining influence relative to politicians (SI2021 p. 36). But the two reviews asked different questions, so part of the difference may come from what was asked.

### 3. The principal level

The principal mainly holds the mandate for follow-up at the school unit in both periods (M 2). Initiative goes from 1 to 2: in 2013/14 dialogue is missing at several providers and general initiatives are decided despite principals' analyses (SI2015 pp. 25–27). In 2020/21 tasks are often identified in the schools and passed upward (SI2021 p. 33).

**Authority depth for follow-up:** in 2013/14 no level reaches the threshold (the principal meets 2 of 4 criteria). In 2020/21 authority depth is the principal level (3 of 4). With the lower threshold of 2 of 4, it is the principal level in both periods. **The 2020/21 result hinges on a contested code:** the second coder set the principal's initiative to 1, and then no level reaches the threshold in either period.

### 4. Allocation between schools in 2013/14

The provider decides on an allocation key, often with a structural supplement (M 2), but generally does not follow up whether the allocation affects results (A 0) (SI2015 pp. 27–28). Which level within the provider decides cannot be determined, so the codes apply to both committee and administration. For 2020/21 there is almost nothing on allocation between schools.

### 5. The 1990s

More than half of municipalities mentioned compensatory resource allocation in their school plan during the 1990s, and a third after 2000, but rarely concretely (IFAU2014 section 8.2.3). The plans rarely set out concrete measures (section 8.3). In outcomes, allocation within municipalities is compensatory mainly for the weakest 20 per cent of schools (sections 9.5.3–9.5.4). Outcomes do not show who decided, so that code gets at most 1.

### 6. The pupils

The law gives pupils the right to raise issues through forums for consultation (formal In 2), but no decision mandate (formal M 0). In practice every pupil position is X. In SI2015 pupils appear as survey respondents (p. 18), not as participants in follow-up. In SI2021 they are not mentioned as actors at all. For [H23](/evidens/syntes/matris/) this is a silence in the material, not evidence that pupils lack influence.

---

## Flags

**Nested centralisation (H4):** no signature in any period. This is not a result against H4. The flag requires formal mandate at the lower level and actual mandate above. The administration's formal mandate is X in every period, because delegation orders are missing from the material. Allocation within the school unit, where H4 should show, is almost uncoded.

Two observations in SI2021 point to an H4-like pattern earlier, but are not coded because they are retrospective or isolated. Politicians in several municipalities say they previously meddled in matters that are the principal's responsibility (p. 13). At some providers the principal's decision rights have been changed without the principal being told why (p. 29).

**Left responsibility:** the flag is set twice in 2020/21, both times in the *without support* variant.

| Pair | What the codes show |
|---|---|
| Committee → administration (B5) | The committee has formal accountability but actual 1; the school director takes the initiative (In 2) |
| Administration → principal (B5) | The director has formal accountability 1 and actual 1; the principal takes the initiative (In 2); the principal's resources and capacity are 1 |

The review describes the same conditions as trust-based governance with continuous dialogue, where tasks are identified from below (SI2021 pp. 33–35). It also shows unclear expectations at 13 of 33 providers (p. 27) and politicians who in some cases describe themselves as highly dependent on the director (p. 36). **The flag cannot tell responsibility that is abandoned from responsibility that is entrusted.** It marks where to look more closely, but cannot decide which it is.

**An error in the flag calculation was found.** For allocation between schools in 2013/14 the flag was triggered between committee and administration, but the two levels have identical codes because the source does not separate them. The flag is not counted.

One municipality in SI2021 names the principle of subsidiarity as a guiding principle of its governance: decisions should be made at the lowest appropriate level (p. 34).

---

## Double-coding

29 positions (20 per cent, stratified across periods, levels and dimensions) were coded blind by Gemini from the reviews' full text. DeepSeek could not handle the files. Gemini did not see Claude's codes. This is a consistency check between two language models, not independent validation.

| | Match | Agreement on X | Alpha, X as category | Alpha, X as missing |
|---|---|---|---|---|
| Actual codes | 20 of 29 | 26 of 29 | 0.45 | 0.32 |
| Formal codes | 13 of 29 | 23 of 29 | 0.22 | 0.23 |

Both are below the 0.67 threshold. Under the protocol, the codebook must then be rewritten for the dimensions where disagreement lies.

**Where disagreement lies:**

| Dimension | Actual codes matching | Formal codes matching |
|---|---|---|
| M Mandate | 5 of 10 | 5 of 10 |
| In Initiative | 3 of 6 | 1 of 6 |
| I Information | 4 of 5 | 2 of 5 |
| A Accountability | 6 of 6 | 3 of 6 |
| R, K | 2 of 2 | 2 of 2 |

**Three causes:**

1. **Where the line for "mainly" goes.** Claude set actual code 2 more often than Gemini, especially for mandate. Gemini set 2 only once. In at least one case Gemini has better support: tasks passed upward from principals applies to "several" providers (SI2021 p. 33), not the typical provider, and rule 1 then points to code 1.
2. **How general legal requirements are coded formally.** Claude read the provider's general responsibility together with the Local Government Act's ban on delegating matters of quality as code 2 for the committee. Gemini set 1. The codebook does not say which applies.
3. **Rules that were not followed.** Gemini did not use the rule that formal initiative follows formal mandate, and never gave a "not determined" level. Part of the disagreement on initiative is therefore about rule compliance, not only the codebook.

**What this means for the patterns above:** that the committee scores "partly" in follow-up holds, since both coders agree on the actual codes there. That the school director takes the initiative in 2020/21 also holds; both set 2. By contrast, authority depth for 2020/21, and partly the shift in the administration's mandate, rest on codes the second coder did not share.

## What the material cannot say

- **There is no T0.** No material concerns 2025–2027, so the baseline before the 2028 reforms is still missing.
- **The periods are hard to compare.** The reviews have different samples and questions. A difference between periods may reflect what was asked, not what changed.
- **Secondary analysis inherits the reviews' limits.** What the reviews did not ask about becomes X.
- **Agreement is too low.** The codebook needs rewriting before the results can be tested against the hypotheses.

---

## Candidates for version 0.4

Version 0.3 is frozen, so the changes are not applied in this coding. After external review and with some additions, they are included in the [draft of version 0.4](/evidens/datamodeller/matt/mandatkedjan/). Two of the questions were also settled there: process-oriented reviews get low coverage reported per source, and purposive samples are not coded.

1. **Flags are not calculated between positions that are not level-determined** relative to each other.
2. **The left-responsibility flag** needs evidence on support to be interpretable. The condition compares the lower level's initiative or accountability with the higher level's actual accountability; this should be stated explicitly.
3. **Process-oriented reviews** fit decision types poorly. Either a category for delegation in general is needed, or low coverage must be accepted.
4. **Purposive samples**, such as SV2018, need a chain type of their own or an explicit rule that they are not coded.
5. **The line for actual code 2 in type chains** needs anchors tied to the share of providers: "most" or more gives 2, "several" or "some" gives at most 1.
6. **Formal coding of general legal requirements** needs a rule: when the law gives the provider a task and the Local Government Act bans delegation, which code does the committee get?
7. **Double-coding material** should include a per-row checklist for the rules on initiative and level determination.

---

## Next steps

1. **Provider chains from municipalities' own documents.** Delegation orders and allocation models are public. A few municipalities would give the formal codes for the administration and make H4 testable.
2. **Material for T0**, for example newer reviews or the Schools Inspectorate's decisions per provider.

---

*First application, December 2026. Coded under protocol version 0.3 and recoded under version 0.4.*
