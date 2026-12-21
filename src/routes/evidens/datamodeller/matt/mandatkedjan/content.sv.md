# Mandatkedjan

## Protokoll och kodbok för att kartlägga mandat i flera led

**Status: version 0.5, fryst 21 december 2026.** Version 0.3 användes i [metodpiloten](/evidens/datamodeller/matt/mandatkedjan/pilot/) och i [den första tillämpningen](/evidens/datamodeller/matt/mandatkedjan/tillampning-1/). Version 0.4 användes när den första tillämpningen kodades om och i [huvudmannakedjorna](/evidens/datamodeller/matt/mandatkedjan/huvudmannakedjor/). Version 0.5 bygger på huvudmannakedjorna, fem dubbelkodningar och extern granskning. Kodboken nedan är skriven för version 0.4; avsnittet *Version 0.5: ändringar mot version 0.4* gäller före den där de skiljer sig. Version 0.6 prövades i december 2026 men frystes inte; den beskrivs längre ned. Ett fryst protokoll får inte ändras under en pågående kodning. Ändringar görs i en ny version, och varje kodning anger vilken version den följde.

---

## Varför ett protokoll

Samma lucka återkommer i projektet. Hypotesen om nästlad centralisering (**H4**) begränsas av att mandat under kommunnivå inte är kartlagt. Syntespåståendet att formell decentralisering inte räcker som mått på subsidiaritet (**C2**) vilar på samma kartläggning, och det är också [skolfallets](/evidens/fall/sverige/skoldecentralisering/) första nästa steg. Den högst prioriterade evidensluckan, ett direkt mått på beslutsnärhet, kräver i praktiken samma verktyg.

Projektet har redan fyra ramar som rör samma sak: måttet [auktoritetsdjup](/evidens/datamodeller/matt/auktoritetsdjup/), måttet [beslutsnärhet](/evidens/datamodeller/matt/beslutsnarhet/), det rekursiva testet i skolfallet och decentraliseringskontrollerna i [evidensstandarden](/evidens/sa-vet-vi/evidensstandarder/). Mandatkedjan slår ihop dem till *en* kodning. Auktoritetsdjup och beslutsnärhet blir beräkningar från samma kodning, inte egna instrument.

Protokollet ger en **profil**, inte ett index. Det finns ingen sammanvägd poäng, i linje med projektets varning mot ett förhastat subsidiaritetsindex. En profil säger heller inget om utfall eller välfärd. **Resultaten får inte användas för att ändra konfidensen för H4 eller C2 förrän den första kodningen är publicerad och samstämmigheten mellan kodare är redovisad.**

---

## Grundbegrepp

- **Kedja:** den ordnade följden av nivåer som ett beslut kan fattas på, från den högsta som formellt har ansvar till den lägsta som berörs.
- **Kedjetyp:** antingen en *typkedja*, som beskriver ett mönster bland flera huvudmän i en nationell granskning, eller en *huvudmannakedja*, som beskriver en enskild kommun eller enskild huvudman. De två kedjetyperna analyseras och redovisas alltid var för sig och slås aldrig ihop.
- **Funktion:** den verksamhet som kartläggs, till exempel grundskolans resursfördelning.
- **Beslutstyp:** ett avgränsat slags beslut inom funktionen. Mandat kartläggs per beslutstyp, eftersom samma nivå kan ha stort utrymme i ett beslut och inget i ett annat.
- **Formellt:** vad lag, förordning och lokala styrdokument säger.
- **Faktiskt:** vad som går att belägga om hur det fungerar i praktiken.
- **Period och tidsfönster:** *perioden* är den faktiska tid läget gäller, till exempel 2017/18. *Tidsfönstret* anger om perioden hör till något av projektets jämförelsefönster (T-1, T0, T1) eller ligger utanför. Dokument daterade före en reform beskriver läget före, även om de läses senare.
- **Berörda:** de vars villkor beslutstypen direkt påverkar. För resursfördelning i grundskolan är det eleverna och, för B3 och B4, lärarna.

**Analysenheten.** En *position* är en kombination av kedja, kedjetyp, period, beslutstyp, nivå och dimension. Varje position har två *koder*: en formell och en faktisk. I kodningsmallen står de på samma rad. Samstämmighet, täckningsgrad och resultat beräknas och redovisas alltid separat för formella och faktiska koder.

---

## Kedjan för skolan

| Nivå | Kommunal huvudman | Enskild huvudman |
|---|---|---|
| N1 Stat | Riksdag, regering, Skolverket, Skolinspektionen | Samma |
| N2 Huvudmannens politiska nivå | Kommunfullmäktige, ansvarig nämnd | Styrelse |
| N3 Huvudmannens förvaltning | Skolchef och förvaltning | Skolchef eller motsvarande |
| N4 Skolenhet | Rektor | Rektor |
| N5 Undervisning | Lärare och arbetslag | Lärare och arbetslag |
| N6 Elever | Elevernas *kollektiva* inflytande: elevråd, klassråd, elevbudget | Samma |

**Regel för N6.** N6 kodas alltid för B4 och B5, eftersom skollagens krav på elevinflytande gäller utbildningen och dess uppföljning. För B1–B3 kodas N6 bara när underlaget visar att elever deltar, till exempel genom en elevbudget. N6 avser kollektiva former för inflytande. Enskilda elevers val, som val av kurs, räknas inte som mandat i styrningen och kodas inte. Det som lärare beslutar om eleverna kodas på N5, även när eleverna tillfrågas. N6 gör det möjligt att belysa [H23](/evidens/syntes/matris/) systematiskt.

**Hur nivåer räknas.** "En nivå ovanför" betyder närmast högre nivå i kedjan, N1 är högst och N6 lägst. "Lägsta kodade nivå" är den lägsta nivå i kedjan där den faktiska koden för dimensionen inte är X.

---

## Beslutstyper för den första funktionen

Den första funktionen är **grundskolans resursfördelning**. Den dokumenteras offentligt, knyter an till skolfallet och berörs direkt av förslagen om en vägledande norm för skolans finansiering.

| Kod | Beslutstyp | Vad som beslutas |
|---|---|---|
| B1 | Budgetram | Den totala summan för grundskolan |
| B2 | Fördelning mellan skolenheter | Fördelningsmodellen, inklusive viktning efter elevernas behov |
| B3 | Fördelning inom skolenheten | Tjänster, grupper och särskilt stöd |
| B4 | Undervisningens organisation | Arbetssätt och organisation som inte innebär omfördelning av resurser |
| B5 | Uppföljning och åtgärder | Själva uppföljningen, och beslut om åtgärder som inte är omfördelningar |

**Regel när ett beslut passar flera beslutstyper.** Ett beslut klassas efter *vad* som beslutas, inte efter *varför*. Om en åtgärd efter uppföljning består i att flytta pengar eller personal kodas den som B2 eller B3, med noteringen "utlöst av uppföljning". B5 används för uppföljningen själv och för åtgärder som inte är omfördelningar, till exempel krav på en åtgärdsplan. B4 används bara när beslutet inte flyttar resurser. Vid tveksamhet väljs den beslutstyp som ligger tidigast i listan, och valet noteras.

---

## De sex dimensionerna

Dimensionerna är det rekursiva testet från skolfallet: flyttade auktoriteten, informationen, resurserna, kapaciteten och initiativet, och går ansvaret att följa?

| Dimension | Fråga på varje nivå |
|---|---|
| **M** Mandat | Har nivån rätt att fatta beslutet, och fattas det faktiskt här? |
| **I** Information | Har nivån den information beslutet kräver, och används den? |
| **R** Resurser | Kontrollerar nivån de medel, den tid och det stöd som behövs för att genomföra och följa upp beslutet? |
| **K** Kapacitet | Har nivån kompetens, tid och analysförmåga att använda sitt mandat? |
| **In** Initiativ | Kan nivån själv väcka frågan, och gör den det? |
| **A** Ansvar | Kan utfallet spåras till nivån, och följs det upp med verkan? |

---

## Kodbok

Varje kod sätts på en tregradig skala.

| Kod | Betydelse |
|---|---|
| **2** | I huvudsak: dimensionen finns på nivån för den här beslutstypen |
| **1** | Delvis: dimensionen finns men är begränsad, villkorad eller ojämn |
| **0** | Saknas: belagt att dimensionen inte finns på nivån |
| **X** | Otillräckligt underlag |

**X är inte 0.** Det här är protokollets viktigaste regel. Att något inte syns i underlaget betyder inte att det saknas. En kod får bara vara 0 när det finns belägg för frånvaron, till exempel ett styrdokument som uttryckligen förlägger beslutet till en annan nivå, eller en granskning som konstaterar att funktionen saknas.

**X har ingen säkerhet.** Fältet för säkerhet lämnas tomt när koden är X.

**Typkedjor kodar den typiska huvudmannen.** I en typkedja avser koden mönstret hos den typiska huvudmannen bland de granskade (medianen). Om granskningen anger hur många huvudmän mönstret gäller förs andelen in i fältet *spridning*, till exempel 18/30. Spridning avser alltid andelen huvudmän, inte andelen rektorer, skolor eller politiker. Enstaka exempel som avviker höjer eller sänker inte koden; de förs in i noteringen. Kod 1 betyder alltså *delvis hos den typiska huvudmannen*, aldrig *fullt ut hos hälften*.

**Gränsen för kod 2 i typkedjor.** Koden knyts till hur stor andel av huvudmännen mönstret gäller:
- **2** kräver att mönstret gäller mer än hälften av de granskade huvudmännen, eller att källan säger "de flesta", "flertalet", "en majoritet" eller "så gott som samtliga".
- **1** gäller när mönstret gäller hälften eller färre, eller när källan säger "flera", "en del", "vissa", "några" eller "hälften".
- **0** kräver belägg för att mönstret saknas hos den typiska huvudmannen, till exempel "generellt inte".
- Ord som "ofta" eller "vanligt" utan en andel ger högst 1, om inte källan på annat ställe visar att mönstret gäller mer än hälften.

Tröskeln gäller hur vanligt mönstret är. Kod 2 kräver dessutom att dimensionen är i huvudsak närvarande hos de huvudmän mönstret gäller. **Spridning är obligatoriskt** när källan anger en andel, och tröskeln tillämpas på den.

