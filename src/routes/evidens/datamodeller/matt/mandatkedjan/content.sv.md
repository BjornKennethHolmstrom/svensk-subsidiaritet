# Mandatkedjan

## Protokoll och kodbok för att kartlägga mandat i flera led

**Status: version 0.1, utkast inför frysning.** Protokollet är ännu inte tillämpat på verklig data. När det frysts får det inte ändras under en pågående kodning. Ändringar görs i en ny version, och varje kodning anger vilken version den följde.

---

## Varför ett protokoll

Samma lucka återkommer i projektet. Hypotesen om nästlad centralisering (**H4**) begränsas av att mandat under kommunnivå inte är kartlagt. Syntespåståendet att formell decentralisering inte räcker som mått på subsidiaritet (**C2**) vilar på samma kartläggning, och det är också [skolfallets](/evidens/fall/sverige/skoldecentralisering/) första nästa steg. Den högst prioriterade evidensluckan, ett direkt mått på beslutsnärhet, kräver i praktiken samma verktyg.

Projektet har redan fyra ramar som rör samma sak: måttet [auktoritetsdjup](/evidens/datamodeller/matt/auktoritetsdjup/), måttet [beslutsnärhet](/evidens/datamodeller/matt/beslutsnarhet/), det rekursiva testet i skolfallet och decentraliseringskontrollerna i [evidensstandarden](/evidens/sa-vet-vi/evidensstandarder/). Mandatkedjan slår ihop dem till *en* kodning. Auktoritetsdjup och beslutsnärhet blir beräkningar från samma kodning, inte egna instrument.

Protokollet ger en **profil**, inte ett index. Det finns ingen sammanvägd poäng, i linje med projektets varning mot ett förhastat subsidiaritetsindex.

---

## Grundbegrepp

- **Kedja:** den ordnade följden av nivåer som ett beslut kan fattas på, från den högsta som formellt har ansvar till den lägsta som berörs.
- **Funktion:** den verksamhet som kartläggs, till exempel grundskolans resursfördelning.
- **Beslutstyp:** ett avgränsat slags beslut inom funktionen. Mandat kartläggs per beslutstyp, eftersom samma nivå kan ha stort utrymme i ett beslut och inget i ett annat.
- **Formellt:** vad lag, förordning och lokala styrdokument säger.
- **Faktiskt:** vad som går att belägga om hur det fungerar i praktiken.
- **Tidpunkt:** när läget gäller. Dokument daterade före en reform beskriver läget före, även om de läses senare.

**Analysenheten** är en *cell*: en kombination av huvudman, beslutstyp, nivå, dimension, formellt eller faktiskt, och tidpunkt.

---

## Kedjan för skolan

| Nivå | Kommunal huvudman | Enskild huvudman |
|---|---|---|
| N1 Stat | Riksdag, regering, Skolverket, Skolinspektionen | Samma |
| N2 Huvudmannens politiska nivå | Kommunfullmäktige, ansvarig nämnd | Styrelse |
| N3 Huvudmannens förvaltning | Skolchef och förvaltning | Skolchef eller motsvarande |
| N4 Skolenhet | Rektor | Rektor |
| N5 Undervisning | Lärare och arbetslag | Lärare och arbetslag |
| N6 Elever (valfri) | Elevråd, elevinflytande | Samma |

N6 kodas bara när beslutstypen rör elevernas inflytande, till exempel vid prövning av [H23](/evidens/syntes/matris/).

---

## Beslutstyper för den första funktionen

Den första funktionen är **grundskolans resursfördelning**. Den dokumenteras offentligt, knyter an till skolfallet och berörs direkt av förslagen om en vägledande norm för skolans finansiering.

| Kod | Beslutstyp |
|---|---|
| B1 | Den totala budgetramen för grundskolan |
| B2 | Fördelningsmodellen mellan skolenheter, inklusive viktning efter elevernas behov |
| B3 | Fördelningen inom skolenheten: tjänster, grupper och särskilt stöd |
| B4 | Undervisningens organisation och arbetssätt |
| B5 | Uppföljning av resultat och beslut om åtgärder |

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

Varje cell kodas på en tregradig skala, separat för formellt och faktiskt.

| Kod | Betydelse |
|---|---|
| **2** | I huvudsak: dimensionen finns på nivån för den här beslutstypen |
| **1** | Delvis: dimensionen finns men är begränsad, villkorad eller ojämn |
| **0** | Saknas: belagt att dimensionen inte finns på nivån |
| **X** | Otillräckligt underlag |

**X är inte 0.** Att något inte syns i underlaget betyder inte att det saknas. En cell får bara kodas 0 när det finns belägg för frånvaron.

### Kriterier per dimension

