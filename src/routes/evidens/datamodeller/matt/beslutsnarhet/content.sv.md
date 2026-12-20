# Beslutsnärhet

**Status: föreslagen / ännu inte validerad.** Det här måttet definieras här som ett arbetsramverk för framtida datainsamling — det har ännu inte beräknats för något svenskt fall med verklig data. Behandla det som en specifikation, inte ett resultat.

*Representationsdjup och handlingsutrymme beräknas numera från protokollet [Mandatkedjan](/evidens/datamodeller/matt/mandatkedjan/). Responsfördröjning kräver annat underlag.*

---

## Vad mäter det?

Det faktiska avståndet mellan ett beslut och de personer som berörs av det — till skillnad från jurisdiktionsstorlek, administrativ nivå eller formellt ansvar, varav ingen tillförlitligt indikerar hur nära ett beslut faktiskt sitter dem det påverkar.

## Varför mäta det?

Det här är den enskilt högst prioriterade evidensluckan identifierad i korpuset (se **[Vad vi inte vet](/evidens/syntes/okanda/)**). Nästan varje fall i det här projektet beror på att skilja *formell* decentralisering från *faktisk* beslutsnärhet, men den distinktionen har hittills argumenterats kvalitativt, fall för fall, snarare än mätts konsekvent. Utan ett fungerande mått förblir påståenden som "S1 minskade demokratisk närhet" eller "S2 nådde inte effektiv lokal autonomi" övertygande berättelser snarare än jämförbara, falsifierbara mätningar.

## Konceptuell definition

Beslutsnärheten är låg när många institutionella eller representativa lager skiljer en berörd person från aktören som faktiskt fattar det relevanta beslutet, och hög när få lager skiljer dem — men det är inte enkelt "avstånd i kilometer" eller "antal administrativa nivåer". Ett beslut fattat av ett folkvalt lokalt fullmäktige två administrativa lager bort kan ha högre närhet än ett beslut nominellt delegerat till ett "lokalt" organ vars uppdrag, budget och personal helt kontrolleras av en avlägsen huvudman (jämför **[S1:s korrigering med lokala organ](/evidens/fall/sverige/kommunsammanslagningar/)**, där formell närhet ökade men kommunfullmäktige behöll den yttersta kontrollen).

## Föreslagen operationell definition

En sammansatt indikator byggd av minst tre komponenter, utvärderad per beslutstyp snarare än per jurisdiktion som helhet:

1. **Representationsdjup** — antal institutionella lager mellan den berörda personen och den slutliga beslutsfattaren (t.ex. medborgare → stadsdel → kommunfullmäktige → nämnd → tjänsteperson).
2. **Handlingsutrymme vid kontaktpunkten** — hur mycket genuint beslutsutrymme som finns på den nivå som är närmast den berörda personen, i motsats till att den nivån bara genomför ett beslut fattat någon annanstans.
3. **Responsfördröjning** — hur lång tid det tar för ett lokalt observerat problem att nå en beslutsfattare med befogenhet att agera på det.

## Enheter

Ännu inte standardiserade. Representationsdjup är ett enkelt heltalsvärde; handlingsutrymme och responsfördröjning skulle behöva egna delskalor, vilket i sig är en öppen metodologisk fråga.

## Datakällor (föreslagna)

Formella organisationsscheman och delegeringsregler (för representationsdjup); budget- och bemanningsdata vid kontaktpunkten (för handlingsutrymme); ärendehanterings- eller klagomålshanteringstider (för responsfördröjning). Svensk kommunal och regional organisationsdokumentation är troligen den mest tillgängliga utgångspunkten.

## Kända begränsningar

- De tre komponenterna kombineras kanske inte linjärt, och deras relativa vikter är okända.
- Representationsdjup är den enklaste komponenten att mäta och den minst informativa på egen hand — se S1-exemplet med lokala organ ovan.
- Handlingsutrymme är svårt att observera direkt och kan kräva fall-för-fall kvalitativ kodning snarare än en enkel numerisk skala, åtminstone inledningsvis.

## Illustrativt (ännu ej uppmätt) exempel

**[Fall S1](/evidens/fall/sverige/kommunsammanslagningar/)** ger det tydligaste illustrativa fallet för varför det här måttet behövs: formellt representationsdjup förändrades tydligt (225 000 → 42 000 förtroendevalda), men den **faktiska** närhetsförändringen är svårare att fastställa, eftersom 1979 års reform med lokala organ delvis återställde närhet för vissa funktioner samtidigt som fullmäktiges yttersta kontroll förblev intakt. Ett fungerande beslutsnärhetsmått skulle låta det här uttryckas som ett tal, eller åtminstone en kodad kvalitativ skala, snarare än enbart en berättelse.

## Relaterade hypoteser

**H10** (representationskedjor och signaltrohet), **H4** (nästlad centralisering), **H1** (lokal informationsanvändning).

## Relaterade GAE-koncept

**GAE III** (Observerbarhets-demokratikopplingen) ger en formell behandling av representationskedjeförsvagning som det här måttet bygger på som ett [IP]-tolkningsramverk, inte som ett redan validerat empiriskt instrument.

---

*Den här sidan uppdateras när ett första dataset finns. Fram tills dess, behandla påståenden om "beslutsnärhet" på andra ställen på webbplatsen som kvalitativa bedömningar på fallnivå, inte mätningar från det här ramverket.*
