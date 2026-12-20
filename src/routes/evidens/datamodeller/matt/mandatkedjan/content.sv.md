# Mandatkedjan

## Protokoll och kodbok för att kartlägga mandat i flera led

**Status: version 0.2, utkast inför pilot.** Protokollet är ännu inte tillämpat på verklig data. Det prövas först i en metodpilot (se nedan). Efter piloten revideras det och fryses som version 0.3. När det frysts får det inte ändras under en pågående kodning. Ändringar görs i en ny version, och varje kodning anger vilken version den följde.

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
- **Tidpunkt:** när läget gäller. Dokument daterade före en reform beskriver läget före, även om de läses senare.
- **Berörda:** de vars villkor beslutstypen direkt påverkar. För resursfördelning i grundskolan är det eleverna och, för B3 och B4, lärarna.

**Analysenheten.** En *position* är en kombination av kedja, kedjetyp, tidpunkt, beslutstyp, nivå och dimension. Varje position har två *koder*: en formell och en faktisk. I kodningsmallen står de på samma rad. Samstämmighet, täckningsgrad och resultat beräknas och redovisas alltid separat för formella och faktiska koder.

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
| **R** Resurser | Kontrollerar nivån de medel och den personal som behövs för att handla? |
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

### Kriterier och ankare per dimension

Ankarna är exempel som visar var gränserna går. De är skrivna för grundskolans resursfördelning och revideras efter piloten.

**M Mandat**

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Lag, förordning eller delegeringsordning ger nivån rätt att besluta | Rektor beslutar om fördelningen av tjänster mellan arbetslag, och besluten skiljer sig mellan skolor på ett sätt som spåras till rektors prioriteringar |
| 1 | Rätten är villkorad eller kräver godkännande ovanför | Rektor fattar beslutet, men förvaltningen anger en mall som lämnar litet utrymme |
| 0 | Styrdokument förlägger uttryckligen beslutet till annan nivå | Granskningen konstaterar att förvaltningen fattar beslutet och rektor verkställer |

**I Information**

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Nivån har rätt till eller ska ta emot de uppgifter beslutet kräver | Nämndens beslut om fördelningsmodell hänvisar till analyser av elevernas behov per skola |
| 1 | Rätten till uppgifter är begränsad eller oklar | Uppgifterna finns men sammanställs bara för rapportering uppåt och syns inte i besluten |
| 0 | Nivån har uttryckligen inte tillgång till uppgifterna | Granskningen konstaterar att nivån saknar uppgifter om elevernas resultat |

**R Resurser**

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Nivån disponerar en egen budget eller egen personal för beslutstypen | Rektor kan flytta medel mellan poster under året utan godkännande |
| 1 | Omfördelning kräver godkännande, eller gäller en liten andel | Rektor disponerar bara medel för läromedel och fortbildning; tjänster beslutas ovanför |
| 0 | Nivån har ingen egen budget för beslutstypen | Alla tjänster och medel fördelas centralt |

**K Kapacitet**

Kapacitet bedöms efter om det finns en *funktion*, om den *används regelbundet* och om den *påverkar beslut*.

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Nivån ska enligt styrdokument ha funktioner för analys och uppföljning | Det finns en namngiven funktion för analys, den används varje år, och granskningen visar att analysen påverkat beslut |
| 1 | Funktionen nämns men utan krav eller resurser | Analys görs, men sporadiskt, av enskilda personer eller utan synlig påverkan på besluten |
| 0 | Ingen sådan funktion förutses | Granskningen konstaterar att nivån saknar förmåga att analysera underlaget |

**In Initiativ**

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Nivån får väcka ärenden eller föreslå förändringar | Rektorer har lyft behov som lett till ändrad fördelningsmodell |
| 1 | Möjligheten finns men är otydlig | Frågor lyfts men tas sällan upp ovanför |
| 0 | Nivån kan bara svara på uppdrag | Granskningen konstaterar att dialogen bara går uppifrån och ned |

**A Ansvar**

Ansvar bedöms efter om ansvaret är *tilldelat*, om utfallet *följs upp* och om uppföljningen *leder till något*.