| Dimension | Formellt 2 | Faktiskt 2 | Typiska tecken på 1 |
|---|---|---|---|
| M Mandat | Lag, förordning eller delegeringsordning ger nivån rätt att besluta | Beslut av den här typen fattas belagt på nivån, inte bara verkställs | Beslutet fattas här men inom snäva ramar satta ovanför |
| I Information | Nivån har rätt till eller ska ta emot de uppgifter beslutet kräver | Underlag visar att informationen finns och används i besluten | Informationen finns men används sporadiskt eller bara för rapportering uppåt |
| R Resurser | Nivån disponerar en egen budget eller egen personal för beslutstypen | Nivån kan omfördela medel eller personal utan godkännande ovanför | Omfördelning är möjlig men kräver godkännande, eller gäller bara en liten andel |
| K Kapacitet | Nivån ska ha funktioner för analys och uppföljning | Underlag visar att analys och uppföljning faktiskt görs med tillräcklig kvalitet | Funktionen finns men är tunn, ojämn eller beroende av enskilda personer |
| In Initiativ | Nivån får väcka ärenden eller föreslå förändringar | Underlag visar att frågor väcks här och leder vidare | Frågor väcks men tas sällan upp ovanför |
| A Ansvar | Ansvaret för utfallet är tilldelat nivån | Uppföljning sker och leder till åtgärder eller konsekvenser | Ansvaret är tilldelat men otydligt i förhållande till andra nivåer |

### Typer av belägg

| Kod | Typ | Används för |
|---|---|---|
| D1 | Lag, förordning, föreskrift | Formellt |
| D2 | Lokalt styrdokument: delegeringsordning, reglemente, resursfördelningsmodell | Formellt |
| D3 | Protokoll, beslut, budgetdokument | Faktiskt |
| D4 | Granskning eller utvärdering med intervjuer eller dokumentstudier, till exempel Skolinspektionens kvalitetsgranskningar | Faktiskt |
| D5 | Statistik | Faktiskt |
| D6 | Enkät, till exempel Skolenkäten eller Skolverkets lärarpanel | Faktiskt |

---

## Regler för belägg

1. **Formellt kodas från D1 och D2.** Faktiskt får inte kodas från enbart D1 eller D2.
2. **Faktiskt 2 kräver** antingen ett D3-belägg som visar att dimensionen utövas, eller två oberoende belägg av typ D4 till D6.
3. **Ett enskilt intervjuuttalande** återgivet i en granskning ger högst säkerhet Låg.
4. **Variation som belägg för handlingsutrymme.** Att beslut skiljer sig mellan jämförbara enheter räknas som belägg för faktiskt mandat bara om skillnaden går att spåra till ett beslut på den nivån, och inte till exempelvis elevsammansättning. Utan en sådan koppling kodas högst 1, med en notering.
5. **Granskningar beskriver ofta ett urval.** När en nationell granskning beskriver ett mönster bland granskade huvudmän kodas det som en *typkedja*, inte som läget i en viss kommun.
6. **Säkerhet anges per cell:** Hög, Medel eller Låg.
7. **Kodning sker blint mot utfall.** Den som kodar tittar inte på skolornas eller kommunens resultat under kodningen.

---

## Härledda mått

Måtten beräknas från kodningen. Inget av dem slås ihop till en enda poäng.

**Gapet mellan formellt och faktiskt.** Formell kod minus faktisk kod, per nivå och dimension. Ett positivt gap betyder att mer är tilldelat än vad som går att belägga i praktiken.

**[Auktoritetsdjup](/evidens/datamodeller/matt/auktoritetsdjup/).** Måttets fyra kriterier motsvarar fyra celler: juridisk befogenhet (M formellt), utövat handlingsutrymme (M faktiskt), kontroll över resurser (R faktiskt) och initiativ (In faktiskt). Auktoritetsdjupet är den lägsta nivån där minst tre av de fyra har kod 2.

**[Beslutsnärhet](/evidens/datamodeller/matt/beslutsnarhet/).** Representationsdjupet är antalet nivåer mellan de berörda och den lägsta nivån med faktiskt mandat 2. Handlingsutrymmet där beslutet möter de berörda är M faktiskt på den lägsta kodade nivån. Responsfördröjning går sällan att koda från dokument och lämnas som X tills annat underlag finns.

**Samstämmighet mellan dimensionerna.** För varje nivå: på hur många av de sex dimensionerna faktiskt har kod 2? Det visar om mandat, resurser, information och kapacitet följs åt, vilket är kärnan i det rekursiva testet.

**Signatur för nästlad centralisering (H4).** En flagga sätts när mandatet formellt ligger på en lägre nivå men faktiska resurser eller faktiskt initiativ ligger kvar en nivå ovanför. Flaggan är en markering att granska närmare, inte en slutsats.

---

## Arbetsgång