**När källan inte skiljer nämnd från förvaltning.** Lag och granskningar talar ofta om "huvudmannen". Koda då på den nivå som källans exempel, intervjuer eller beskrivningar pekar mot. Går det inte att avgöra sätts samma kod på både N2 och N3, och fältet *nivåbestämning* sätts till "ej bestämd". Regeln gäller både formella och faktiska koder. Hur positioner som inte är nivåbestämda hanteras i de härledda måtten framgår under *Härledda mått*.

Exempel på när nivåbestämningen blir "ej bestämd": källan säger "huvudmannen" eller "kommunen" och exemplen pekar inte mot nämnd eller förvaltning; källan beskriver ett mönster som uttryckligen gäller både politiker och tjänstemän; en granskning beskriver ett formellt förhållande utan att ange om nämnden beslutat det eller delegerat det.

### Kriterier och ankare per dimension

Ankarna är exempel som visar var gränserna går. De är skrivna för grundskolans resursfördelning och reviderades efter piloten.

**M Mandat**

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Lag, förordning eller delegeringsordning ger nivån rätt att besluta | Rektor beslutar om fördelningen av tjänster mellan arbetslag, och besluten skiljer sig mellan skolor på ett sätt som spåras till rektors prioriteringar |
| 1 | Rätten är villkorad eller kräver godkännande ovanför | Rektor fattar beslutet, men förvaltningen anger en mall som lämnar litet utrymme |
| 0 | Styrdokument förlägger uttryckligen beslutet till annan nivå | Granskningen konstaterar att förvaltningen fattar beslutet och rektor verkställer |

**Enstaka medverkan.** När underlaget visar att beslutet fattas på en annan nivå kodas M faktiskt 0, även om enstaka exempel på medverkan nämns. Exemplen förs in i noteringen. Kod 1 kräver att nivån regelmässigt medverkar i beslutet.

**Formellt mandat för uppgifter som lagen ger huvudmannen.** Nämnden fullgör kommunens uppgifter som huvudman. Delegering flyttar uppgiften men inte nämndens rätt att besluta, eftersom delegeringen kan återkallas.
- N2 får formell M 2 när lagen ger uppgiften till huvudmannen eller kommunen.
- N3 får formell M 0 när kommunallagen förbjuder delegering av frågan, alltså när den gäller verksamhetens mål, inriktning, omfattning eller kvalitet.
- N3 får formell M 2 när en delegeringsordning (D2) ger förvaltningen rätt att besluta, och 1 när beslutet kräver godkännande ovanför.
- Annars är N3:s formella M X.

Samma regel gäller formellt ansvar (A), eftersom nämnden behåller ansvaret för beslut som fattas på delegation. Nämndens rätt att besluta vilka beslut fattade på delegation som ska anmälas till den ger formell I 2 på N2 för uppföljning (B5).

**I Information**

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Nivån har rätt till eller ska ta emot de uppgifter beslutet kräver | Nämndens beslut om fördelningsmodell hänvisar till analyser av elevernas behov per skola |
| 1 | Rätten till uppgifter är begränsad eller oklar | Uppgifterna finns men sammanställs bara för rapportering uppåt och syns inte i besluten |
| 0 | Nivån har uttryckligen inte tillgång till uppgifterna | Granskningen konstaterar att nivån saknar uppgifter om elevernas resultat |

**R Resurser**

R avser de resurser som behövs för att *genomföra och följa upp* beslutet: tid, personal för analys och administration, och stödfunktioner. För beslut som själva gäller resurser (B1–B3) är de pengar och tjänster som fördelas beslutets innehåll. De kodas under M, inte under R. Det skiljer dimensionerna åt, vilket de inte gjorde i version 0.2.

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Nivån disponerar egen budget eller egen personal för att genomföra beslutstypen | Rektor har avsatt tid och administrativt stöd för att ta fram och följa upp fördelningen inom skolan |
| 1 | Stöd ges från en annan nivå efter beslut där, eller gäller en liten del av arbetet | Fördelningen görs, men utan avsatt tid eller stöd, till exempel av rektor ensam vid sidan av andra uppgifter |
| 0 | Nivån har inga egna medel eller egen personal för beslutstypen | Granskningen konstaterar att nivån saknar tid och stöd för att genomföra beslutet |

**K Kapacitet**

Kapacitet bedöms efter om det finns en *funktion*, om den *används regelbundet* och om den *påverkar beslut*.

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Nivån ska enligt styrdokument ha funktioner för analys och uppföljning | Det finns en namngiven funktion för analys, den används varje år, och granskningen visar att analysen påverkat beslut |
| 1 | Funktionen nämns men utan krav eller resurser | Analys görs, men sporadiskt, av enskilda personer eller utan synlig påverkan på besluten |
| 0 | Ingen sådan funktion förutses | Granskningen konstaterar att nivån saknar förmåga att analysera underlaget |

**Allmänna krav på kvalitetsarbete.** Skollagens krav på systematiskt kvalitetsarbete (4 kap.) ger formell kod 1 för K på de nivåer kravet gäller, för alla beslutstyper. Kravet på huvudmannanivå gäller både N2 och N3. Formell kod 2 kräver ett styrdokument som anger en funktion eller resurser för analys som gäller beslutstypen.

**In Initiativ**

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Nivån får väcka ärenden eller föreslå förändringar | Rektorer har lyft behov som lett till ändrad fördelningsmodell |
| 1 | Möjligheten finns men är otydlig | Frågor lyfts men tas sällan upp ovanför |
| 0 | Nivån kan bara svara på uppdrag | Granskningen konstaterar att dialogen bara går uppifrån och ned |

**Formellt initiativ följer formellt mandat.** En nivå som formellt får fatta beslutet får också väcka frågan. Formell In får då samma kod som formell M, om inte ett styrdokument begränsar initiativet. För en nivå utan formellt mandat kodas formell In efter om den uttryckligen får väcka ärenden eller lämna förslag; finns inget sådant belägg blir koden X. En rätt att delta i samråd eller framföra synpunkter, utan uttrycklig rätt att väcka ärenden, ger formell In 1.

**A Ansvar**

Ansvar bedöms efter om ansvaret är *tilldelat*, om utfallet *följs upp* och om uppföljningen *leder till något*.

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Ansvaret för utfallet är tydligt tilldelat nivån | Svaga resultat följs upp med dokumenterade åtgärder eller förändrade beslut på nivån |
| 1 | Ansvaret är tilldelat men otydligt i förhållande till andra nivåer | Uppföljning sker, men utan synliga följder, eller ansvarsfördelningen beskrivs som otydlig |
| 0 | Ansvaret ligger uttryckligen på annan nivå | Granskningen konstaterar att ingen uppföljning sker på nivån |

**Ansvar ovanför den beslutande nivån.** För en nivå ovanför den som fattar beslutet avser A ansvaret för att *följa upp* beslutet och dess utfall. Ett allmänt krav på uppföljning i lag ger formell kod 1. Formell kod 2 kräver ett styrdokument som ålägger nivån att följa upp just den beslutstypen.

### Typer av belägg

| Kod | Typ | Används för |
|---|---|---|
| D1 | Lag, förordning, föreskrift | Formellt |
| D2 | Lokalt styrdokument: delegeringsordning, reglemente, resursfördelningsmodell | Formellt |
| D3 | Protokoll, beslut, budgetdokument | Faktiskt, med villkor i regel 2 |
| D4 | Granskning eller utvärdering med intervjuer eller dokumentstudier, till exempel Skolinspektionens kvalitetsgranskningar | Faktiskt |
| D5 | Statistik | Faktiskt |
| D6 | Enkät, till exempel Skolenkäten eller Skolverkets lärarpanel | Faktiskt |

---

## Regler för belägg

1. **Formellt kodas från D1 och D2.** Faktiskt får inte kodas från enbart D1 eller D2.
2. **Faktisk kod 2 kräver något av tre slags belägg.** Kodens styrka och säkerheten bedöms var för sig.
   - Ett D3-belägg som visar *utövande*: inte bara att ett beslut är fattat, utan genomförande, användning eller uppföljning, till exempel en budget som visar att medel faktiskt omfördelats. Säkerheten kan bli Hög.
   - Ett D4-belägg som bygger på granskarens egna intervjuer eller dokumentstudier på den kodade nivån och beskriver dimensionen som i huvudsak närvarande. Säkerheten blir högst Medel.
   - Två oberoende belägg av typ D4 till D6. Säkerheten kan bli Hög.
3. **Oberoende belägg.** Två belägg är oberoende bara om de inte bygger på samma datainsamling. En granskning som hämtar sina uppgifter från Skolenkäten är inte oberoende av Skolenkäten.
4. **Ett enskilt intervjuuttalande** återgivet i en granskning ger högst säkerhet Låg.
5. **Variation som belägg för handlingsutrymme.** Att beslut skiljer sig mellan jämförbara enheter räknas som belägg för faktiskt mandat bara om skillnaden går att spåra till ett beslut på den nivån, och inte till exempelvis elevsammansättning. Utan en sådan koppling kodas högst 1, med en notering.
6. **Kedjetypen styr tolkningen.** När en nationell granskning beskriver ett mönster bland granskade huvudmän kodas det i en typkedja. Huvudmannakedjor kodas bara från underlag som gäller den enskilda huvudmannen, till exempel Skolinspektionens beslut per huvudman eller lokala dokument. Att en huvudman nämns som exempel i en tematisk granskning räcker inte.
7. **Kodning sker blint mot utfall.** Den som kodar tittar inte på skolornas eller kommunens resultat under kodningen.
8. **Fulltext krävs.** Skarp kodning görs från källornas fulltext, inte från sammanfattningar, och varje belägg anges med sida.
9. **Avsiktliga urval kodas inte.** En källa vars huvudmän valts ut för att de anses framgångsrika, eller som själva valt att delta, har ingen typisk huvudman och kan inte ge en typkedja. Källan förs in i källregistret med skälet till att den inte kodats.

### Säkerhet per kod

