# The Chain of Mandates

## Protocol and codebook for mapping mandates across levels

**Status: version 0.1, draft before freezing.** The protocol has not yet been applied to real data. Once frozen, it may not be changed during an ongoing coding. Changes are made in a new version, and every coding states which version it followed.

---

## Why a protocol

The same gap recurs across the project. The nested centralisation hypothesis (**H4**) is limited by the lack of any mapping of mandates below the municipal level. The synthesis claim that formal decentralisation is an insufficient proxy for subsidiarity (**C2**) rests on the same mapping, and it is also the first next step in the [school case](/evidens/fall/sverige/skoldecentralisering/). The highest-priority evidence gap, a direct measure of decision proximity, in practice requires the same tool.

The project already has four frameworks addressing the same thing: the [authority depth](/evidens/datamodeller/matt/auktoritetsdjup/) measure, the [decision proximity](/evidens/datamodeller/matt/beslutsnarhet/) measure, the recursive test in the school case, and the decentralisation checks in the [evidence standards](/evidens/sa-vet-vi/evidensstandarder/). The Chain of Mandates merges them into *one* coding. Authority depth and decision proximity become calculations from the same coding, not separate instruments.

The protocol produces a **profile**, not an index. There is no composite score, in line with the project's warning against a premature subsidiarity index.

---

## Basic concepts

- **Chain:** the ordered sequence of levels at which a decision can be made, from the highest formally responsible level to the lowest affected one.
- **Function:** the activity being mapped, for example resource allocation in compulsory school.
- **Decision type:** a bounded kind of decision within the function. Mandates are mapped per decision type, since the same level may have wide room in one decision and none in another.
- **Formal:** what law, ordinances and local governing documents say.
- **Actual:** what can be evidenced about how it works in practice.
- **Time point:** when the situation applies. Documents dated before a reform describe the situation before, even if they are read later.

**The unit of analysis** is a *cell*: a combination of provider, decision type, level, dimension, formal or actual, and time point.

---

## The chain for schools

| Level | Municipal provider | Independent provider |
|---|---|---|
| N1 State | Riksdag, government, National Agency for Education, Schools Inspectorate | Same |
| N2 Provider's political level | Municipal council, responsible committee | Board |
| N3 Provider's administration | Director of education and administration | Director of education or equivalent |
| N4 School unit | Principal | Principal |
| N5 Teaching | Teachers and teaching teams | Teachers and teaching teams |
| N6 Pupils (optional) | Pupil council, pupil influence | Same |

N6 is coded only when the decision type concerns pupils' influence, for example when testing [H23](/evidens/syntes/matris/).

---

## Decision types for the first function

The first function is **resource allocation in compulsory school**. It is publicly documented, connects to the school case, and is directly affected by the proposals for a guiding norm for school funding.

| Code | Decision type |
|---|---|
| B1 | The total budget frame for compulsory school |
| B2 | The allocation model between school units, including weighting by pupils' needs |
| B3 | Allocation within the school unit: posts, groups and special support |
| B4 | The organisation of teaching and teaching methods |
| B5 | Follow-up of results and decisions on measures |

---

## The six dimensions

The dimensions are the recursive test from the school case: did authority, information, resources, capacity and initiative move, and can responsibility be traced?

| Dimension | Question at each level |
|---|---|
| **M** Mandate | Does the level have the right to make the decision, and is it actually made here? |
| **I** Information | Does the level have the information the decision requires, and is it used? |
| **R** Resources | Does the level control the funds and staff needed to act? |
| **K** Capacity | Does the level have the competence, time and analytical ability to use its mandate? |
| **In** Initiative | Can the level raise the issue itself, and does it? |
| **A** Accountability | Can the outcome be traced to the level, and is it followed up with effect? |

---

## Codebook

Each cell is coded on a three-point scale, separately for formal and actual.

| Code | Meaning |
|---|---|
| **2** | Largely: the dimension is present at the level for this decision type |
| **1** | Partly: the dimension is present but limited, conditional or uneven |
| **0** | Absent: evidenced that the dimension is not present at the level |
| **X** | Insufficient evidence |

