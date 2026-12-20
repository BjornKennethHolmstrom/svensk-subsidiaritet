# Mandatkedjan: metodpilot 2018

## Vad piloten visade om protokollet

**Status: metodnotis.** Piloten prövade [Mandatkedjan](/evidens/datamodeller/matt/mandatkedjan/) version 0.2. Syftet var att hitta brister i protokollet och kodboken, inte att dra slutsatser om skolans styrning. Inga resultat härifrån får användas som evidens för H4, C2 eller någon annan hypotes.

---

## Vad som kodades

- **Material:** Skolinspektionens kvalitetsgranskning [*Kommuners styrning av gymnasieskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2018/kommuners-styrning-av-gymnasieskolan/slutrapport---kommuners-styrning-av-gymnasieskolan---2018.pdf) (2018). Granskningen omfattar 27 kommuner och 3 gymnasieförbund som besöktes mellan oktober 2017 och januari 2018. Rektorer, förvaltningsledning, nämndens ledning och kommunstyrelsens presidium intervjuades.
- **Avgränsning:** beslutstyperna B2 (fördelning mellan skolenheter) och B3 (fördelning inom skolenheten), nivåerna N2–N4 och alla sex dimensionerna.
- **Kedjor:** en typkedja för de granskade huvudmännen (36 positioner) och en huvudmannakedja för Jämtlands gymnasieförbund (18 positioner, endast B2).
- **Kodare:** Claude. Tolv positioner dubbelkodades av ChatGPT och DeepSeek (se nedan).

Alla koder finns i kodfilen `mandatkedjan-pilot-2018.csv`.

---

## Täckningsgrad

Täckningsgrad är andelen koder som inte är X.

| Kedja | Formellt | Faktiskt |
|---|---|---|
| Typkedja | 15 av 36 (42 %) | 25 av 36 (69 %) |
| Jämtlands gymnasieförbund | 0 av 18 (0 %) | 3 av 18 (17 %) |

| Nivå i typkedjan | Formellt | Faktiskt |
|---|---|---|
| N2 Nämnd | 8 av 12 | 7 av 12 |
| N3 Förvaltning | 2 av 12 | 9 av 12 |
| N4 Rektor | 5 av 12 | 9 av 12 |

Av de 25 faktiska koderna i typkedjan som inte är X var **alla 25 kodade 1**. Ingen faktisk kod blev 2.

---

## Åtta brister i protokollet

**1. Skalan kollapsar när det bara finns en källa.** Enligt regel 2 och 3 krävs ett D3-belägg eller två oberoende belägg för att sätta faktisk kod 2. En enda granskning räcker därför aldrig till 2. I fem positioner, tre i typkedjan och två för Jämtland, pekade underlaget tydligt mot 2 men fick kodas 1. Resultatet blev att alla koder blev 1, och då går det varken att beräkna auktoritetsdjup eller samstämmighet mellan dimensionerna. Protokollet blandar ihop *hur stark* en kod är med *hur säkert* den är belagd.

**2. Lagen skiljer inte på nämnd och förvaltning.** Skollagen talar om "huvudmannen". Utan lokala styrdokument (D2) går det inte att avgöra formellt om ett mandat ligger på N2 eller N3. Därför kunde bara 2 av 12 formella koder sättas på förvaltningsnivån.

**3. Mandat och resurser överlappar för resursbeslut.** När beslutet *gäller* resurser blir frågan om nivån beslutar (M) och frågan om den kontrollerar resurserna (R) i praktiken samma fråga. I tre positioner noterades överlappningen.

**4. En typkedja beskriver en fördelning, inte ett läge.** Granskningen anger mönster som "18 av 30" eller "hälften". Koden 1 fick då två olika betydelser: att något finns delvis hos alla huvudmän, eller att det finns fullt ut hos hälften. Protokollet saknar ett sätt att hålla isär det.

**5. H4-flaggan ser bara åt ett håll.** Flaggan fångar mandat som formellt flyttats ned men i praktiken stannat ovanför. Granskningens tydligaste mönster var det omvända: huvudmannen följer upp lite, och ansvaret hamnar i praktiken hos rektorerna utan stöd. Det liknar det som SOU 2014:5 beskrev som att staten "abdikerade", fast mellan huvudman och rektor. Protokollet har ingen flagga för det mönstret.

**6. Tidpunkterna passar inte allt material.** Materialet från 2017/18 passar inte in i T-1, T0 eller T1. Fältet för tidpunkt behöver ange den faktiska perioden.

