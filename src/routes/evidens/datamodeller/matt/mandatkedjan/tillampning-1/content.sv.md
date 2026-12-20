# Mandatkedjan: första tillämpningen

## Kommunala huvudmän i grundskolan, 1991–2021

**Status: kodad enligt version 0.3 och omkodad enligt [version 0.4](/evidens/datamodeller/matt/mandatkedjan/), dubbelkodad i båda omgångarna.** Resultaten enligt version 0.4 gäller och redovisas först. Samstämmigheten ligger över tröskeln för formella koder och vid tröskeln för faktiska.

---

## Omkodning och dubbelkodning enligt version 0.4

Hela tillämpningen kodades om enligt [version 0.4](/evidens/datamodeller/matt/mandatkedjan/). Därefter kodades 52 positioner blint av DeepSeek: de 29 från förra omgången och 23 nya. Underlaget var rapporternas egen text, uppdelad i tre paket, ett per källa. I två paket kunde DeepSeek bara läsa de första 83 procenten av filen. Det som föll bort var de sista sidorna: i SI2021 från ungefär s. 35, i SI2015 från ungefär s. 37. Ingen av oenigheterna gäller positioner som bygger på de sidorna.

| | Lika | Alfa, X som kategori | Alfa, X som saknat värde |
|---|---|---|---|
| Faktiska koder, alla 52 | 42 | 0,62 | 0,67 |
| Faktiska koder, utan 1990-talet (46) | 40 | 0,73 | 0,67 |
| Faktiska koder, samma 29 som förra omgången | 24 | 0,65 | 0,67 |
| Faktiska koder, 23 nya | 18 | 0,54 | ej beräkningsbar |
| Formella koder, alla 52 | 43 | 0,75 | 0,90 |

Jämfört med version 0.3 (0,45 för faktiska och 0,22 för formella koder) har samstämmigheten stigit tydligt. För formella koder ligger den över tröskeln 0,67. För faktiska koder ligger den vid tröskeln: över den utan 1990-talet, strax under med det. Protokollet frystes som version 0.4 efter tre förtydliganden.

### Jämkning

De tio oenigheterna om faktiska koder gicks igenom. I sex av dem hade DeepSeek bättre stöd i reglerna, och Claudes kod ändrades:

- "Många" huvudmän ger enligt gränsen högst 1. Det gäller fördelningsmodellen 2013/14.
- Skolplanernas innehåll är ett lokalt styrdokument, och faktisk kod får inte sättas från ett sådant ensamt. Det gäller tre positioner för 1990-talet.
- Majoriteten i SI2021 s. 17 gäller delegerade uppgifter i allmänhet, inte uppföljning. Det gäller rektors mandat 2020/21.
- Budgetkraven i SI2015 s. 34 gäller inte fördelningen inom enheten.

I tre fall behölls Claudes kod. Att gränsen mellan politik och profession har tydliggjorts (SI2021 s. 6, 13–14) visar inte att rektor faktiskt beslutar om fördelningen inom enheten. Att två tredjedelar har tydliga krav på återrapportering (s. 22) gäller rapporteringen till den som delegerat, inte till nämnden. Kontrollen av delegerade uppgifter (s. 28, 31) gäller inte rektors fördelning inom enheten, som rektor har enligt lag och inte genom delegering.

Av de nio formella oenigheterna ledde tre till förtydliganden i protokollet, och elevernas formella initiativ sänktes från 2 till 1. I övriga fall följde DeepSeek inte en regel, till exempel att frågor om kvalitet inte får delegeras.

### Vad jämkningen lämnar

Efter jämkningen finns en enda faktisk tvåa kvar bland 43 satta faktiska koder: att de flesta skolchefer är väl insatta 2020/21 (SI2021 s. 6). Resten är ettor, utom tre nollor.

**Skalan har nästan kollapsat igen, men av ett annat skäl än i piloten.** Granskningarna säger sällan att något gäller mer än hälften av huvudmännen. De är gjorda för att hitta utvecklingsområden och redovisar därför oftast andelar som "flera" eller "en tredjedel". Med en sträng gräns blir nästan allt "delvis". Samstämmigheten blir högre, men protokollet skiljer mindre mellan nivåer och perioder.

| Täckning enligt version 0.4 | Formellt | Faktiskt |
|---|---|---|
| 1991–2006 | 12 av 24 | 2 av 24 |
| 2013/14 | 40 av 60 | 25 av 60 |
| 2020/21 | 41 av 60 | 16 av 60 |