| Säkerhet | Krav |
|---|---|
| Hög | Direkt belägg av typ D1–D3 som uttryckligen gäller nivån och beslutstypen, eller minst två oberoende belägg av typ D4–D6 som pekar åt samma håll |
| Medel | Ett direkt belägg av typ D4–D6, eller flera belägg som stöder koden indirekt. Kod 2 från ett enda D4-belägg enligt regel 2 får högst denna säkerhet |
| Låg | Ett enskilt intervjuuttalande, ett indirekt belägg, eller belägg som pekar åt olika håll |

---

## Härledda mått

Måtten och deras trösklar bestäms här, före kodningen. Inget av dem slås ihop till en enda poäng.

**Gapet mellan formellt och faktiskt.** Formell kod minus faktisk kod, per position. Ett positivt gap betyder att mer är tilldelat än vad som går att belägga i praktiken. Positioner där någon av koderna är X får inget gap.

**[Auktoritetsdjup](/evidens/datamodeller/matt/auktoritetsdjup/).** Måttets fyra kriterier motsvarar fyra koder: juridisk befogenhet (M formellt), utövat handlingsutrymme (M faktiskt), kontroll över resurser (R faktiskt) och initiativ (In faktiskt). **Huvudtröskel:** auktoritetsdjupet är den lägsta nivån där minst tre av de fyra har kod 2. **Känslighet:** resultatet redovisas också med trösklarna två av fyra och fyra av fyra. Om en nivå har X i någon av de fyra, eller inte är nivåbestämd, redovisas auktoritetsdjupet som ett intervall.

**[Beslutsnärhet](/evidens/datamodeller/matt/beslutsnarhet/).** *Representationsdjupet* är antalet nivåer mellan de berörda och den lägsta nivå där M faktiskt har kod 2. *Handlingsutrymmet där beslutet möter de berörda* är M faktiskt på den lägsta kodade nivån. Responsfördröjning går sällan att koda från dokument och lämnas som X tills annat underlag finns.

**Samstämmighet mellan dimensionerna.** För varje nivå: på hur många av de sex dimensionerna har den faktiska koden 2, och hur många är X? Det visar om mandat, resurser, information och kapacitet följs åt, vilket är kärnan i det rekursiva testet.

**Signatur för nästlad centralisering (H4).** Flaggan sätts bara när *båda* villkoren är belagda för samma beslutstyp:
1. M formellt har minst kod 1 på en nivå, med belägg av typ D1 eller D2.
2. På närmast högre nivå har R faktiskt eller In faktiskt kod 2, medan samma dimension på den lägre nivån har kod 0 eller 1, med belägg av typ D3–D6.

Ett gap utan sådana belägg räcker inte. Flaggan är en markering att granska närmare, inte en slutsats.

**Positioner som inte är nivåbestämda.** När N2 och N3 har kodats lika med nivåbestämningen "ej bestämd" behandlas de som en sammanslagen nivå, *huvudmannen (N2–N3)*, i alla härledda mått. Auktoritetsdjup och beslutsnärhet anges då som "N2–N3". Flaggor beräknas bara mellan två positioner som båda är nivåbestämda och ligger på olika nivåer.

**Signatur för lämnat eller anförtrott ansvar, H4:s motsatta sida.** Piloten och den första tillämpningen visade mönster där initiativ och ansvar i praktiken ligger lägre än det formella ansvaret. Det kan betyda att ansvar lämnats utan stöd, men också att det anförtrotts med stöd. Flaggan sätts bara när båda villkoren är belagda för samma beslutstyp:
1. A formellt har minst kod 1 på en nivå, med belägg av typ D1 eller D2.
2. På samma nivå har A faktiskt kod 0 eller 1, och In faktiskt eller A faktiskt på närmast lägre nivå har högre kod än den högre nivåns A faktiskt, med belägg av typ D3–D6.

Varianten bestäms av R faktiskt och K faktiskt på den lägre nivån, prövat i den här ordningen:

| R och K på den lägre nivån | Variant |
|---|---|
| Någon är X | *Stöd okänt*: varianten kan inte avgöras |
| Någon är 0 | *Lämnat ansvar utan stöd* |
| Båda är 2 | *Anförtrott ansvar* |
| Övriga fall | *Lämnat ansvar med delvis stöd* |

Att stöd inte beskrivs i underlaget är inte belägg för att det saknas. Därför ger X ingen variant. Flaggan är inte belägg för H4 eller för dess motsats, och inte heller för att subsidiaritet fungerar eller inte. Den är en markering att granska närmare.

---

## Metodpilot före frysning

Syftet med piloten är att pröva och revidera kodboken, inte att dra slutsatser.

**Piloten är genomförd och dubbelkodad.** Resultat, brister och ändringar finns i [metodnotisen](/evidens/datamodeller/matt/mandatkedjan/pilot/).

- **Material:** Skolinspektionens [*Kommuners styrning av gymnasieskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2018/kommuners-styrning-av-gymnasieskolan/slutrapport---kommuners-styrning-av-gymnasieskolan---2018.pdf) (2018). Piloten görs på *annat* material än den första skarpa tillämpningen, så att kodboken inte anpassas till de dokument den sedan ska koda.
- **Avgränsning:** beslutstyperna B2 och B3, nivåerna N2–N4, en typkedja och om möjligt en namngiven huvudman. Pilotmaterialet gäller gymnasieskolan, så piloten prövar protokollet och kodboken, inte grundskolans förhållanden.
- **Kontroll före frysning:** samma tolv positioner kodades på nytt av ChatGPT och DeepSeek med version 0.3. De faktiska koderna använde då alla tre värdena, och de två kodarna var överens om 10 av 12 faktiska och 11 av 12 formella koder. Med tolv positioner är det en grov kontroll, inte en mätning av reliabilitet.

---

## Arbetsgång efter frysningen

1. **Välj kedja, kedjetyp och beslutstyper** och dokumentera valet.
2. **Frys protokollet.** Ange version och datum.
3. **Samla underlag** och registrera varje källa med ID i projektets källregister.
4. **Koda det formella först** för alla positioner, därefter det faktiska.
5. **Dubbelkoda minst 20 procent** av positionerna, stratifierat så att varje nivå och dimension finns med. Redovisa Krippendorffs alfa, som hanterar fler än två kodare och saknade värden, separat för formella och faktiska koder och per dimension. X behandlas som en egen kategori, och samstämmigheten om huruvida en kod är X redovisas för sig. En andra kodning gjord av en AI-modell är bara en kontroll av konsekvens, inte en oberoende validering, eftersom modeller kan dela samma felkällor (jfr H11). När mer än 80 procent av koderna har samma värde blir alfa missvisande, eftersom den förväntade överensstämmelsen då är hög. Redovisa då också andelen exakt överensstämmelse, och tolka inte alfa ensamt. Den andra kodaren får en kontrollista per rad: nivåbestämning, gränsen för kod 2 och spridning, enstaka medverkan, formellt mandat för uppgifter som lagen ger huvudmannen, formellt initiativ följer formellt mandat, allmänna krav på kvalitetsarbete och tom säkerhet vid X. Efter en revision av kodboken kodas både samma positioner som tidigare och ett nytt urval, så att kodboken inte anpassas till de positioner den prövats på. Den andra kodaren bör då vara en annan modell än den som visade bristerna.
6. **Publicera alla positioner**, även X, med belägg och säkerhet, och redovisa **täckningsgrad**: andelen koder som inte är X, per nivå och dimension och per källa, separat för formellt och faktiskt. Processinriktade granskningar, som granskar hur delegering går till snarare än vad som delegeras, ger förväntat låg täckning för beslutstyperna. Redovisningen per källa visar när låg täckning beror på källan och inte på kodningen.

Kodningsmallen har en rad per position:

| Fält | Innehåll |
|---|---|
| kedja | Huvudmannens namn, eller namnet på typkedjan |
| kedjetyp | typkedja, huvudmannakedja |
| period | Den faktiska tiden, till exempel 2017/18 |
| tidsfönster | T-1, T0, T1, utanför |
| beslutstyp | B1–B5 |
| nivå | N1–N6 |
| dimension | M, I, R, K, In, A |
| spridning | I typkedjor: andelen huvudmän mönstret gäller; obligatoriskt när källan anger en andel |
| nivåbestämning | bestämd, ej bestämd |
| formell_kod | 0, 1, 2, X |
| formell_belägg | Källa-ID och sida eller avsnitt |
| formell_säkerhet | Hög, Medel, Låg; tomt vid X |
| faktisk_kod | 0, 1, 2, X |
| faktisk_belägg | Källa-ID och sida eller avsnitt |
| faktisk_beläggtyp | D3–D6 |
| faktisk_säkerhet | Hög, Medel, Låg; tomt vid X |
| notering | Fritext, bland annat "utlöst av uppföljning" och val vid överlappande beslutstyper |
| kodare | Initialer eller modell |
| datum | Kodningsdatum |

---

## Tidsfönster

Perioden anges alltid som faktisk tid. Fönstren nedan används för jämförelser över tid. Underlag utanför dem kodas med tidsfönstret "utanför".

| Tidsfönster | Period | Typiskt underlag |
|---|---|---|
| T-1 | 1990-talet, efter kommunaliseringen | IFAU:s analys av kommunala skolplaner, Skolinspektionens tidiga granskningar |
| T0 | 2025–2027, före reformerna 2028 | Delegeringsordningar, resursfördelningsmodeller, Skolinspektionens beslut, Skolenkäten |
| T1 | 2029–2031, under införandet | Samma typer av underlag |

T0 kan rekonstrueras i efterhand från dokument daterade före 2028. Det som inte går att rekonstruera är hur människor upplevde läget då.

---

## Koppling till övergångsdalarna

Protokollet ger indikatorer för de [övergångsdalar](/overgang/overgangsdalen/) som [utbildningsanalysen](/system-analys/utbildning/) förutsäger för 2028–2031.

| Dal | Positioner som visar den |
|---|---|
| Kunskapsdal | I och K faktiskt på N3 och N4, jämförda mellan T0 och T1 |
| Samordningsdal | Förändringar i M och R mellan N2, N3 och N4 |
| Ansvarsdal | A formellt och faktiskt, särskilt gapet mellan dem |
| Legitimitetsdal | Kräver underlag om upplevelser; kodas X om sådant saknas |
| Röstdal | M, In och A på N6 för B4 och B5 |