**7. Huvudmannakedjor går inte att bygga från tematiska granskningar.** Jämtlands gymnasieförbund nämns bara som exempel, och 15 av 18 faktiska koder blev X. Protokollets eget kriterium, att fler än hälften av de faktiska koderna är X, slog till. Huvudmannakedjor kräver Skolinspektionens beslut per huvudman eller lokala dokument.

**8. Underlaget lästes inte i fulltext.** Webbplatsen för Skolinspektionen kunde inte nås direkt från arbetsmiljön. Rapporten lästes därför genom ett verktyg som sammanfattar sidan. Sidhänvisningar och formuleringar i kodfilen behöver kontrolleras mot rapporten innan någon kod används skarpt.

---

## Dubbelkodning

Tolv positioner, stratifierade över nivåer och dimensioner, kodades blint av ChatGPT och DeepSeek (gratisversionerna) utifrån samma utdrag och lagrum som Claude använde. Ingen av dem såg Claudes koder.

| | Alla tre lika | Krippendorffs alfa, X som kategori | Alfa, X som saknat värde |
|---|---|---|---|
| Formella koder | 9 av 12 | 0,69 | 0,69 |
| Faktiska koder | 9 av 12 | 0,20 | 0,48 |

**Faktiska koder: hög överensstämmelse, låg alfa.** Alla tre kodarna satte nästan bara 1, eftersom regeln om två oberoende belägg gällde för dem också. DeepSeek skrev uttryckligen att koden stannade på 1 för att "underlaget är en källa". När nästan alla koder har samma värde ger slumpen redan hög överensstämmelse, och alfa blir låg och instabil. Dubbelkodningen bekräftar alltså brist 1: med version 0.2 går samstämmigheten för de faktiska koderna inte att mäta.

**Formella koder: alfa strax över tröskeln 0,67.** Med tolv positioner och tre kodare som alla är språkmodeller är det ett grovt mått, inte en mätning av reliabilitet.

**Var kodarna skilde sig åt, och vad det lärde oss:**

| Position | Koder (Claude, ChatGPT, DeepSeek) | Orsak | Ändring i version 0.3 |
|---|---|---|---|
| B2, rektor, M faktiskt | 1, 0, 0 | Claude höjde koden för ett enstaka exempel på samordning. De andra såg att beslutet i regel fattas ovanför. | Enstaka medverkan ger 0, med notering. Claude ändrar sin kod. |
| B2, förvaltning, In faktiskt, och B3, förvaltning, I faktiskt | 1, X, 1 | Granskningen säger "huvudmannen". ChatGPT ansåg att det inte gick att avgöra om förvaltningen själv agerade. | Problemet i brist 2 gäller också faktiska koder. Regeln om nivåbestämning gäller båda. |
| B3, nämnd, A formellt | 1, 2, 0 | Oklart vad ansvar betyder för en nivå ovanför den som beslutar. | A ovanför den beslutande nivån avser ansvaret att följa upp. Ett allmänt krav i lag ger 1. |
| B3, rektor, K formellt | X, 1, 1 | Claude räknade inte det allmänna kravet på kvalitetsarbete som formell kapacitet. | Kravet ger formell kod 1. Claude ändrar sin kod. |
| B3, rektor, In formellt | X, 2, 1 | Oklart om rätten att besluta innebär rätt att väcka frågan. | Formell In följer formell M. |

ChatGPT satte dessutom säkerheten Låg på koden X. Version 0.3 slår fast att X inte har någon säkerhet.

## Ändringar i version 0.3

Ändringarna är införda i [version 0.3](/evidens/datamodeller/matt/mandatkedjan/). Utöver dem som följer av dubbelkodningen ovan:

| Brist | Ändring |
|---|---|
| 1 | Skilj kodens styrka från säkerheten. En granskning som bygger på egna intervjuer eller dokumentstudier på den kodade nivån får ge faktisk kod 2, men med högst säkerheten Medel. Säkerheten Hög kräver två oberoende belägg. |
| 2 | När lagen bara talar om "huvudmannen" får den formella koden sättas på både N2 och N3, med noteringen "ej uppdelat i lag". |
| 3 | För resursbeslut definieras R som resurserna för att *genomföra och följa upp* beslutet, till exempel tid och stödfunktioner, inte de resurser som fördelas. |
| 4 | Typkedjor kodar den typiska huvudmannen (median), och ett nytt fält, *spridning*, anger andelen huvudmän som mönstret gäller, när granskningen redovisar det. |
| 5 | En ny flagga, *lämnat ansvar*, sätts när den högre nivån har formellt ansvar men låg faktisk uppföljning och initiativ, medan den lägre nivån har högre faktiskt initiativ eller ansvar. Den kopplas till H4 som dess motsatta sida. |
| 6 | Fältet för tidpunkt anger den faktiska perioden. T-1, T0 och T1 blir ett eget fält. |
| 7 | Huvudmannakedjor kodas bara från material som gäller den enskilda huvudmannen. |
| 8 | Skarp kodning kräver rapporternas fulltext. |