1. **Välj kedja och beslutstyper** och dokumentera valet.
2. **Frys protokollet.** Ange version och datum.
3. **Samla underlag** och registrera varje källa med ID i projektets källregister.
4. **Koda det formella först** för alla celler, därefter det faktiska.
5. **Dubbelkoda minst 20 procent** av cellerna. Redovisa andelen överensstämmande koder och Cohens kappa. En andra kodning gjord av en AI-modell är bara en kontroll av konsekvens, inte en oberoende validering, eftersom modeller kan dela samma felkällor (jfr H11).
6. **Publicera alla celler**, även X, med belägg och säkerhet.

En kodningsmall i tabellform med kolumnerna nedan används för varje kodning:

| Fält | Innehåll |
|---|---|
| kedja | Huvudman eller typkedja |
| tidpunkt | T-1, T0, T1 |
| beslutstyp | B1–B5 |
| nivå | N1–N6 |
| dimension | M, I, R, K, In, A |
| formell_kod | 0, 1, 2, X |
| faktisk_kod | 0, 1, 2, X |
| belägg | Källa-ID och sida eller avsnitt |
| beläggtyp | D1–D6 |
| säkerhet | Hög, Medel, Låg |
| notering | Fritext |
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

| Dal | Celler som visar den |
|---|---|
| Kunskapsdal | I och K faktiskt på N3 och N4, jämförda mellan T0 och T1 |
| Samordningsdal | Förändringar i M och R mellan N2, N3 och N4 |
| Ansvarsdal | A formellt och faktiskt, särskilt gapet mellan dem |
| Legitimitetsdal | Kräver underlag om upplevelser; kodas X om sådant saknas |

---

## Första tillämpningen

Den första tillämpningen bygger på underlag som andra redan har samlat in. Den görs som andrahandsanalys och redovisas som sådan.

- Skolinspektionens kvalitetsgranskningar av huvudmännens styrning, bland annat [*Huvudmannens styrning av grundskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2015/huvudmannens-styrning/slutrapport---huvudmannens-styrning-av-grundskolan.pdf) (2015:01), [*Kommuners styrning av gymnasieskolan*](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2018/kommuners-styrning-av-gymnasieskolan/slutrapport---kommuners-styrning-av-gymnasieskolan---2018.pdf) (2018) och granskningen av [huvudmannens styrning genom delegering och uppföljning](https://www.skolinspektionen.se/globalassets/02-beslut-rapporter-stat/granskningsrapporter/tkg/2021/huvudmannens-styrning/hm-styrning-rapport.pdf) (2021).
- Skolverkets [kartläggning av huvudmäns arbete med den lokala styrningen](https://skolverket.se/download/18.6bfaca41169863e6a65d3cb/1553967992536/pdf396) (2018).
- IFAU:s analys av kommunala skolplaner i [rapport 2014:25](https://www.ifau.se/globalassets/pdf/se/2014/r-2014-25-decentralisering-skolval-och-friskolor.pdf), för T-1.

Granskningarna ger först en typkedja på nationell nivå. Skolinspektionen fattar också beslut per granskad huvudman, så kedjor för enskilda kommuner kan kodas i ett andra steg.

---

## Kända begränsningar

- **Lärar- och elevnivåerna** når man knappt med dokument. Där bygger kodningen på enkäter och granskningar, och många celler blir X.
- **Andrahandsanalys ärver granskningarnas urval och frågor.** Det granskningarna inte frågade om kan inte kodas.
- **Kapacitet och ansvar** kräver mer bedömning än de andra dimensionerna och kommer att ha lägre samstämmighet.
- **Kedjor av olika längd** går inte direkt att jämföra. Auktoritetsdjup anges därför som nivå i kedjan, inte som ett tal att jämföra mellan funktioner.

## Vad som skulle visa att protokollet inte fungerar

- **Låg samstämmighet mellan kodare**, under 0,6 i kappa, innebär att kodboken måste skrivas om.
- **Fler än hälften av de faktiska cellerna kodas X.** Då räcker inte dokumentunderlaget för det protokollet frågar efter.
- **Dimensionerna följs alltid åt.** Då är de sex dimensionerna i praktiken färre, och modellen bör förenklas.

---

## Relaterade hypoteser och mått

**H4** (nästlad centralisering), **C2** (formell decentralisering som otillräckligt mått), **H1** (lokal information kräver faktiskt handlingsutrymme), **H3** (kapacitet), **H10** (representationskedjor), **H23** (ungas röst, via N6). Måtten [auktoritetsdjup](/evidens/datamodeller/matt/auktoritetsdjup/) och [beslutsnärhet](/evidens/datamodeller/matt/beslutsnarhet/) beräknas från protokollet.

---

*Version 0.1, december 2026. Uppdateras när protokollet frysts och när den första kodningen är publicerad.*