| Kod | Formellt | Faktiskt, ankare |
|---|---|---|
| 2 | Ansvaret för utfallet är tydligt tilldelat nivån | Svaga resultat följs upp med dokumenterade åtgärder eller förändrade beslut på nivån |
| 1 | Ansvaret är tilldelat men otydligt i förhållande till andra nivåer | Uppföljning sker, men utan synliga följder, eller ansvarsfördelningen beskrivs som otydlig |
| 0 | Ansvaret ligger uttryckligen på annan nivå | Granskningen konstaterar att ingen uppföljning sker på nivån |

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
2. **Ett D3-belägg räcker för faktisk kod 2 bara om det visar utövande.** Att ett beslut är fattat räcker inte. Dokumentet måste också visa genomförande, användning eller uppföljning, till exempel en budget som visar att medel faktiskt omfördelats, eller ett protokoll där ett tidigare beslut följs upp.
3. **Annars krävs två oberoende belägg av typ D4 till D6.** Två belägg är oberoende bara om de inte bygger på samma datainsamling. En granskning som hämtar sina uppgifter från Skolenkäten är inte oberoende av Skolenkäten.
4. **Ett enskilt intervjuuttalande** återgivet i en granskning ger högst säkerhet Låg.
5. **Variation som belägg för handlingsutrymme.** Att beslut skiljer sig mellan jämförbara enheter räknas som belägg för faktiskt mandat bara om skillnaden går att spåra till ett beslut på den nivån, och inte till exempelvis elevsammansättning. Utan en sådan koppling kodas högst 1, med en notering.
6. **Kedjetypen styr tolkningen.** När en nationell granskning beskriver ett mönster bland granskade huvudmän kodas det i en typkedja. Uppgifter om en namngiven huvudman kodas i den huvudmannens kedja.
7. **Kodning sker blint mot utfall.** Den som kodar tittar inte på skolornas eller kommunens resultat under kodningen.

### Säkerhet per kod

| Säkerhet | Krav |
|---|---|
| Hög | Direkt belägg av typ D1–D3 som uttryckligen gäller nivån och beslutstypen, eller minst två oberoende belägg av typ D4–D6 som pekar åt samma håll |
| Medel | Ett direkt belägg av typ D4–D6, eller flera belägg som stöder koden indirekt |
| Låg | Ett enskilt intervjuuttalande, ett indirekt belägg, eller belägg som pekar åt olika håll |

---

## Härledda mått

Måtten och deras trösklar bestäms här, före kodningen. Inget av dem slås ihop till en enda poäng.

**Gapet mellan formellt och faktiskt.** Formell kod minus faktisk kod, per position. Ett positivt gap betyder att mer är tilldelat än vad som går att belägga i praktiken. Positioner där någon av koderna är X får inget gap.

**[Auktoritetsdjup](/evidens/datamodeller/matt/auktoritetsdjup/).** Måttets fyra kriterier motsvarar fyra koder: juridisk befogenhet (M formellt), utövat handlingsutrymme (M faktiskt), kontroll över resurser (R faktiskt) och initiativ (In faktiskt). **Huvudtröskel:** auktoritetsdjupet är den lägsta nivån där minst tre av de fyra har kod 2. **Känslighet:** resultatet redovisas också med trösklarna två av fyra och fyra av fyra. Om en nivå har X i någon av de fyra redovisas auktoritetsdjupet som ett intervall.

**[Beslutsnärhet](/evidens/datamodeller/matt/beslutsnarhet/).** *Representationsdjupet* är antalet nivåer mellan de berörda och den lägsta nivå där M faktiskt har kod 2. *Handlingsutrymmet där beslutet möter de berörda* är M faktiskt på den lägsta kodade nivån. Responsfördröjning går sällan att koda från dokument och lämnas som X tills annat underlag finns.

**Samstämmighet mellan dimensionerna.** För varje nivå: på hur många av de sex dimensionerna har den faktiska koden 2, och hur många är X? Det visar om mandat, resurser, information och kapacitet följs åt, vilket är kärnan i det rekursiva testet.

**Signatur för nästlad centralisering (H4).** Flaggan sätts bara när *båda* villkoren är belagda för samma beslutstyp:
1. M formellt har minst kod 1 på en nivå, med belägg av typ D1 eller D2.
2. På närmast högre nivå har R faktiskt eller In faktiskt kod 2, medan samma dimension på den lägre nivån har kod 0 eller 1, med belägg av typ D3–D6.

Ett gap utan sådana belägg räcker inte. Flaggan är en markering att granska närmare, inte en slutsats.

---

## Metodpilot före frysning

Syftet med piloten är att pröva och revidera kodboken, inte att dra slutsatser.

- **Material:** Skolinspektionens [*Kommuners styrning av gymnasieskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2018/kommuners-styrning-av-gymnasieskolan/slutrapport---kommuners-styrning-av-gymnasieskolan---2018.pdf) (2018). Piloten görs på *annat* material än den första skarpa tillämpningen, så att kodboken inte anpassas till de dokument den sedan ska koda.
- **Avgränsning:** beslutstyperna B2 och B3, nivåerna N2–N4, en typkedja och om möjligt en namngiven huvudman. Pilotmaterialet gäller gymnasieskolan, så piloten prövar protokollet och kodboken, inte grundskolans förhållanden.
- **Vad som redovisas:** var kodboken var otydlig, vilka ankare som saknades, andelen X per nivå och dimension, och vilka ändringar som gjordes. Redovisningen publiceras som en metodnotis tillsammans med version 0.3.