---

## Kontrollkodning av version 0.3

Samma tolv positioner kodades på nytt av ChatGPT och DeepSeek, i nya chattar, med reglerna i version 0.3. Claudes nya koder räknas inte, eftersom Claude redan sett de andra kodarnas svar.

| ChatGPT och DeepSeek | Version 0.2 | Version 0.3 |
|---|---|---|
| Formella koder lika | 10 av 12 | 11 av 12 |
| Faktiska koder lika | 10 av 12 | 10 av 12 |
| Alfa, formella koder | 0,78 | 0,89 |
| Alfa, faktiska koder | 0,45 | 0,73 |
| Värden som de faktiska koderna använde | 0, 1, X | 0, 1, 2, X |

**Skalan fungerar nu.** Två positioner fick faktisk kod 2 från båda kodarna, båda om rektorns mandat och initiativ inom skolan. Tre positioner fick 0. Det gör de härledda måtten möjliga att beräkna.

**Kvarvarande oenighet** gällde ansvar på förvaltningsnivån (1 mot X) och nämndens faktiska ansvar (1 mot 0). Den första är samma nivåproblem som tidigare; ChatGPT följde regeln om nivåbestämning, DeepSeek satte X. I den andra stämmer 1 bättre med ankaret, eftersom uppföljning sker men utan verkan, och 0 kräver att ingen uppföljning sker.

**Ett fel i kontrollunderlaget, inte i protokollet.** I underlaget stod N2 förkortat som "nämnd". Båda kodarna satte därför 0 för nämndens mandat mellan skolenheterna, trots att kommunfullmäktige beslutar om principerna för fördelningen. I protokollet ingår kommunfullmäktige i N2, och då hade koden blivit 1. Underlag till framtida kontroller återger nivåerna i sin helhet.

**Spridning** fylldes ibland i med andelar som inte gäller huvudmän, till exempel andelen rektorer med kort tjänstetid. Protokollet förtydligades före frysningen.

Protokollet frystes som version 0.3 den 20 december 2026.

## Kontroll mot fulltexten

När rapporten senare kunde läsas i fulltext kontrollerades utdragen E1–E11. Sidhänvisningarna stämmer. Två fel hittades:

- **Uppgiften om rektorernas tjänstetid** (omkring 70 procent kortare än fem år) kommer från en annan granskning, Skolinspektionens *Helhet i utbildningen på gymnasiets yrkesprogram* (2017), som rapporten citerar på s. 33. Den är alltså inte granskningens egen iakttagelse, och positionen rektor, kapacitet för fördelning inom enheten borde ha kodats X.
- **Om Jämtlands gymnasieförbund** innehåller fulltexten mer än sammanfattningen gav: en fördelningsmodell i tre delar där rektorernas bedömning av resursbehov ingår (s. 16), ett eget undervisningsmaterial (s. 18) och en målstruktur där analys lett till åtgärder (s. 24). Den låga täckningen för förbundet berodde alltså delvis på brist 8, inte bara på brist 7.

Pilotkodningen har inte ändrats i efterhand. Felen redovisas här.

## Vad materialet antydde, utan att det räknas som resultat

Mönstret i punkt 5 är det mest intressanta som kom fram, och det ska prövas i den skarpa kodningen, inte dras som slutsats här. Om det håller visar det att decentraliseringens problem inte bara är att mandat fastnar ovanför (H4). Ansvar kan också skjutas nedåt utan att kapacitet och stöd följer med. Det stämmer med det rekursiva testets grundfråga i [skolfallet](/evidens/fall/sverige/skoldecentralisering/), men från andra hållet.

Med båda kontrollkodarnas koder sätts den nya flaggan för lämnat ansvar för beslutstyp B3: nämnden har formellt ansvar men faktiskt högst kod 1, medan rektorns faktiska initiativ har kod 2. Rektorns resurser och kapacitet har kod 1, så flaggan blir *lämnat ansvar utan stöd*. Det visar att flaggan går att beräkna, inget mer.

---

## Nästa steg

1. **Den skarpa kodningen** görs på granskningarna från 2015 och 2021, i fulltext.

---

*Metodnotis, december 2026.*
