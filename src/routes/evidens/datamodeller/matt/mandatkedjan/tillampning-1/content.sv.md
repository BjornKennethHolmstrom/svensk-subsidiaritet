# Mandatkedjan: första tillämpningen

## Kommunala huvudmän i grundskolan, 1991–2021

**Status: första kodning enligt [version 0.3](/evidens/datamodeller/matt/mandatkedjan/), inte dubbelkodad ännu.** Resultaten får inte ändra konfidensen för H4, C2 eller någon annan hypotes förrän samstämmigheten mellan kodare är redovisad. Det är protokollets egen regel.

---

## Kort sagt

- **Materialet räcker bara för uppföljning (B5).** Av alla faktiska koder är mer än hälften X i varje period, vilket är protokollets egen varningssignal. Uppföljning och åtgärder på nivåerna N2–N4 är undantaget: där är 14 av 18 respektive 15 av 18 koder satta.
- **Den politiska nivån får "delvis" på allt.** I båda perioderna får nämnden kod 1 på alla fem kodade dimensioner i uppföljningen, medan lagen ger den kod 2 på fyra av dem.
- **Förvaltningens roll förskjuts.** 2013/14 fattar förvaltningen beslut om insatser men följer nationella signaler. 2020/21 sätter skolchefen dagordningen och föreslår ofta själv vad som ska delegeras till hen.
- **H4 går inte att pröva med det här materialet.** Fördelningen inom skolenheten, där nästlad centralisering borde synas, är nästan helt okodad, och delegeringsordningar saknas.
- **Flaggan för lämnat ansvar slår till två gånger 2020/21**, men skiljer inte mellan att ansvar lämnas och att det anförtros.

---

## Vad som kodades