**X is not 0.** That something does not show in the material does not mean it is absent. A cell may only be coded 0 when there is evidence of absence.

### Criteria per dimension

| Dimension | Formal 2 | Actual 2 | Typical signs of 1 |
|---|---|---|---|
| M Mandate | Law, ordinance or delegation order gives the level the right to decide | Decisions of this type are evidenced as made at the level, not just implemented | The decision is made here but within narrow limits set above |
| I Information | The level is entitled to or shall receive the data the decision requires | Material shows the information exists and is used in decisions | The information exists but is used sporadically or only for reporting upwards |
| R Resources | The level has its own budget or staff for the decision type | The level can reallocate funds or staff without approval from above | Reallocation is possible but needs approval, or covers only a small share |
| K Capacity | The level shall have functions for analysis and follow-up | Material shows analysis and follow-up are actually done with adequate quality | The function exists but is thin, uneven or dependent on individuals |
| In Initiative | The level may raise matters or propose changes | Material shows issues are raised here and lead somewhere | Issues are raised but rarely taken up above |
| A Accountability | Responsibility for the outcome is assigned to the level | Follow-up happens and leads to measures or consequences | Responsibility is assigned but unclear relative to other levels |

### Types of evidence

| Code | Type | Used for |
|---|---|---|
| D1 | Law, ordinance, regulation | Formal |
| D2 | Local governing document: delegation order, rules of procedure, resource allocation model | Formal |
| D3 | Minutes, decisions, budget documents | Actual |
| D4 | Review or evaluation with interviews or document studies, for example the Schools Inspectorate's quality reviews | Actual |
| D5 | Statistics | Actual |
| D6 | Survey, for example the school survey or the National Agency for Education's teacher panel | Actual |

---

## Rules of evidence

1. **Formal is coded from D1 and D2.** Actual may not be coded from D1 or D2 alone.
2. **Actual 2 requires** either a D3 item showing the dimension being exercised, or two independent items of types D4 to D6.
3. **A single interview statement** reported in a review gives at most Low confidence.
4. **Variation as evidence of discretion.** Differences in decisions between comparable units count as evidence of actual mandate only if the difference can be traced to a decision at that level, and not to, for example, pupil composition. Without such a link, code at most 1, with a note.
5. **Reviews often describe a sample.** When a national review describes a pattern among reviewed providers, it is coded as a *type chain*, not as the situation in a particular municipality.
6. **Confidence is stated per cell:** High, Medium or Low.
7. **Coding is blind to outcomes.** The coder does not look at the schools' or municipality's results while coding.

---

## Derived measures

The measures are calculated from the coding. None of them is merged into a single score.

**The gap between formal and actual.** Formal code minus actual code, per level and dimension. A positive gap means more is assigned than can be evidenced in practice.

**[Authority depth](/evidens/datamodeller/matt/auktoritetsdjup/).** The measure's four criteria correspond to four cells: legal authority (M formal), exercised discretion (M actual), resource control (R actual) and initiative (In actual). Authority depth is the lowest level where at least three of the four are coded 2.

**[Decision proximity](/evidens/datamodeller/matt/beslutsnarhet/).** Representation depth is the number of levels between those affected and the lowest level with actual mandate 2. Discretion at the point of contact is M actual at the lowest coded level. Response lag can rarely be coded from documents and is left as X until other material exists.

**Coherence between dimensions.** For each level: on how many of the six dimensions is the actual code 2? This shows whether mandate, resources, information and capacity move together, which is the core of the recursive test.

**Signature of nested centralisation (H4).** A flag is set when the mandate formally lies at a lower level but actual resources or actual initiative remain one level above. The flag marks something to examine more closely, not a conclusion.

---

## Procedure

1. **Choose the chain and decision types** and document the choice.
2. **Freeze the protocol.** State version and date.
3. **Gather material** and register each source with an ID in the project's source register.
4. **Code the formal first** for all cells, then the actual.
5. **Double-code at least 20 per cent** of cells. Report the share of matching codes and Cohen's kappa. A second coding by an AI model is only a consistency check, not independent validation, since models can share the same sources of error (cf. H11).
6. **Publish all cells**, including X, with evidence and confidence.