**Vad som håller:**
- Nämnden får "delvis" på allt i uppföljningen i båda perioderna, med gap 1 mot det formella på mandat, information, initiativ och ansvar. Båda kodarna är eniga.
- Förvaltningen deltar i praktiken (1) i uppföljningsbeslut som formellt inte får delegeras (0), i båda perioderna. Det kan vara beredning snarare än beslut.
- Huvudmännen följer 2013/14 inte upp om fördelningen mellan skolor påverkar resultaten (A 0). Båda kodarna är eniga.

**Vad som inte håller:**
- Förskjutningen i förvaltningens roll. Förvaltningen får 1 på mandat och initiativ i båda perioderna; det som återstår är att informationen samlas där 2020/21 (I 2).
- Auktoritetsdjupet. Ingen nivå når tröskeln i någon period.
- Flaggorna för lämnat ansvar 2020/21. De försvinner. Ingen flagga sätts i någon period.

### Slutsats om metoden

Andrahandsanalys av Skolinspektionens tematiska granskningar ger en grov profil som går att koda samstämmigt, men som nästan bara skiljer mellan "delvis" och "okänt". Den kan inte pröva H4. Det konsekventa gapet på nämndnivån är förenligt med C2, men bygger på andrahandsmaterial och ändrar inte konfidensen. För att se var mandat faktiskt ligger behövs huvudmannakedjor från kommunernas egna dokument.

Alla koder enligt version 0.4 finns i `mandatkedjan-tillampning-1-v04.csv`, och jämförelsen mellan kodarna i `mandatkedjan-tillampning-1-v04-dubbelkodning.csv`.

---

*Avsnitten nedan redovisar den ursprungliga kodningen enligt version 0.3 och dess dubbelkodning. De står kvar för spårbarhet.*

## Kort sagt (version 0.3)

- **Materialet räcker bara för uppföljning (B5).** Av alla faktiska koder är mer än hälften X i varje period, vilket är protokollets egen varningssignal. Uppföljning och åtgärder på nivåerna N2–N4 är undantaget: där är 14 av 18 respektive 15 av 18 koder satta.
- **Den politiska nivån får "delvis" på allt.** I båda perioderna får nämnden kod 1 på alla fem kodade dimensioner i uppföljningen, medan lagen ger den kod 2 på fyra av dem.
- **Förvaltningens roll förskjuts.** 2013/14 fattar förvaltningen beslut om insatser men följer nationella signaler. 2020/21 sätter skolchefen dagordningen och föreslår ofta själv vad som ska delegeras till hen.
- **H4 går inte att pröva med det här materialet.** Fördelningen inom skolenheten, där nästlad centralisering borde synas, är nästan helt okodad, och delegeringsordningar saknas.
- **Flaggan för lämnat ansvar slår till två gånger 2020/21**, men skiljer inte mellan att ansvar lämnas och att det anförtros.
- **Dubbelkodningen gav för låg samstämmighet**: 20 av 29 faktiska koder lika, men alfa 0,45. Oenigheten gäller främst mandat och initiativ, och två av mönstren ovan vilar delvis på omstridda koder.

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

**Auktoritetsdjup för uppföljning:** 2013/14 når ingen nivå tröskeln (rektor har 2 av 4 kriterier). 2020/21 är auktoritetsdjupet rektorsnivån (3 av 4). Med den lägre tröskeln, 2 av 4, är det rektorsnivån i båda perioderna. **Resultatet för 2020/21 hänger på en omstridd kod:** den andra kodaren satte rektors initiativ till 1, och då når ingen nivå tröskeln i någon period.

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

## Dubbelkodning

29 positioner (20 procent, stratifierade över perioder, nivåer och dimensioner) kodades blint av Gemini utifrån rapporternas fulltext. DeepSeek klarade inte filmängden. Gemini såg inte Claudes koder. Det är en kontroll av konsekvens mellan två språkmodeller, inte en oberoende validering.

| | Lika | Enighet om X | Alfa, X som kategori | Alfa, X som saknat värde |
|---|---|---|---|---|
| Faktiska koder | 20 av 29 | 26 av 29 | 0,45 | 0,32 |
| Formella koder | 13 av 29 | 23 av 29 | 0,22 | 0,23 |

Båda ligger under tröskeln 0,67. Enligt protokollet ska kodboken då skrivas om för de dimensioner där oenigheten ligger.