---

## Första skarpa tillämpningen

Den första tillämpningen efter frysningen bygger på underlag som andra redan har samlat in. Den görs som andrahandsanalys och redovisas som sådan.

**Genomförd i december 2026 och omkodad och dubbelkodad enligt version 0.4.** Resultaten finns under [första tillämpningen](/evidens/datamodeller/matt/mandatkedjan/tillampning-1/). Skolverkets kartläggning från 2018 kodades inte, eftersom urvalet var avsiktligt.

- Skolinspektionens kvalitetsgranskningar [*Huvudmannens styrning av grundskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2015/huvudmannens-styrning/slutrapport---huvudmannens-styrning-av-grundskolan.pdf) (2015:01) och granskningen av [huvudmannens styrning genom delegering och uppföljning](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2021/huvudmannens-styrning/hm-styrning-rapport.pdf) (2021).
- Skolverkets [kartläggning av huvudmäns arbete med den lokala styrningen](https://skolverket.se/download/18.6bfaca41169863e6a65d3cb/1553967992536/pdf396) (2018).
- IFAU:s analys av kommunala skolplaner i [rapport 2014:25](https://www.ifau.se/globalassets/pdf/se/2014/r-2014-25-decentralisering-skolval-och-friskolor.pdf), för T-1.

Granskningarna ger först en typkedja. Skolinspektionen fattar också beslut per granskad huvudman, så huvudmannakedjor kan kodas i ett andra steg. De två kedjetyperna redovisas var för sig.

**Andra tillämpningen: [huvudmannakedjor](/evidens/datamodeller/matt/mandatkedjan/huvudmannakedjor/)** för Göteborg, Alingsås och Tibro 2025/26, från kommunernas egna dokument. Kodad och dubbelkodad i två omgångar i december 2026; de formella koderna når tröskeln för samstämmighet, de faktiska inte.

---

## Version 0.5: ändringar mot version 0.4

**Status: fryst 21 december 2026.** Ändringarna bygger på [huvudmannakedjorna](/evidens/datamodeller/matt/mandatkedjan/huvudmannakedjor/), deras dubbelkodningar och en extern granskning. Revisionen hölls avgränsad. Dimensionerna, kodskalan, huvudtröskeln för auktoritetsdjup och flaggornas explorativa status är oförändrade.

### 1. Formellt mandat efter handlingsutrymme, inte efter dokumentets form

Regeln för formellt mandat utgår från vilket självständigt handlingsutrymme ett styrdokument ger, oavsett om det kallas delegering, instruktion eller uppdrag. Annars mäter protokollet hur makten överförs, inte vad som överförs.

| Formell konstruktion | Formell M |
|---|---|
| Självständig beslutanderätt inom beslutstypen | 2 |
| Begränsad eller villkorad beslutanderätt: beslutet kräver godkännande ovanför, gäller bara en del av beslutstypen, eller får bara fattas inom ett beslut som en annan nivå redan fattat i samma sak | 1 |
| Ren verkställighet av beslut som fattas på en annan nivå | 0 |
| Uppdrag att utföra en funktion, utan att beslutanderätten framgår | X |

En uttrycklig delegering kan alltså ge 1 om den är kraftigt begränsad, och en instruktion kan ge 0, 1 eller 2.

Att ett beslut fattas inom de ekonomiska och organisatoriska ramar som huvudmannen satt gör det inte villkorat. Det gäller nästan alla beslut på lägre nivåer, och den läsningen skulle göra skalan meningslös. Rektors beslut om enhetens inre organisation har därför formell kod 2. När ett styrdokument självt klassar en punkt som delegationsbeslut eller som verkställighet följs den klassningen, om inte innehållet tydligt säger annat.

Nämnden ansvarar för förvaltningen och får formell R 2 för alla beslutstyper. Skolchefens skyldighet att informera huvudmannen om brister som inte kan åtgärdas (prop. 2017/18:182 s. 39) ger formell In 2 för B5 på N3. Fördelningen av undervisningstid mellan årskurser (9 kap. 4 § skolförordningen) klassas som B4, undervisningens organisation, eftersom den gäller alla skolor och inte flyttar resurser inom en enhet. Kommunallagens delegeringsförbud gäller fortfarande. När frågan gäller verksamhetens mål, inriktning, omfattning eller kvalitet kan N3 få högst 1, och bara om ett styrdokument ger förvaltningen beslutanderätt över åtgärder inom nämndens beslut. Samma regel gäller formellt ansvar.

**Deluppgifter inom B5.** Uppföljning, analys och beslut om åtgärder kan ligga på olika nivåer samtidigt. B5 delas inte i flera beslutstyper. Men när det påverkar koden anges i noteringen vilken deluppgift belägget gäller: uppföljning, analys eller åtgärd.

**Negativt gap.** Ett negativt gap betyder att mer utövas på nivån än styrdokumenten tilldelar. Det är inte belägg för att någon har överskridit sina befogenheter. Det kan bero på verkställighet, outtalad delegering eller ofullständiga styrdokument.

### 2. Belägg för faktiskt utövande, per dimension

D3 delas i två typer:

| Kod | Typ | Säkerhet |
|---|---|---|
| D3a | Direkta spår av verksamheten: protokoll, beslut, genomförda omfördelningar, dokumenterade åtgärder | Kan bli Hög för det dokumentet visar |
| D3b | Verksamhetens egen beskrivning av sitt arbete, till exempel i en delårsrapport | Högst Medel |

Ett nämndprotokoll är ett starkt belägg för att ett beslut har fattats, även om det inte visar vilken verkan beslutet fick.

Faktisk kod 2 kräver att belägget visar utövande enligt dimensionens eget kriterium:

| Dimension | Vad som belägger utövande |
|---|---|
| M | Dokumenterade beslut som fattats på nivån |
| I | Underlag som faktiskt används i beslut eller uppföljning |
| R | Personal, tid eller stöd som nivån förfogar över och använder för beslutstypen (se punkt 4) |
| K | En etablerad funktion för analys vars arbete påverkar beslut |
| In | Egna, dokumenterade initiativ, även om de ännu inte har lett till beslut |
| A | Uppföljning som leder till dokumenterade åtgärder |

Kodens styrka och beläggets säkerhet bedöms fortfarande var för sig. Osäkerhet ger lägre säkerhet eller X, inte automatiskt kod 1. Kod 1 betyder att dimensionen är delvis närvarande.

**Struktur är inte beslut.** Att en nivå arbetar inom en struktur som en annan nivå har bestämt belägger inte i sig vilka beslut nivån fattar. Visar underlaget bara strukturen blir koden X. Kod 1 kräver att nivån fattar beslut inom strukturen.

**Beslutstyp före dimension.** Regeln när ett beslut passar flera beslutstyper gäller också belägg: ett beslut efter uppföljning som flyttar resurser, till exempel att stänga skolor, är B2 och belägger inte M eller A i B5.

### 3. Citat och motivering

Varje faktisk kod som inte är X anges med ett ordagrant citat på högst 20 ord, sidnummer och en kort motivering som kopplar citatet till nivå, beslutstyp och dimension: belägg, tolkning, kod. Ett korrekt citat kan fortfarande användas för en felaktig slutsats, och motiveringen gör den prövbar.

### 4. Kontroll över gemensamma resurser

R får faktisk kod 2 när nivån i huvudsak självständigt förfogar över resurserna för beslutstypen, även om de är gemensamma eller personalen är anställd på en annan nivå. Avgörande är vem som bestämmer vad resurserna används till. Kan nivån bara ta emot det som en annan nivå väljer att ta fram blir koden högst 1.

Skälet är att den som styr kunskapsproduktionen kan styra beslutsutrymmet utan att formellt fatta besluten. Regeln gör det synligt i protokollet.

### 5. Tidsmässig överensstämmelse

Formella och faktiska koder får paras ihop i härledda mått (gap, flaggor, auktoritetsdjup) bara när underlagen gäller överlappande perioder. Att båda ligger i samma tidsfönster räcker inte. För varje styrdokument anges vilken version som gällde under perioden. Har dokumentet reviderats efter perioden ska den tidigare versionen användas, eller de citerade punkterna kontrolleras mot den.

### 6. Samstämmighet och särskiljningsförmåga

Ett protokoll ska både ge liknande koder hos olika kodare och skilja mellan olika institutionella förhållanden. Varje revision redovisar därför, utöver alfa per dimension, hur de faktiska koderna fördelar sig på 0, 1, 2 och X. En revision som höjer samstämmigheten genom att tvåor och nollor försvinner har inte lyckats. Är andelen faktiska tvåor och nollor tillsammans under en tiondel av de kodade positionerna ska det redovisas och prövas om skalan fortfarande skiljer mellan nivåer.

### Planerad prövning

1. Göteborgskedjan kodas om enligt version 0.5 och dubbelkodas. Samma andrakodare som i den andra omgången (ChatGPT) används, så att effekten av reglerna kan skiljas från effekten av att byta kodare. Det gick inte mellan de två första omgångarna.
2. Reglerna prövas på material som inte kodats tidigare, till exempel faktiska underlag för Alingsås eller Tibro.
3. Samstämmighet per dimension och kodernas fördelning redovisas.

### Prövning och frysning

Alla tre huvudmannakedjorna kodades om enligt utkastet, och Göteborgskedjan dubbelkodades i tre omgångar enligt det.

| | Omgång 3, ChatGPT (utkast) | Omgång 4, ChatGPT (preciserat utkast) | Omgång 5, DeepSeek (oberoende, samma regler) |
|---|---|---|---|
| Formella koder, X som kategori | 0,53 | 0,84 | 0,71 |
| Formella koder, X som saknat värde | 0,68 | 0,96 | 0,87 |
| Faktiska koder, X som kategori | 0,66 | 0,73 | 0,21 |
| Faktiska koder, X som saknat värde | 0,57 | 0,74 | 0,51 |

Mellan omgång 4 och 5 ändrades inga regler. Omgång 5 var den oberoende kontrollen som bestämdes i förväg: når den tröskeln fryses versionen, annars prövas först om oenigheten beror på kodaren eller på reglerna. (I omgång 4 kodade också Gemini, men satte X på 59 av 60 faktiska positioner och kunde inte användas för det faktiska ledet.)

**Formella koder** klarade den oberoende kontrollen. Tre kodare tillsammans ger alfa 0,75 med X som kategori.

**Faktiska koder** gjorde det inte. Prövningen av orsaken:

- *Mycket pekar mot kodaren, men det går inte att avgöra.* När DeepSeek satte X kan den ha missat belägget eller bedömt det som otillräckligt, och version 0.5 kan inte skilja de två åt. Det är huvudskälet till kodning i två steg i version 0.6. På 14 positioner satte DeepSeek X där Claude och ChatGPT oberoende av varandra satt samma kod med citat. På 10 positioner satte DeepSeek en kod där båda de andra satt X, och nio av dem strider mot utkastets regler: en bygger på ett beslut från 2023 (regel om period), tre på en struktur som förvaltningen inför (struktur är inte beslut), och fem på valet till ungdomsfullmäktige, som inte gäller uppföljningen av skolan (beslutstyp före dimension). Där båda satte en kod var de eniga i 14 av 21 fall.
- *Två oklarheter i reglerna.* DeepSeek visade två oklarheter. Den första gäller hur regeln om kommunallagens delegeringsförbud (formellt ansvar för förvaltningen 0) och regeln om ansvar ovanför den beslutande nivån (1) förhåller sig till varandra. Den andra gäller var ekonomisk uppföljning hör hemma: i ansvarsdimensionen för den beslutstyp som följs upp, eller i beslutstypen uppföljning. Utkastets exempel "krav på en åtgärdsplan" stöder DeepSeeks läsning.

Version 0.5 frysts därför som den prövades, utan nya ändringar. Oklarheterna förs till version 0.6. Det betyder att version 0.5 är prövad för formella koder. För faktiska koder är den prövad mellan två kodare men inte bekräftad av en tredje, och faktiska koder enligt version 0.5 ska läsas som en profil.

### Kandidater till version 0.6

Kandidaterna har efter extern granskning blivit version 0.6 nedan.

### Noterat för senare

Om punkt 4 visar sig fungera kan *kunskapsberoende* bli ett eget härlett mått: en nivå som formellt beslutar men är beroende av den analys en annan nivå väljer att ta fram. Det knyter an till en bredare fråga för hela Svensk Subsidiaritet: bygger gemensam kapacitet självständighet på andra nivåer, eller bygger den beroende?

---

## Version 0.6

**Status: prövad 21 december 2026, inte fryst.** Kodningen från det gemensamma registret nådde inte tröskeln, och version 0.5 gäller fortfarande. Se *Prövningens gång* nedan. Utkastet bygger på den oberoende kontrollen av version 0.5 och på en extern granskning. Det skiljer tre uppgifter som hittills har blandats ihop i kodningen: att hitta belägg, att bedöma belägg och att mäta institutionella förhållanden. Dimensionerna och kodskalan är oförändrade.

### 1. Kodning i två steg

**Steg 1, extraktion.** Varje kodare söker självständigt efter belägg i underlaget, utan att sätta koder. Varje belägg registreras med:

| Fält | Innehåll |
|---|---|
| Belägg-ID | Unik beteckning |
| Källa och sida | Spårbar hänvisning |
| Citat | Ordagrant utdrag |
| Aktör | Vem som handlar |
| Handling | Vad aktören gör |
| Period | När förhållandet gäller |
| Beslutstyp | Möjlig koppling till B1–B5 |
| Beläggstyp | D1–D6, med D3a eller D3b |
| Extraherare | Vem som hittade belägget |

Extraktionen innehåller ingen bindande tolkning av vilken kod belägget motiverar.

**Gemensamt register.** Beläggen kontrolleras mot originalkällan, dubbletter förs samman, motstridiga belägg bevaras och varje beläggs ursprung anges. Ett belägg vars relevans är omtvistad ligger kvar med en notering.

**Steg 2, kodning.** Varje kodare kodar självständigt från samma register, utan gemensamma tolkningar eller förhandsbestämda koder.

**Jämförelse.** Täckningen (vilka belägg varje kodare hittade) och samstämmigheten i kodningen redovisas var för sig. Hög samstämmighet i steg 2 visar att kodboken fungerar givet registret, inte att hela arbetsgången fungerar från dokument till profil. Båda prövas.

### 2. X med orsak

Regeln att X är det normala ersätts med: *Kodaren söker aktivt efter belägg för att dimensionen finns, är begränsad eller saknas. X används när de relevanta beläggen efter den genomgången inte räcker för att skilja mellan 0, 1 och 2. Ingen kod är ett förväntat standardvärde.*

Vid X anges en orsak i en egen kolumn:

| Orsak | Betydelse |
|---|---|
| X1 | Relevant belägg saknas i underlaget |
| X2 | Belägg finns men räcker inte för att avgöra koden |
| X3 | Motstridiga belägg går inte att förena |
| X4 | Underlaget kunde inte läsas eller granskas fullständigt |

Slutkoden är X i alla fyra fallen. Orsaken visar vad nästa insats bör vara: mer material, bättre regler eller bättre läsning.

### 3. Ansvar bedöms för sig

Regeln att formellt ansvar följer samma delegeringsregel som formellt mandat utgår. Formellt ansvar kodas efter det ansvar som uttryckligen tilldelats nivån för beslutstypen: att upptäcka, analysera, rapportera, genomföra eller följa upp. Det förutsätter inte att det yttersta juridiska ansvaret förs över. Kommunallagens delegeringsförbud gäller beslutanderätten, inte ansvaret.

| Situation | Formell M | Formell A |
|---|---|---|
| Förvaltningen saknar beslutanderätt men har ett tydligt tilldelat uppföljningsansvar | 0 | 2 |
| Förvaltningen får fatta vissa beslut och delar ansvaret med nämnden | 1 | 1 |
| Förvaltningen har omfattande beslutanderätt men ansvaret framgår inte | 2 | X |

Ett allmänt krav i lag på uppföljning ovanför den beslutande nivån ger fortfarande 1. Regeln gör det möjligt att se ansvar utan mandat och mandat utan ansvar.

### 4. Uppföljning av ett beslut och beslut om uppföljning

- Uppföljning av ett beslut inom B1–B4 belägger ansvar (A) för den beslutstypen.
- Beslut om hur uppföljningen organiseras, vilka analyser som görs eller vilka åtgärder som inte omfördelar resurser kodas under B5.
- Leder uppföljningen till en ny fördelning kodas det nya beslutet under B1–B3. Kopplingen kan samtidigt belägga ansvar för det tidigare beslutet.

Ett krav på en ekonomisk åtgärdsplan belägger alltså ansvar inom B3, och om kravet är ett eget beslut om hur uppföljningen ska ske, också mandat inom B5. Samma dokument kan belägga flera positioner, men inte automatiskt flera beslutstyper. Exemplet med åtgärdsplanen i version 0.5 utgår.

### 5. Formella resurser kräver förfogande

Regeln att nämnden får formell R 2 för alla beslutstyper eftersom den ansvarar för förvaltningen utgår. Formell R 2 kräver ett styrdokument som ger nivån förfogande över resurser för beslutstypen, till exempel egen budget eller personal för den. Ett allmänt ansvar för förvaltningen ger 1. Det är samma åtskillnad mellan ställning och kontroll som för faktiska resurser.

### 6. Noll kräver belägg, också formellt

Formell kod 0 kräver ett styrdokument eller lagrum som förlägger beslutet till en annan nivå eller utesluter nivån. Att inget dokument ger nivån beslutet ger X. Samstämmighet mellan kodare ersätter inte belägg.

### 7. Auktoritetsdjup med två gränser

Auktoritetsdjupet redovisas som *belagt djup*, där X räknas som att kriteriet inte är uppfyllt, och *möjligt djup*, där X räknas som uppfyllt. Sammanfaller de är djupet bestämt. Regeln ersätter formuleringen om intervall, som tillämpades olika.

### Prövning

| Steg | Vad som görs |
|---|---|
| 0.6-A | Utkastet preciseras och fryses inför prövningen |
| 0.6-B | Oberoende extraktion av belägg |
| 0.6-C | Gemensamt register: källkontroll och sammanslagning |
| 0.6-D | Blind kodning från registret |
| 0.6-E | Jämförelse av täckning, samstämmighet och kodernas fördelning |
| 0.6-F | Hela arbetsgången på material som inte kodats tidigare |
| 0.6-G | Beslut om frysning |

Göteborgsmaterialet har använts i fem omgångar och har blivit utvecklingsmaterial för protokollet. Prövningen görs därför på nytt material: Tibros huvudmannakedja för kalenderåret 2025. Tibros formella koder finns, men de faktiska har aldrig satts. Steg B–F görs på samma material, så att både registret och hela arbetsgången prövas.

**Bestämt i förväg.** Version 0.6 fryses om kodningen från det gemensamma registret når alfa 0,67 med X som kategori för både formella och faktiska koder, med minst två andrakodare. Når kodningen från registret tröskeln men inte hela arbetsgången, ligger problemet i sökandet, och extraktionsinstruktionen förbättras. Når inte heller kodningen från registret tröskeln, ligger problemet i reglerna. Kodernas fördelning redovisas enligt punkt 6 i version 0.5.

### Prövningens gång

**0.6-A, frysning för prövning.** De sju punkterna har skrivits in som regler i kodningspaketet. Delegeringsförbudet gäller bara mandat (F3). Noll kräver belägg (F8). Ansvar bedöms för sig (F9). Formella resurser kräver förfogande (F10). Regeln om uppföljning är omskriven (A4c), och X anges med orsak (A8). För Tibro tillkommer en regel om dokumentversioner. Delegationsordningen som gällde 2025 saknas, så punkter i 2026 års version ger formell kod med säkerhet högst Medel, om de inte också finns i beslutet från 2024.

**0.6-B, extraktion.** Fyra extraherare letade självständigt efter belägg i samma underlag: sex dokument om Tibros grundskola, med 70 sidor. Claudes register frystes med kontrollsumma innan de andras lästes.

| | Claude | ChatGPT | DeepSeek | Gemini |
|---|---|---|---|---|
| Rader | 91 | 527 | 140 | 67 |
| Citat som inte var ordagranna | 0 | 0 | 3 | 12 |
| Textställen | 89 | 476 | 133 | 66 |
| Av textställen som minst två andra hittade | 62 av 140 | 77 av 79 | 73 av 96 | 48 av 150 |

DeepSeek läste bara 83 procent av den andra delen och missade delegationsordningen och protokollet från 2024. Dess andel räknas därför bara på de dokument den läste. Inget citat behövde strykas. Alla som inte var ordagranna gick att återföra till rätt textställe: Gemini hade fogat ihop tabellceller eller en uppräkning med sin inledning, och DeepSeek hade formulerat om tre meningar.

Två iakttagelser:

- **Sökandet varierar mer än väntat.** Extraherarna hittade mellan 66 och 476 textställen. Två av tre textställen (330 av 494) hittades av bara en av dem, nästan alltid ChatGPT. Det gällde främst budgetrader, indikatortabeller och enskilda punkter i uppräkningar. Överlappet mellan två extraherare var lågt (Jaccard 0,13–0,36). Claudes extraktion var smal. Den tog med det som direkt svarade på de sex sökfrågorna, men missade beskrivningar av organisationen och upprepade standardtexter i protokollen. Regeln att hellre ta med än utelämna tillämpades alltså mycket olika.
- **Måttet på täckning är grovt.** Ett textställe är ett sammanhängande utdrag. En tabellrad och raden under den kan därför räknas som två textställen, och siffrorna är ungefärliga.

**0.6-C, gemensamt register.** Raderna fördes samman till 494 textställen. Motstridiga uppfattningar finns kvar: 48 textställen har två eller fler beläggstyper, 36 har flera beslutstyper och 51 knyts till flera nivåer. 23 har någon markerat som osäkra i relevans. Registret finns i filen `mandatkedjan-v06-register-tibro-2025.csv`, med uppgift om vem som hittade varje textställe.

**0.6-D, kodning från registret.** Kodarna fick registret utan uppgift om vem som hittade vad, och utan extraherarnas beskrivningar av handlingarna. Claude, ChatGPT och DeepSeek kodade de 60 positionerna. Claudes kodning frystes med kontrollsumma innan paketet skickades ut. Kodningarna finns i filen `mandatkedjan-v06-tibro-2025-dubbelkodning.csv`.

**0.6-E, jämförelse.** Krippendorffs alfa, nominal, med X som kategori:

| | Alla tre | Claude–ChatGPT | Claude–DeepSeek | ChatGPT–DeepSeek |
|---|---|---|---|---|
| Formella koder | 0,61 | 0,65 | 0,57 | 0,60 |
| Faktiska koder | 0,49 | 0,67 | 0,36 | 0,44 |

| Andel X bland de faktiska koderna | Claude | ChatGPT | DeepSeek |
|---|---|---|---|
| | 30 av 60 | 25 av 60 | 12 av 60 |

Vad skillnaderna består i:

- **Formella koder.** Oenigheten samlas i två dimensioner: resurser (alfa 0,07) och information (0,33). Utan dem är alfa 0,80. Regeln om formella resurser (punkt 5) är ny och tillämpades på tre sätt. Ingen regel säger vad som ger formell information utöver nämndens rätt att få delegationsbeslut anmälda.
- **Faktiska koder.** 40 av 64 parvisa oenigheter gäller om underlaget räcker för en kod alls, alltså X mot en siffra. Bara 23 gäller skillnaden mellan 1 och 2. Gränsen för när belägg räcker är inte stabil. DeepSeek gav X för 12 positioner i den här omgången. I den oberoende kontrollen av version 0.5 gav den X betydligt oftare än de andra. När regeln om att X är det normala ersattes av en regel om att söka aktivt, flyttade sig gränsen. Den låg inte fast.
- **Regelföljning förklarar inte resultatet.** 18 av DeepSeeks faktiska koder bygger bara på styrdokument, och 2 av Claudes bygger bara på beskrivningar av 2024. Reglerna gör båda delarna till X. Med de koderna satta till X blir alfa för de faktiska koderna 0,46, alltså inte högre. Avvikelserna sitter i bedömningen av vad som räcker, inte bara i hur noga reglerna följdes.
- **X-orsaken skiljer sig också.** När alla tre gav X angav de samma orsak i 5 av 11 fall. Skillnaden mellan X1 (belägg saknas) och X2 (belägg räcker inte) beror på vad kodaren räknade som relevant.

**0.6-G, beslut.** Tröskeln nåddes inte, varken för formella eller faktiska koder. Enligt det som bestämdes i förväg ligger problemet då i reglerna, inte i sökandet. Version 0.6 fryses därför inte, och version 0.5 gäller fortfarande. Steg F, hela arbetsgången, görs inte. Det går inte att pröva sökandet förrän reglerna fungerar.

En jämförelse bakåt behöver också göras. Version 0.5 nådde formellt alfa 0,84 i den fjärde omgången, men på Göteborgsmaterialet, som reglerna hade justerats mot. På nytt material och med nya regler blev det 0,61. En del av den tidigare samstämmigheten var sannolikt inlärd på materialet.

**Var oenigheten uppstår.** Efter en extern granskning undersöktes om indelningen i sökande och regler är för grov. Det är den. Mellan registret och koden finns ett tredje led: kodaren väljer vilka av registrets 494 utdrag som är relevanta för positionen. Tre iakttagelser:

- **Kodarna valde olika utdrag.** Av de 24 parvisa faktiska oenigheterna mellan två siffror citerade kodarna samma utdrag i bara 5. Oenigheten uppstod alltså oftast redan när utdragen valdes, inte när de bedömdes.
- **Registrets omtvistade klassningar spelar roll för de formella koderna, inte för de faktiska.** Där kodarna var oense om en formell kod hade 52 procent av de citerade utdragen en omtvistad klassning, mot 26 procent där de var eniga. För de faktiska koderna var andelarna ungefär lika, 47 respektive 53 procent. Underlaget är litet, så detta är en indikation, inte ett resultat.
- **Delegationsordningen från 2026 förklarar lite.** Bara fem formella koder hos de tre kodarna bygger på punkter i den. Regeln är ändå fel i princip och skärps (punkt 5 nedan).

Beslutet att inte frysa version 0.6 står fast. Diagnosen är däremot bredare än vad det förhandsbestämda beslutet sa: problemet ligger både i reglerna och i hur kodaren hittar rätt i registret.

**Kandidater till version 0.7** (preciserade efter extern granskning):

1. **Formell information.** 2 = uttrycklig rätt till i huvudsak den information beslutstypen kräver. 1 = rätt till delar av informationen eller villkorad informationsförsörjning. 0 = uttryckligen begränsad på ett sätt som utesluter informationsförsörjningen. X = informationsrätten går inte att fastställa. En allmän uppföljningsstruktur ger 1 bara om det framgår att nivån omfattas av den.
2. **Formella resurser.** Avgörande är förfoganderätten, inte resursens existens. En egen budgetpost eller namngiven personal räcker inte i sig. 2 = i huvudsak självständigt förfogande, uttryckligen belagt. 1 = begränsat förfogande, eller garanterad tillgång till resurser som en annan nivå styr. 0 = uttryckligen varken förfogande eller tillgång. X = förfoganderätten framgår inte.
3. **Belägg prövas i två kontroller.**
   - *Kontroll 1, är utdraget godtagbart?* Rätt beläggstyp, det vill säga D3–D6 för faktiska koder, så att granskningar, statistik och enkäter fortsatt räknas. Rätt nivå och rätt beslutstyp. Utdraget avser perioden, även om dokumentet är senare.
   - *Kontroll 2, vad visar det?* Om det visar utövande eller bara avsikt och uppdrag, och om det visar närvaro, begränsning eller frånvaro, i vilken omfattning.
   - Flera utdrag får tillsammans bära en kod, om vart och ett klarar kontroll 1.
   - X-orsakerna knyts till kontrollerna. X1 = inget utdrag klarar kontroll 1. X2 = utdrag klarar kontroll 1, men kontroll 2 avgör inte koden.
4. **Kodaren redovisar sitt urval.** För varje position anges vilka utdrag som klarade kontroll 1, innan koden sätts. Då syns om kodarna blir oense när de väljer utdrag, när de bedömer dem eller när de sätter koden.
5. **Senare styrdokument.** Ett styrdokument från efter perioden ger formell kod för perioden bara om det finns belägg för att bestämmelsen gällde då. Annars blir koden X. Lägre säkerhet räcker inte som lösning.
6. **Registret i vyer.** Varje kombination av beslutstyp och nivå får en egen vy. Ett utdrag kan finnas i flera vyer med samma ID. Oklassade och omtvistade utdrag samlas i en egen vy. Inget tas bort, och extraherarnas klassning blir inte en förhandsbedömning.
7. **Kriteriet om X preciseras.** Oenighet om X eller kod är ett regelproblem. Om X1 i stället samlas i samma dimensioner i flera kedjor, är det en gräns för vad dokumentstudier kan visa. Det redovisas som ett resultat: de dimensionerna kräver intervjuer, observation eller spårning av enskilda beslut.

**Plan för version 0.7:**

| Steg | Vad som görs |
|---|---|
| 0.7-A | Reglerna skrivs |
| 0.7-B | Kalibreringstest: omkring 20 positioner, var och en med ett till tre utdrag. Både konstruerade gränsfall, särskilt mellan X och siffra, och verkliga utdrag från Tibros omtvistade positioner. Litet nog för ett meddelande. |
| 0.7-C | Felsökning på de omtvistade positionerna i Tibro, som utvecklingsmaterial, inte prövning |
| 0.7-D | Reglerna fryses |
| 0.7-E | Prövning på en huvudmannakedja som inte har kodats tidigare, troligen Alingsås, med samma tröskel 0,67 |

Tibros register och oenigheter har format reglerna och kan inte längre pröva dem.

**0.7-A och 0.7-B, utkast och kalibreringstest.** Reglerna skrevs enligt kandidaterna ovan och prövades på 22 fristående fall, var och en med en enda kod och ett till tre utdrag. Tolv fall var konstruerade för en påhittad kommun och hade facit. Tio var verkliga utdrag från de positioner i Tibro där kodarna varit oense, utan facit. ChatGPT, DeepSeek och Gemini kodade. Facit och Claudes kodning av Tibrofallen frystes med kontrollsumma innan svaren lästes. Svaren finns i filen `mandatkedjan-v07-kalibrering.csv`.

| | ChatGPT | DeepSeek | Gemini |
|---|---|---|---|
| Konstruerade fall, kod enligt facit | 8 av 12 | 12 av 12 | 11 av 12 |
| Konstruerade fall, kontroll 1 enligt facit | 11 av 12 | 12 av 12 | 12 av 12 |

För de tio Tibrofallen var alfa mellan ChatGPT och DeepSeek 0,80, mellan Claude och de två 0,34 och 0,54, och för Gemini nära noll. Med tio fall är siffrorna osäkra.

Vad testet visar:

- **Kontrollerna fungerar på tydliga fall.** När utdraget är entydigt valde kodarna nästan alltid samma godtagbara utdrag och samma kod.
- **Två av ChatGPT:s avvikelser från facit är försvarbara, och de visar fel i fallen, inte hos kodaren.** I det ena gällde initiativet fritidshemmen, som inte ingår i den kodade funktionen. Det borde ha fallit i kontroll 1. I det andra visade utdragen en budgetpost och personal som leds av en annan nivå. Det visar inte att rektor har garanterad tillgång till resursen, och då är X rimligare än 1.
- **ChatGPT:s två övriga avvikelser visar en lucka i reglerna: omfattning.** Om alla rektorer beslutar om speciallärartiden, är det M 2 eller bara 1, eftersom det är en del av beslutstypen? Kontroll 2 frågar om omfattningen räcker, men säger inte vad som krävs.
- **I de verkliga fallen ligger oenigheten nu i kontroll 1.** Alla fyra valde samma godtagbara utdrag i bara två av tio fall. Tre frågor återkom:
  - Räknas en verksamhetsplan, skriven hösten före perioden, som beskrivning av perioden när den beskriver läget "idag"?
  - Räknas protokollförda beslut om nämndens arbetsformer som formella belägg?
  - Räknas utdrag om andra verksamheter, som förskolan och kompetenscentret?
- **Claude var mildare än ChatGPT och DeepSeek i kontroll 1.** Claude godtog verksamhetsplanens lägesbeskrivning och nämndens beslut om arbetsformer. De andra två avvisade båda. Deras läsning stämmer bättre med periodregeln (A6).
- **Ett utdrag saknade sammanhang.** Ett ledamotsyrkande såg utan sitt sammanhang ut som nämndens beslut. Det beror på registret, inte på kodaren: när beskrivningarna av handlingarna togs bort försvann också uppgiften om vem som yrkade.

**0.7-C, ändringar efter kalibreringen:**

1. **Omfattning.** Kod 1 kräver belägg för att dimensionen är begränsad, till exempel att en del av beslutet fattas på en annan nivå eller att det gäller bara en del av enheterna. Att ett utdrag bara handlar om en del av beslutstypen är inte i sig en begränsning.
2. **Planer skrivna före perioden.** En plans beskrivning av läget när den skrevs avser tiden före perioden och klarar inte kontroll 1 för en faktisk kod. Planens uppdrag är styrdokument (D2).
3. **Protokoll som formella belägg.** Ett protokollfört beslut klarar kontroll 1 för en formell kod bara om det fastställer en bestående ordning, till exempel delegation, riktlinje eller fördelningsmodell. Beslut om enskilda tillfällen, som datum för besök, gör det inte.
4. **Andra verksamheter.** Utdrag om andra skolformer eller verksamheter än den kodade klarar inte kontroll 1, om de inte uttryckligen gäller också den kodade funktionen.
5. **Sammanhang i registret.** Ett utdrag ska visa vem som handlar. När citatet inte gör det, får registret ett neutralt fält med aktören och handlingens art, till exempel "yrkande av tre ledamöter, avslaget". Det är en uppgift om fakta, inte en tolkning.

Gemini avvek mycket i de verkliga fallen, som i tidigare omgångar, och används inte som andrakodare i prövningen.

**0.7-D, frysning.** Ändringarna i 0.7-C skrevs in, och version 0.7 frystes för prövning 21 december 2026. Reglerna fanns då i kodningspaketets text och låstes med kontrollsumma.

**Bestämt i förväg för 0.7-E.** Prövningen görs på Alingsås, barn- och ungdomsnämnden, grundskolan, kalenderåret 2025.

- **Arbetsgång.** Den är densamma som för Tibro: självständig extraktion, gemensamt register och kodning från registret. Andrakodare är ChatGPT och DeepSeek.
- **Tröskel.** Version 0.7 fryses slutligt om kodningen från registret når alfa 0,67 med X som kategori, för både formella och faktiska koder, med alla tre kodarna.
- **Om tröskeln inte nås.** Kodarna redovisar vilka utdrag som klarar kontroll 1. Därför går det att avgöra var oenigheten uppstår: när utdragen väljs, när de bedöms eller när koden sätts. Det redovisas oavsett utfall.
- **Kodernas fördelning.** Den redovisas enligt punkt 6 i version 0.5. Samlas X1 i samma dimensioner som i Tibro, redovisas det som en möjlig gräns för dokumentstudier.

Alingsås formella koder sattes i omgången med huvudmannakedjorna, från delegationsordningen och budgeten. Den formella delen är alltså inte helt ny för Claude, men den är ny för andrakodarna. De faktiska koderna har aldrig satts.

Extraktionsinstruktionen har fått två tillägg sedan Tibro:

- Fältet Handling ska säga vem som handlar och vilken sorts handling det är.
- Tabeller med belopp eller nyckeltal registreras en gång, inte rad för rad.

Båda tilläggen följer av kalibreringen och av täckningsjämförelsen.

**0.7-E, extraktion.** Tre extraherare, Claude, ChatGPT och DeepSeek, letade självständigt efter belägg i underlaget om Alingsås grundskola, med 101 sidor. Underlaget bestod av:

- delegationsordningen från mars 2025
- tio nämndprotokoll
- intern kontroll, årsbokslutet och huvudmannens verksamhetsuppföljning
- två sidor ur kommunens budget
- en sammanställning av listrubrikerna i protokollens avsnitt om delegationsbeslut och anmälningar

Nämndens egen budget för 2025 saknades. Claudes register frystes med kontrollsumma innan de andras lästes.

| | Claude | ChatGPT | DeepSeek |
|---|---|---|---|
| Rader | 121 | 800 | 243 |
| Citat som inte var ordagranna | 0 | 0 | 6 |
| Textställen | 121 | 666 | 240 |
| Textställen som bara den hittade | 9 | 445 | 49 |

Alla DeepSeeks sex citat gick att återföra till rätt textställe. Fem var delvis omformulerade, och ett stod på en annan sida. Mönstret är detsamma som i Tibro. 503 av 734 textställen hittades av bara en extraherare, och överlappet mellan två extraherare var lågt (Jaccard 0,15–0,25). De två tilläggen till extraktionsinstruktionen ändrade inte det.

**0.7-E, gemensamt register.** Raderna fördes samman till 734 textställen. Textställen som bara skilde sig i avstavning räknades som ett. Motstridiga uppfattningar finns kvar:

- 65 textställen har två eller fler beläggstyper.
- 94 har flera beslutstyper.
- 139 knyts till flera nivåer.
- 27 har någon markerat som osäkra i relevans.

Registret finns i filen `mandatkedjan-v07-register-alingsas-2025.csv`.

**0.7-E, kodning från registret.** Claude, ChatGPT och DeepSeek kodade de 60 positionerna. För varje position angav de vilka utdrag som klarar kontroll 1. Claudes kodning frystes med kontrollsumma innan paketet skickades ut. Efteråt visade det sig att fyra av Claudes hänvisningar pekade på fel utdrag, eftersom registret hade numrerats om. De rättades innan paketet skickades. En kod ändrades, B3 N2 I faktisk från X2 till X1. Kodningarna och de valda utdragen finns i filen `mandatkedjan-v07-alingsas-2025-dubbelkodning.csv`.

**0.7-E, jämförelse.** Krippendorffs alfa, nominal, med X som kategori:

| | Alla tre | Claude–ChatGPT | Claude–DeepSeek | ChatGPT–DeepSeek |
|---|---|---|---|---|
| Formella koder | 0,50 | 0,76 | 0,37 | 0,36 |
| Faktiska koder | 0,46 | 0,69 | 0,28 | 0,38 |

Utan elevnivån (54 positioner) blir alfa för alla tre 0,42 för formella och 0,36 för faktiska koder.

| Antal X av 60 | Claude | ChatGPT | DeepSeek |
|---|---|---|---|
| Formella koder | 14 | 9 | 2 |
| Faktiska koder | 25 | 16 | 8 |

Vad skillnaderna består i:

- **En kodare avviker mest.** DeepSeek är ensam om sin kod i 18 av 28 formella och 17 av 29 faktiska oenigheter. Den gav sällan X, och dess två formella X hade en orsak som inte finns i reglerna. Två exempel:
  - Den gav rektor formellt mandat för fördelningen mellan enheter, med hänvisning till beslut om mottagande av enskilda elever.
  - Den gav nämnden formellt mandat inom enheterna, med hänvisning till förbudet att delegera beslut om mål och inriktning.

  Claude och ChatGPT når tröskeln parvis. Men det paret är valt efter utfallet och kan inte frysa versionen. Dessutom finns två förbehåll. Claude hade satt Alingsås formella koder tidigare och skrev kodningspaketet. Kalibreringen förutsade inte heller detta: där hade DeepSeek rätt i alla tolv konstruerade fall och låg närmast ChatGPT i Tibrofallen.
- **Formell information och formella resurser fungerar fortfarande inte.** För alla tre är alfa −0,02 för information och −0,09 för resurser. Mellan Claude och ChatGPT är det 0,46 och 0,28. I Tibro var det 0,33 och 0,07. De preciserade reglerna F10 och F11 löste alltså inte problemet på nytt material.
- **Formell kapacitet skiljer inte mellan positioner.** Alla tre gav formell K 1 i åtta av nio positioner, eftersom lagen kräver kvalitetsarbete på alla nivåer. Enigheten är hög, men den kodade variabeln säger nästan ingenting om kedjan.
- **X mot en siffra uppstår när utdragen väljs.** Två kodare som gav samma siffra för en faktisk kod hade minst ett gemensamt utdrag i 54 av 89 fall. Om de gav olika siffror var det 12 av 23. Om den ena gav X och den andra en siffra var det bara 4 av 38. Den som gav X hade alltså nästan aldrig valt det utdrag som den andra byggde på. Oenighet mellan två siffror uppstår i ungefär hälften av fallen i bedömningen av samma utdrag.
- **Kodarna valde olika utdrag också när de var eniga.** Över alla positioner var överlappet i valda utdrag lågt (Jaccard i medel 0,07–0,15). Koden verkar ofta sättas utifrån en helhetsbild av registret, och de redovisade utdragen illustrerar snarare än avgör. Kontroll 1 styr alltså inte urvalet som det var tänkt.

**X1 och gränsen för dokumentstudier.** Alla tre gav X1 för alla sex faktiska koder på elevnivån, precis som i Tibro. Utöver det samlas X1 bara hos Claude och ChatGPT, och då för rektors roll i fördelningen mellan enheter (B2 N4). Den positionen saknar snarare innehåll än belägg. Som bestämdes i förväg redovisas elevnivån därför som en gräns för dokumentstudier. Elevernas kollektiva inflytande gick inte att belägga med den här sortens dokument i någon av de två kommunerna.

**0.7-F, beslut.** Tröskeln nåddes inte. Version 0.7 fryses inte slutligt, och version 0.5 är fortfarande den senast frysta. Alingsås faktiska koder fastställs inte.

Efter två kommuner och två regelversioner kvarstår samma tre svagheter. Två av dem gäller reglerna: formell information och formella resurser, och gränsen mellan X och en siffra. Den tredje gäller hur kodaren väljer utdrag ur registret. Enligt avsnittet *Vad som skulle visa att protokollet inte fungerar* ska kodboken skrivas om för dimensioner under 0,67.

**Kandidater till nästa steg** (inte beslutade):

1. **Formell information och formella resurser läses ut ur en fast mall i stället för att kodas.** Mallen anger vad lagen ger varje nivå och kompletteras bara med uttryckliga lokala beslut. Det andra alternativet är att ta bort dimensionerna ur den formella profilen. Två regelversioner har inte gjort dem kodbara.
2. **Formell kapacitet ersätts med en enda fråga:** är en analysfunktion uttryckligen inrättad för nivån och beslutstypen? Annars tas den bort som kodad variabel.
3. **Urvalet skiljs från bedömningen.** Alla kodare får samma avgränsade urval av utdrag per position och prövar bara kontroll 2 och koden. Då går bedömningen att pröva för sig. Urvalet blir i stället ett eget steg, med en egen redovisad felkälla.

Prövningen mäter reglerna och kodarna tillsammans. När kodarna är språkmodeller går det inte helt att skilja regler som är svåra att följa från en kodare som inte följer dem.

### Noterat för senare

Kunskapsberoende som eget mått väntar tills resurser, information och kapacitet har blivit stabilare.

---

## Kända begränsningar

- **Lärar- och elevnivåerna** når man knappt med dokument. Där bygger kodningen på enkäter och granskningar, och många koder blir X.
- **Andrahandsanalys ärver granskningarnas urval och frågor.** Det granskningarna inte frågade om kan inte kodas.
- **Kapacitet och ansvar** kräver mer bedömning än de andra dimensionerna och kommer sannolikt att ha lägre samstämmighet, trots ankarna.
- **Kedjor av olika längd** går inte direkt att jämföra. Auktoritetsdjup anges därför som nivå i kedjan, inte som ett tal att jämföra mellan funktioner.

## Vad som skulle visa att protokollet inte fungerar

- **Låg samstämmighet mellan kodare**, under 0,67 i Krippendorffs alfa för en dimension, innebär att kodboken för den dimensionen måste skrivas om.
- **Fler än hälften av de faktiska koderna är X.** Då räcker inte dokumentunderlaget för det protokollet frågar efter.
- **Den faktiska skalan används inte.** Om nästan alla faktiska koder får samma värde skiljer protokollet inte mellan nivåer, och de härledda måtten går inte att beräkna. Det hände i version 0.2.
- **Dimensionerna följs alltid åt.** Då är de sex dimensionerna i praktiken färre, och modellen bör förenklas.

---

## Relaterade hypoteser och mått

**H4** (nästlad centralisering), **C2** (formell decentralisering som otillräckligt mått), **H1** (lokal information kräver faktiskt handlingsutrymme), **H3** (kapacitet), **H10** (representationskedjor), **H23** (ungas röst, via N6). Måtten [auktoritetsdjup](/evidens/datamodeller/matt/auktoritetsdjup/) och [beslutsnärhet](/evidens/datamodeller/matt/beslutsnarhet/) beräknas från protokollet.

---

## Ändringslogg

**Version 0.7 (prövad 21 december 2026, inte slutligt fryst).** Kodningen från registret i Alingsås nådde alfa 0,50 för formella och 0,46 för faktiska koder, under tröskeln 0,67. Efter Tibroprövningen och ett kalibreringstest: två kontroller av varje utdrag, X-orsaker knutna till kontrollerna, regler för formell information och formella resurser, styrdokument från efter perioden ger X, krav på belägg för begränsning, och regler för planer, protokoll och andra verksamheter i kontroll 1.

**Version 0.6 (prövad 21 december 2026, inte fryst).** Kodningen från registret nådde alfa 0,61 för formella och 0,49 för faktiska koder, under tröskeln 0,67. Efter den oberoende kontrollen av version 0.5 och extern granskning: kodning i två steg med gemensamt beläggsregister, X med orsak i stället för regeln att X är det normala, formellt ansvar bedömt för sig, åtskillnad mellan uppföljning av ett beslut och beslut om uppföljning, formella resurser kräver förfogande, formell nolla kräver belägg, och auktoritetsdjup med belagd och möjlig gräns.

**Version 0.5 (fryst 21 december 2026).** Efter huvudmannakedjorna, deras dubbelkodningar och extern granskning: formellt mandat efter handlingsutrymme, deluppgifter inom B5, D3 delat i direkta spår och egen beskrivning, dimensionsvisa krav för faktiskt utövande, citat och motivering för varje faktisk kod, kontroll över gemensamma resurser, tidsmässig överensstämmelse och redovisning av kodernas fördelning. Efter den tredje och fjärde dubbelkodningen: preciserad gräns för villkorad beslutanderätt, nämndens formella resurser, skolchefens formella initiativ, timfördelningen som B4, och regler om struktur och beslutstyp.

**Version 0.4 (fryst 20 december 2026).** Reviderad efter den första tillämpningen och dess dubbelkodning, och efter extern granskning:
- Gräns för kod 2 i typkedjor, knuten till andelen huvudmän; spridning obligatoriskt när källan anger en andel.
- Regel för formellt mandat och ansvar för uppgifter som lagen ger huvudmannen, med hänsyn till kommunallagens delegeringsregler.
- Exempel på när nivåbestämningen blir "ej bestämd", och en regel för hur sådana positioner hanteras i måtten.
- Flaggor beräknas bara mellan nivåbestämda positioner på olika nivåer.
- Flaggan för lämnat ansvar delas i varianter efter stödet på den lägre nivån, med en variant för anförtrott ansvar; uttryckligt att flaggan inte är belägg.
- Avsiktliga urval kodas inte.
- Täckning redovisas också per källa.
- Kontrollista för den andra kodaren, och omkodning av både gamla och nya positioner efter en revision.
- Efter dubbelkodningen och före frysningen: förtydliganden om nämndens formella information, om att kravet på kvalitetsarbete på huvudmannanivå gäller både N2 och N3, och om formellt initiativ vid rätt till samråd.

**Version 0.3 (december 2026).** Reviderad efter metodpiloten och dubbelkodningen:
- Kodens styrka skiljs från säkerheten: ett D4-belägg med egna intervjuer eller dokumentstudier på nivån får ge faktisk kod 2, med högst säkerheten Medel.
- R avser resurserna för att genomföra och följa upp beslutet, inte de resurser som fördelas.
- Typkedjor kodar den typiska huvudmannen, med ett nytt fält för spridning.
- Regel för källor som inte skiljer nämnd från förvaltning, med ett nytt fält för nivåbestämning.
- Regler för enstaka medverkan (M), allmänna krav på kvalitetsarbete (K), formellt initiativ (In) och ansvar ovanför den beslutande nivån (A).
- X har ingen säkerhet.
- En ny flagga för lämnat ansvar, H4:s motsatta sida.
- Period och tidsfönster ersätter tidpunkt.
- Huvudmannakedjor bara från underlag om den enskilda huvudmannen, och krav på fulltext.
- Varning för att tolka alfa när nästan alla koder har samma värde.
- Fryst 20 december 2026 efter kontrollkodning, med ett förtydligande om att spridning avser andelen huvudmän.

**Version 0.2 (december 2026).** Reviderad efter extern granskning:
- Analysenheten definieras som en position med två koder, och samstämmighet redovisas separat för formellt och faktiskt.
- Ankarexempel per dimension, med särskilda kriterier för kapacitet och ansvar.
- Skärpt krav på D3-belägg och en definition av oberoende belägg.
- Kriterier för säkerhet per kod.
- Stratifierad dubbelkodning, Krippendorffs alfa per dimension och redovisning av täckningsgrad.
- Förregistrerade trösklar för auktoritetsdjup med känslighetsanalys, definitioner av "berörda", "en nivå ovanför" och "lägsta kodade nivå", och skärpta villkor för H4-flaggan.
- Regel när ett beslut passar flera beslutstyper.
- Regel för när N6 kodas och hur N6 skiljs från N5.
- Kedjetyp som eget fält.
- En metodpilot på annat material före frysning, och en uttrycklig regel om att resultaten inte påverkar konfidensen för H4 och C2 förrän samstämmigheten är redovisad.

**Version 0.1 (december 2026).** Första utkast.