A coding template in table form with the columns below is used for each coding:

| Field | Content |
|---|---|
| chain | Provider or type chain |
| time_point | T-1, T0, T1 |
| decision_type | B1–B5 |
| level | N1–N6 |
| dimension | M, I, R, K, In, A |
| formal_code | 0, 1, 2, X |
| actual_code | 0, 1, 2, X |
| evidence | Source ID and page or section |
| evidence_type | D1–D6 |
| confidence | High, Medium, Low |
| note | Free text |
| coder | Initials or model |
| date | Date of coding |

---

## Time points

| Time point | Period | Typical material |
|---|---|---|
| T-1 | The 1990s, after municipalisation | IFAU's analysis of municipal school plans, early Schools Inspectorate reviews |
| T0 | 2025–2027, before the 2028 reforms | Delegation orders, resource allocation models, Schools Inspectorate decisions, the school survey |
| T1 | 2029–2031, during introduction | The same types of material |

T0 can be reconstructed afterwards from documents dated before 2028. What cannot be reconstructed is how people experienced the situation at the time.

---

## Link to the transition valleys

The protocol provides indicators for the [transition valleys](/overgang/overgangsdalen/) that the [education analysis](/system-analys/utbildning/) predicts for 2028–2031.

| Valley | Cells that show it |
|---|---|
| Knowledge valley | I and K actual at N3 and N4, compared between T0 and T1 |
| Coordination valley | Changes in M and R between N2, N3 and N4 |
| Accountability valley | A formal and actual, especially the gap between them |
| Legitimacy valley | Requires material on experiences; coded X if none exists |

---

## First application

The first application builds on material others have already collected. It is done as a secondary analysis and reported as such.

- The Schools Inspectorate's quality reviews of providers' governance, among them [*Huvudmannens styrning av grundskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2015/huvudmannens-styrning/slutrapport---huvudmannens-styrning-av-grundskolan.pdf) (2015:01), [*Kommuners styrning av gymnasieskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2018/kommuners-styrning-av-gymnasieskolan/slutrapport---kommuners-styrning-av-gymnasieskolan---2018.pdf) (2018) and the review of [providers' governance through delegation and follow-up](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2021/huvudmannens-styrning/hm-styrning-rapport.pdf) (2021).
- The National Agency for Education's [mapping of providers' work on local governance](https://skolverket.se/download/18.6bfaca41169863e6a65d3cb/1553967992536/pdf396) (2018).
- IFAU's analysis of municipal school plans in [report 2014:25](https://www.ifau.se/globalassets/pdf/se/2014/r-2014-25-decentralisering-skolval-och-friskolor.pdf), for T-1.

The reviews first yield a national type chain. The Schools Inspectorate also issues decisions per reviewed provider, so chains for individual municipalities can be coded in a second step.

---

## Known limitations

- **The teacher and pupil levels** are hard to reach through documents. There the coding relies on surveys and reviews, and many cells will be X.
- **Secondary analysis inherits the reviews' samples and questions.** What the reviews did not ask about cannot be coded.
- **Capacity and accountability** require more judgement than the other dimensions and will have lower agreement.
- **Chains of different length** cannot be compared directly. Authority depth is therefore stated as a level in the chain, not as a number to compare across functions.

## What would show the protocol does not work

- **Low agreement between coders**, below 0.6 in kappa, means the codebook must be rewritten.
- **More than half of the actual cells coded X.** Then the documentary material is insufficient for what the protocol asks.
- **The dimensions always move together.** Then the six dimensions are in practice fewer, and the model should be simplified.

---

## Related hypotheses and measures

**H4** (nested centralisation), **C2** (formal decentralisation as an insufficient proxy), **H1** (local information requires actual discretion), **H3** (capacity), **H10** (representation chains), **H23** (young people's voice, via N6). The [authority depth](/evidens/datamodeller/matt/auktoritetsdjup/) and [decision proximity](/evidens/datamodeller/matt/beslutsnarhet/) measures are calculated from the protocol.

---

*Version 0.1, December 2026. Updated when the protocol is frozen and when the first coding is published.*