**Var oenigheten ligger:**

| Dimension | Faktiska koder lika | Formella koder lika |
|---|---|---|
| M Mandat | 5 av 10 | 5 av 10 |
| In Initiativ | 3 av 6 | 1 av 6 |
| I Information | 4 av 5 | 2 av 5 |
| A Ansvar | 6 av 6 | 3 av 6 |
| R, K | 2 av 2 | 2 av 2 |

**Tre orsaker:**

1. **Var gränsen för "i huvudsak" går.** Claude satte faktisk kod 2 oftare än Gemini, särskilt för mandat. Gemini satte 2 en enda gång. I minst ett fall har Gemini bättre stöd: att uppgifter förs uppåt från rektorerna gäller "flera" huvudmän (SI2021 s. 33), inte den typiska huvudmannen, och regel 1 talar då för kod 1.
2. **Hur allmänna lagkrav ska kodas formellt.** Claude läste huvudmannens allmänna ansvar tillsammans med kommunallagens förbud mot att delegera frågor om kvalitet som kod 2 för nämnden. Gemini satte 1. Kodboken säger inte vilket som gäller.
3. **Regler som inte följdes.** Gemini använde inte regeln att formellt initiativ följer formellt mandat, och angav aldrig "ej bestämd" nivå. En del av oenigheten om initiativ beror alltså på regelföljsamhet, inte bara på kodboken.

**Vad det betyder för mönstren ovan:** att nämnden får "delvis" i uppföljningen håller, eftersom båda kodarna är eniga om de faktiska koderna där. Att skolchefen tar initiativet 2020/21 håller också; båda satte 2. Däremot vilar auktoritetsdjupet för 2020/21, och delvis förskjutningen i förvaltningens mandat, på koder som den andra kodaren inte delade.

## Vad materialet inte kan säga

- **Det finns ingen T0.** Inget material gäller 2025–2027, så utgångsläget före reformerna 2028 saknas fortfarande.
- **Perioderna är svåra att jämföra.** Granskningarna har olika urval och frågor. En skillnad mellan perioderna kan bero på vad som frågades, inte på vad som ändrades.
- **Andrahandsanalys ärver granskningarnas gränser.** Det granskningarna inte frågade om blir X.
- **Samstämmigheten är för låg.** Kodboken behöver skrivas om innan resultaten kan prövas mot hypoteserna.

---

## Kandidater till version 0.4

Version 0.3 är fryst, så ändringarna tillämpas inte i den här kodningen. De är, efter extern granskning och med några tillägg, införda i [utkastet till version 0.4](/evidens/datamodeller/matt/mandatkedjan/). Där avgjordes också två av frågorna: processinriktade granskningar får låg täckning som redovisas per källa, och avsiktliga urval kodas inte.

1. **Flaggor beräknas inte mellan positioner som inte är nivåbestämda** i förhållande till varandra.
2. **Flaggan för lämnat ansvar** behöver belägg om stöd för att kunna tolkas. Villkoret jämför den lägre nivåns initiativ eller ansvar med den högre nivåns faktiska ansvar; det bör stå uttryckligen.
3. **Processinriktade granskningar** passar dåligt till beslutstyper. Antingen behövs en kategori för delegering i allmänhet, eller så får låg täckning accepteras.
4. **Avsiktliga urval**, som SV2018, behöver en egen kedjetyp eller en uttrycklig regel om att de inte kodas.
5. **Gränsen för faktisk kod 2 i typkedjor** behöver ankare som knyter den till andelen huvudmän: "de flesta" eller fler ger 2, "flera" eller "en del" ger högst 1.
6. **Formell kodning av allmänna lagkrav** behöver en regel: när lagen ger huvudmannen en uppgift och kommunallagen förbjuder delegering, vilken kod får nämnden?
7. **Underlaget till dubbelkodning** bör innehålla en kontrollista per rad för reglerna om initiativ och nivåbestämning.

---

## Nästa steg

1. **Huvudmannakedjor från kommunernas egna dokument.** Delegeringsordningar och resursfördelningsmodeller är offentliga. Några kommuner skulle ge de formella koderna för förvaltningen och göra H4 möjlig att pröva.
2. **Material för T0**, till exempel nyare granskningar eller Skolinspektionens beslut per huvudman.

---

*Första tillämpningen, december 2026. Kodad enligt protokollversion 0.3 och omkodad enligt version 0.4.*