| ID | Källa | Period | Huvudmän | Hur den används |
|---|---|---|---|---|
| IFAU2014 | IFAU, [rapport 2014:25](https://www.ifau.se/globalassets/pdf/se/2014/r-2014-25-decentralisering-skolval-och-friskolor.pdf), kap. 8–9 | 1991–2006 | 69 kommuners skolplaner; resursutfall i alla kommuner | Politisk nivå och förvaltning, för B2 och B5 |
| SI2015 | Skolinspektionen, [rapport 2015:01](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2015/huvudmannens-styrning/slutrapport---huvudmannens-styrning-av-grundskolan.pdf) | Besök nov 2013–mars 2014 | 19 kommunala och 17 enskilda; bara de kommunala kodas | B2, B3 och B5 |
| SI2021 | Skolinspektionen, [*Huvudmannens styrning genom tydlighet i delegering och uppföljning*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2021/huvudmannens-styrning/hm-styrning-rapport.pdf) | 2020–2021 | 33 kommunala | B2, B3 och B5 |
| SV2018 | Skolverket, [PM om huvudmäns lokala styrning](https://skolverket.se/download/18.6bfaca41169863e6a65d3cb/1553967992536/pdf396) | 2018 | 10 utvalda | **Inte kodad.** Urvalet består av huvudmän som arbetat aktivt med sin styrning eller själva bedömer den som ändamålsenlig. Det kan inte ge en typkedja. |

Kodningen omfattar 144 positioner i en typkedja för kommunala huvudmän: nämnd (N2), förvaltning (N3), rektor (N4) och, för uppföljning, elevernas kollektiva inflytande (N6). För 1990-talet kodas bara nämnd och förvaltning. Alla koder finns i kodfilen `mandatkedjan-tillampning-1.csv`.

**Lagen ändrades mellan perioderna**, och de formella koderna följer det:

- Kravet att kommuner ska fördela resurser efter elevernas behov, och rektorns ansvar att göra det inom enheten, trädde i kraft den 1 juli 2014 (SFS 2014:458). Det var *efter* besöken i SI2015.
- Kravet på en skolchef trädde i kraft den 1 juli 2018 (SFS 2018:608). Skolchefen ska biträda huvudmannen, och enligt förarbetena informera den ytterst ansvariga när befogenheterna inte räcker.

Lagtexten är hämtad från författningarna själva där det gick, och annars från granskningarnas återgivning. Kommunallagen för de två tidigare perioderna (1991:900) är inte kontrollerad.

---

## Täckningsgrad

Täckningsgrad är andelen koder som inte är X.

| Period | Formellt | Faktiskt |
|---|---|---|
| 1991–2006 | 8 av 24 | 5 av 24 |
| 2013/14 | 36 av 60 | 27 av 60 |
| 2020/21 | 38 av 60 | 16 av 60 |

| Faktiskt, per beslutstyp | 2013/14 | 2020/21 |
|---|---|---|
| B2 Fördelning mellan skolenheter | 11 av 18 | 1 av 18 |
| B3 Fördelning inom skolenheten | 2 av 18 | 0 av 18 |
| B5 Uppföljning och åtgärder, N2–N4 | 14 av 18 | 15 av 18 |
| B5, elevernas inflytande (N6) | 0 av 6 | 0 av 6 |

**Skalan används nu.** Bland de faktiska koderna finns 3 nollor, 37 ettor och 8 tvåor. I piloten blev alla faktiska koder 1.

**Granskningarna frågade inte om det protokollet söker.** SI2015 granskade uttryckligen inte ansvarsförhållandena inom huvudmannen (s. 41) och inte resursfördelningen som sådan (s. 27). SI2021 granskade delegeringens process, inte vad som delegerades (s. 11). Därför blir resursfördelningen inom skolan nästan helt X.

---

## Vad kodningen visar

Detta är mönster i en okontrollerad kodning, inte slutsatser.

### 1. Den politiska nivån är "delvis" på allt i uppföljningen

| B5, nämnd (N2) | M | I | K | In | A |
|---|---|---|---|---|---|
| Formellt | 2 | 2 | 1 | 2 | 2 |
| Faktiskt 2013/14 | 1 | 1 | 1 | 1 | 1 |
| Faktiskt 2020/21 | 1 | 1 | 1 | 1 | 1 |

Gapet mellan formellt och faktiskt är 1 på mandat, information, initiativ och ansvar, och det är detsamma i båda perioderna. Ett exempel: nämnden har rätt att bestämma vilka beslut som fattas på delegation som ska anmälas till den, men ingen av de 33 nämnderna 2020/21 hade använt den rätten (SI2021 s. 31). Flera politiker säger att de är fritidspolitiker, och det förekommer att de beskriver sig som mycket beroende av skolchefen (s. 36).

### 2. Förvaltningens roll förskjuts

| B5, förvaltning (N3), faktiskt | M | I | K | In | A |
|---|---|---|---|---|---|
| 2013/14 | 2 | 1 | 1 | 1 | 1 |
| 2020/21 | 1 | 2 | 1 | 2 | 1 |

2013/14 beskrivs utvecklingsinsatser ofta som åtaganden som förvaltningen gör varje år, men insatserna följer oftare regionala eller nationella signaler än egen analys (SI2015 s. 24, 26). 2020/21 är skolchefen väl insatt och föreslår ofta själv vad som ska delegeras till hen och vilka återrapporteringskrav som ska gälla. Granskningen kallar det delegering i "bakvänd ordning" (SI2021 s. 6, 18–19, 33). Vilka beslut om uppföljning skolchefen själv fattar redovisas inte.

Mönstret liknar det forskningen beskrivit som tjänstemännens ökade inflytande i förhållande till politikerna (SI2021 s. 36). Men de två granskningarna ställde olika frågor, så en del av skillnaden kan bero på vad som frågades.

### 3. Rektorsnivån

Rektor har i huvudsak mandat i uppföljningen på skolenheten i båda perioderna (M 2). Initiativet går från 1 till 2: 2013/14 saknas dialog hos flera huvudmän och generella satsningar beslutas trots rektorernas analyser (SI2015 s. 25–27). 2020/21 identifieras uppgifter ofta i verksamheten och förs uppåt (SI2021 s. 33).

**Auktoritetsdjup för uppföljning:** 2013/14 når ingen nivå tröskeln (rektor har 2 av 4 kriterier). 2020/21 är auktoritetsdjupet rektorsnivån (3 av 4). Med den lägre tröskeln, 2 av 4, är det rektorsnivån i båda perioderna.

### 4. Fördelningen mellan skolor 2013/14

Huvudmannen beslutar om en fördelningsnyckel, ofta med strukturtillägg (M 2), men följer generellt inte upp om fördelningen påverkar resultaten (A 0) (SI2015 s. 27–28). Vilken nivå inom huvudmannen som beslutar går inte att avgöra, så koderna gäller både nämnd och förvaltning. 2020/21 finns nästan inget om fördelningen mellan skolor.

### 5. 1990-talet

Mer än varannan kommun nämnde kompensatorisk resursfördelning i sin skolplan under 1990-talet och var tredje efter 2000, men sällan konkret (IFAU2014 avsnitt 8.2.3). Planerna anger sällan konkreta åtgärder (avsnitt 8.3). I utfallen är fördelningen inom kommuner kompensatorisk främst för de 20 procent svagaste skolorna (avsnitt 9.5.3–9.5.4). Utfall visar inte vem som beslutade, så den koden får högst 1.

### 6. Eleverna

Lagen ger eleverna rätt att väcka frågor genom forum för samråd (formell In 2), men inget beslutsmandat (formell M 0). Faktiskt är alla elevpositioner X. I SI2015 förekommer elever som svarande i enkäter (s. 18), inte som deltagare i uppföljningen. I SI2021 nämns de inte som aktörer alls. För [H23](/evidens/syntes/matris/) är det en tystnad i materialet, inte ett belägg för att eleverna saknar inflytande.

---

## Flaggor

**Nästlad centralisering (H4):** ingen signatur i någon period. Det är inte ett resultat mot H4. Flaggan kräver formellt mandat på den lägre nivån och faktiskt mandat ovanför. Förvaltningens formella mandat är X i alla perioder, eftersom delegeringsordningar saknas i underlaget. Fördelningen inom skolenheten, där H4 borde synas, är nästan okodad.

Två iakttagelser i SI2021 pekar mot ett H4-liknande mönster tidigare, men är inte kodade eftersom de är tillbakablickande eller enstaka. Politiker i flera kommuner säger att de tidigare "tassat i" frågor som är rektors ansvar (s. 13). Hos några huvudmän har rektors beslutsrätt ändrats utan att rektor fått veta varför (s. 29).

**Lämnat ansvar:** flaggan sätts två gånger 2020/21, båda gångerna i varianten *utan stöd*.

| Par | Vad koderna visar |
|---|---|
| Nämnd → förvaltning (B5) | Nämnden har formellt ansvar men faktiskt 1; skolchefen tar initiativet (In 2) |
| Förvaltning → rektor (B5) | Skolchefen har formellt ansvar 1 och faktiskt 1; rektor tar initiativet (In 2); rektors resurser och kapacitet är 1 |

Granskningen beskriver samma förhållanden som tillitsbaserad styrning med kontinuerlig dialog, där uppgifter identifieras nedifrån (SI2021 s. 33–35). Den visar också otydliga förväntningar hos 13 av 33 huvudmän (s. 27) och politiker som i vissa fall beskriver sig som mycket beroende av skolchefen (s. 36). **Flaggan skiljer inte på att ansvar lämnas och att det anförtros.** Den markerar var man ska titta närmare, men kan inte avgöra vilket det är.

**Ett fel i flaggans beräkning upptäcktes.** För fördelningen mellan skolor 2013/14 slog flaggan till mellan nämnd och förvaltning, men de två nivåerna har samma koder eftersom källan inte skiljer dem åt. Flaggan räknas inte.

En kommun i SI2021 anger subsidiaritetsprincipen som bärande princip för sin styrning: beslut ska fattas på den lägsta ändamålsenliga nivån (s. 34).

---

## Vad materialet inte kan säga

- **Det finns ingen T0.** Inget material gäller 2025–2027, så utgångsläget före reformerna 2028 saknas fortfarande.
- **Perioderna är svåra att jämföra.** Granskningarna har olika urval och frågor. En skillnad mellan perioderna kan bero på vad som frågades, inte på vad som ändrades.
- **Andrahandsanalys ärver granskningarnas gränser.** Det granskningarna inte frågade om blir X.
- **En kodare.** Dubbelkodning av 29 positioner (20 procent, stratifierat) återstår.

---

## Kandidater till version 0.4

Protokollet är fryst. Följande ändringar tillämpas därför inte i den här kodningen, utan prövas inför nästa version.

1. **Flaggor beräknas inte mellan positioner som inte är nivåbestämda** i förhållande till varandra.
2. **Flaggan för lämnat ansvar** behöver belägg om stöd för att kunna tolkas. Villkoret jämför den lägre nivåns initiativ eller ansvar med den högre nivåns faktiska ansvar; det bör stå uttryckligen.
3. **Processinriktade granskningar** passar dåligt till beslutstyper. Antingen behövs en kategori för delegering i allmänhet, eller så får låg täckning accepteras.
4. **Avsiktliga urval**, som SV2018, behöver en egen kedjetyp eller en uttrycklig regel om att de inte kodas.

---

## Nästa steg

1. **Dubbelkodning** av 29 positioner med ChatGPT och DeepSeek, utifrån rapporternas fulltext. Underlaget finns i filen `mandatkedjan-tillampning-1-dubbelkodning.md`.
2. **Huvudmannakedjor från kommunernas egna dokument.** Delegeringsordningar och resursfördelningsmodeller är offentliga. Några kommuner skulle ge de formella koderna för förvaltningen och göra H4 möjlig att pröva.
3. **Material för T0**, till exempel nyare granskningar eller Skolinspektionens beslut per huvudman.

---

*Första tillämpningen, december 2026. Protokollversion 0.3.*