---

## Arbetsgång efter frysningen

1. **Välj kedja, kedjetyp och beslutstyper** och dokumentera valet.
2. **Frys protokollet.** Ange version och datum.
3. **Samla underlag** och registrera varje källa med ID i projektets källregister.
4. **Koda det formella först** för alla positioner, därefter det faktiska.
5. **Dubbelkoda minst 20 procent** av positionerna, stratifierat så att varje nivå och dimension finns med. Redovisa Krippendorffs alfa, som hanterar fler än två kodare och saknade värden, separat för formella och faktiska koder och per dimension. X behandlas som en egen kategori, och samstämmigheten om huruvida en kod är X redovisas för sig. En andra kodning gjord av en AI-modell är bara en kontroll av konsekvens, inte en oberoende validering, eftersom modeller kan dela samma felkällor (jfr H11).
6. **Publicera alla positioner**, även X, med belägg och säkerhet, och redovisa **täckningsgrad**: andelen koder som inte är X, per nivå och dimension, separat för formellt och faktiskt.

Kodningsmallen har en rad per position:

| Fält | Innehåll |
|---|---|
| kedja | Huvudmannens namn, eller namnet på typkedjan |
| kedjetyp | typkedja, huvudmannakedja |
| tidpunkt | T-1, T0, T1 |
| beslutstyp | B1–B5 |
| nivå | N1–N6 |
| dimension | M, I, R, K, In, A |
| formell_kod | 0, 1, 2, X |
| formell_belägg | Källa-ID och sida eller avsnitt |
| formell_säkerhet | Hög, Medel, Låg |
| faktisk_kod | 0, 1, 2, X |
| faktisk_belägg | Källa-ID och sida eller avsnitt |
| faktisk_beläggtyp | D3–D6 |
| faktisk_säkerhet | Hög, Medel, Låg |
| notering | Fritext, bland annat "utlöst av uppföljning" och val vid överlappande beslutstyper |
| kodare | Initialer eller modell |
| datum | Kodningsdatum |

---

## Tidpunkter

| Tidpunkt | Period | Typiskt underlag |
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

- Skolinspektionens kvalitetsgranskningar [*Huvudmannens styrning av grundskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2015/huvudmannens-styrning/slutrapport---huvudmannens-styrning-av-grundskolan.pdf) (2015:01) och granskningen av [huvudmannens styrning genom delegering och uppföljning](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2021/huvudmannens-styrning/hm-styrning-rapport.pdf) (2021).
- Skolverkets [kartläggning av huvudmäns arbete med den lokala styrningen](https://skolverket.se/download/18.6bfaca41169863e6a65d3cb/1553967992536/pdf396) (2018).
- IFAU:s analys av kommunala skolplaner i [rapport 2014:25](https://www.ifau.se/globalassets/pdf/se/2014/r-2014-25-decentralisering-skolval-och-friskolor.pdf), för T-1.

Granskningarna ger först en typkedja. Skolinspektionen fattar också beslut per granskad huvudman, så huvudmannakedjor kan kodas i ett andra steg. De två kedjetyperna redovisas var för sig.

---

## Kända begränsningar

- **Lärar- och elevnivåerna** når man knappt med dokument. Där bygger kodningen på enkäter och granskningar, och många koder blir X.
- **Andrahandsanalys ärver granskningarnas urval och frågor.** Det granskningarna inte frågade om kan inte kodas.
- **Kapacitet och ansvar** kräver mer bedömning än de andra dimensionerna och kommer sannolikt att ha lägre samstämmighet, trots ankarna.
- **Kedjor av olika längd** går inte direkt att jämföra. Auktoritetsdjup anges därför som nivå i kedjan, inte som ett tal att jämföra mellan funktioner.

## Vad som skulle visa att protokollet inte fungerar

- **Låg samstämmighet mellan kodare**, under 0,67 i Krippendorffs alfa för en dimension, innebär att kodboken för den dimensionen måste skrivas om.
- **Fler än hälften av de faktiska koderna är X.** Då räcker inte dokumentunderlaget för det protokollet frågar efter.
- **Dimensionerna följs alltid åt.** Då är de sex dimensionerna i praktiken färre, och modellen bör förenklas.

---

## Relaterade hypoteser och mått

**H4** (nästlad centralisering), **C2** (formell decentralisering som otillräckligt mått), **H1** (lokal information kräver faktiskt handlingsutrymme), **H3** (kapacitet), **H10** (representationskedjor), **H23** (ungas röst, via N6). Måtten [auktoritetsdjup](/evidens/datamodeller/matt/auktoritetsdjup/) och [beslutsnärhet](/evidens/datamodeller/matt/beslutsnarhet/) beräknas från protokollet.

---

## Ändringslogg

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
