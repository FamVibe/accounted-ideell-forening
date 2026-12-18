---
name: ideell-forening
description: Bokför en ideell förening rätt, till exempel en idrottsförening, kulturförening eller intresseförening. Avgör om föreningen är bokföringsskyldig och allmännyttig, om försäljning, lotterier, sponsring och idrott är skattefria och momsfria, hur medlemsavgifter, bidrag och gåvor bokförs på Accounteds konton, när arvoden kräver arbetsgivaravgifter, och hur året avslutas med förenklat årsbokslut och Inkomstdeklaration 3. Använd när företaget i Accounted är en ideell förening, eller när någon nämner förening, kassör, årsmöte, medlemsavgift, aktivitetsstöd, lagkassa, lotteri eller INK3.
title: Bokföring för ideella föreningar
kind: knowledge
author: XRay89
industries: []
language: sv
---

# Bokföring för ideella föreningar

## 1. När skillen ska användas

Ladda den här skillen när företaget i Accounted har formen ideell förening (`entity_type` är
`ideell_forening` i `accounted_get_agent_briefing`), eller när någon frågar om en förenings
bokföring. Typiska tecken:

- Bankrader med medlemsavgifter, aktivitetsstöd från kommunen, bidrag från ett förbund,
  Swish från loppis, fika, lotterier eller cuper.
- Ord som kassör, styrelse, årsmöte, revisor, lagkassa, stadgar och verksamhetsår.
- Frågor om föreningen måste betala skatt eller ta ut moms.

En ideell förening skiljer sig från ett företag på tre sätt som påverkar nästan varje
verifikation:

1. Den har medlemmar men inga ägare. Pengar mellan föreningen och en medlem är aldrig ett
   eget uttag eller en egen insättning.
2. En allmännyttig förening betalar ofta varken inkomstskatt eller moms på det mesta den
   gör. Det beror på föreningen och på verksamheten, inte på vilket konto pengarna hamnar på.
3. BAS-kontoplanen saknar standardkonton för medlemsavgifter, gåvor och bidrag till den
   ideella verksamheten. Accounted har egna konton för det (avsnitt 6).

För allmän moms, se `swedish-vat`. För lön och arbetsgivardeklaration, se `swedish-payroll`.
För vanlig kontering, se `swedish-daily-bookkeeping`.

## 2. Frågor att ställa innan något bokförs

Svaren avgör hur allt annat ska bokföras. Fråga en gång och spara svaret med
`accounted_remember_fact`, så behöver kassören inte svara igen.

1. Är föreningen allmännyttig, det vill säga uppfyller den de fyra kraven i avsnitt 4? Fråga
   om Skatteverket har bedömt det, och läs stadgarna om de finns som underlag.
2. Är föreningen registrerad för moms, som arbetsgivare eller för F-skatt?
3. Använder föreningen kontantmetoden eller faktureringsmetoden? Accounted använder
   faktureringsmetoden som standard för föreningar.
4. Har föreningen lagkassor, sektioner eller lag med egna pengar?

Gissa aldrig att en förening är allmännyttig. Om svaret är oklart: säg det, bokför med
den försiktiga tolkningen och flagga för styrelsen eller revisorn (avsnitt 10).

## 3. Är föreningen bokföringsskyldig?

En ideell förening är bokföringsskyldig enligt bokföringslagen (2 kap. 2 § BFL) om något
av följande gäller:

- värdet av föreningens tillgångar är mer än 1,5 miljoner kronor
- föreningen bedriver näringsverksamhet
- föreningen är moderföretag i en koncern

Även om inget av detta gäller kan stadgarna kräva bokföring. Bokföringsnämnden rekommenderar
att en förening som är osäker utgår från att den är bokföringsskyldig. Den som använder
Accounted gör det redan, så skillen utgår från att bokföringen ska följa bokföringslagen.

Två saker som ofta missas:

- En lagkassa ska alltid bokföras i föreningens bokföring, även när ett lag samlar in och
  bestämmer över pengarna. Använd gärna ett eget konto eller en dimension per lag.
- En förening kan vara skattskyldig även om den inte är bokföringsskyldig.

## 4. Skatt: allmännyttig eller inte

En ideell förening är som huvudregel skattskyldig för alla sina inkomster. Den blir
inskränkt skattskyldig, och slipper skatt på det mesta, om den uppfyller alla fyra kraven i
7 kap. 7–13 §§ inkomstskattelagen (IL):

| Krav | Vad det betyder |
| --- | --- |
| Ändamålskravet | Föreningen har ett allmännyttigt ändamål, till exempel idrott, kultur, social hjälpverksamhet eller utbildning |
| Verksamhetskravet | Minst 90 procent av verksamheten är allmännyttig |
| Fullföljdskravet | Minst 75 procent av inkomsterna går till den allmännyttiga verksamheten |
| Öppenhetskravet | Föreningen tar in medlemmar öppet och vägrar inte någon utan särskilda skäl |

### 4.1 Vilka inkomster är skattefria för en allmännyttig förening

- Medlemsavgifter, gåvor och bidrag.
- Inkomst av näringsverksamhet som till huvudsaklig del, ungefär 70–80 procent, kommer från
  verksamhet som har naturlig anknytning till ändamålet eller som av hävd används för att
  finansiera ideellt arbete.
- Skatteverket räknar till exempel med de här hävdvunna finansieringskällorna:
  - bingo och andra lotterier
  - reklam på spelardräkter, arenor, hemsidor och i program
  - försäljningskampanjer
  - fester och loppmarknader
  - funktionärsuppdrag vid kultur- och idrottsevenemang, om evenemanget ordnas av en
    allmännyttig förening eller av ett bolag som en sådan förening äger

Allt räknas inte. Rockkonserter i en idrottsförening och bingo som föreningen inte själv
driver har till exempel bedömts som skattepliktiga i rättspraxis. En verksamhet som drivs
stadigvarande och i samma form som ett vanligt företag är också ofta skattepliktig. Om en
inkomst inte tydligt passar in: flagga den i stället för att bokföra den som skattefri.

### 4.2 När föreningen har skattepliktiga inkomster

En allmännyttig förening som har skattepliktig inkomst får ett grundavdrag på 15 000 kronor.
En förening som inte uppfyller alla fyra kraven är skattskyldig för sina inkomster enligt de
vanliga reglerna. Bokför dem som vanligt och flagga föreningen för styrelsen eller en
rådgivare (avsnitt 10).

## 5. Moms

En ideell förening är momsbefriad om den inte ska betala inkomstskatt. Den slipper också
moms om den har en årsomsättning på högst 120 000 kronor under ett kalenderår och inte har
haft mer under något av de två föregående kalenderåren. En momsbefriad förening ska inte
ta ut moms på det den säljer och får inte heller dra av moms på det den köper.

Det betyder i praktiken:

- **Allmännyttig förening:** den verksamhet som är skattefri är också momsfri (4 kap. 6 §
  mervärdesskattelagen, ML). Bokför försäljningen utan moms och hela beloppet på kostnaderna,
  momsen inräknad.
- **Idrott:** att ge någon tillfälle att utöva idrott eller se på idrott är momsfritt när en
  allmännyttig ideell förening, staten eller en kommun gör det (10 kap. 28–29 §§ ML).
  Startavgifter, träningsavgifter och entré till matcher hör hit.
- **Sponsring:** ett rent bidrag utan motprestation är aldrig moms. Om föreningen ger
  reklam i utbyte är det en tjänst. En allmännyttig förening tar ändå inte ut moms, eftersom
  reklam är en hävdvunnen finansieringskälla. En förening som inte är allmännyttig och säljer
  för mer än 120 000 kronor om året ska ta ut 25 procent moms på reklamen.
- **Inköp från utlandet:** en förening kan behöva registrera sig för moms om den köper varor
  eller tjänster från ett företag i ett annat land, till exempel annonser på sociala medier
  eller program som betalas med kort. Fråga om föreningen är momsregistrerad, och flagga
  sådana inköp om den inte är det.

Om föreningen är momsregistrerad ska den lämna momsdeklarationer även när den inte har sålt
något.

## 6. Konton i Accounted

BAS-kontoplanen har inga standardkonton för medlemsavgifter, gåvor och bidrag till den
ideella verksamheten. Accounted löser det så här för ideella föreningar, och de här kontona
styr var beloppen hamnar i det förenklade årsbokslutet:

| Händelse | Konto | Hamnar under i årsbokslutet |
| --- | --- | --- |
| Medlemsavgifter | 3901 Medlemsavgifter | Medlemsavgifter |
| Övriga intäkter från verksamheten, till exempel deltagaravgifter och startavgifter | 3902–3909, lägg upp efter behov | Övriga verksamhetsintäkter |
| Försäljning av fika, loppis, lotter och reklam | 3004 Försäljning inom Sverige, momsfri (eller 30xx–37xx) | Försäljningsintäkter |
| Bidrag från staten | 3985 Erhållna statliga bidrag | Gåvor och bidrag |
| Bidrag från kommunen, till exempel aktivitetsstöd | 3987 Erhållna kommunala bidrag | Gåvor och bidrag |
| Övriga bidrag, till exempel från förbund och stiftelser | 3989 Övriga erhållna bidrag | Gåvor och bidrag |
| Bidrag som föreningen lämnar till andra | 67xx | Verksamhetskostnader |
| Skuld till eller fordran på en medlem, till exempel ett utlägg | 2890 Övriga kortfristiga skulder | Övriga skulder |
| Årets resultat | 2069 Årets resultat | Eget kapital |

Kontrollera med `accounted_list_accounts` att kontot finns. Saknas ett konto: föreslå det
med `accounted_create_account` och låt kassören godkänna. Använd inte 38xx för bidrag, även om
äldre förbundskontoplaner gör det. I Accounted räknas 3800–3899 som aktiverat arbete för egen
räkning.

Moms: i en momsbefriad förening har försäljningsraderna ingen moms, och ingen ingående moms
dras av på kostnaderna.

## 7. Vanliga händelser

Alla exempel gäller en allmännyttig förening som inte är momsregistrerad. Inget bokförs
förrän kassören har godkänt verifikationen.

**Medlemsavgift via Swish, 300 kronor**
Debet 1930 Bank 300, kredit 3901 Medlemsavgifter 300. Spara Swish-rapporten eller
medlemslistan som underlag.

**Aktivitetsstöd från kommunen, 15 000 kronor**
Debet 1930 Bank 15 000, kredit 3987 Erhållna kommunala bidrag 15 000. Underlag:
kommunens beslut eller utbetalningsavi.

**Fika och loppis, 4 200 kronor**
Debet 1930 Bank (eller 1910 Kassa) 4 200, kredit 3004 Försäljning inom Sverige, momsfri
4 200. Underlag: en kassarapport med datum och försäljning, helst signerad av två personer.
Föreningen behöver inget kassaregister om den bara har skattefri försäljning.

**Lotteri**
En ideell förening behöver i de flesta fall registrera lotteriet hos kommunen
(registreringslotteri enligt spellagen). Registreringen gäller högst fem år, och lotterierna
får under den tiden omsätta högst 33 och 1/3 prisbasbelopp. Vissa små lotterier, till
exempel vid en egen tillställning med bara varor som vinster, kan under vissa villkor ordnas
utan registrering (3 kap. 5 § spellagen). Fråga kommunen om det är oklart. Bokför lottintäkten
på ett försäljningskonto och vinsterna som kostnad. Spara redovisningen till kommunen.

**Sponsring med reklam på tröjorna, 10 000 kronor**
Debet 1930 Bank 10 000, kredit 30xx (lägg till exempel upp ett konto Reklamintäkter)
10 000. Spara avtalet som underlag. Om föreningen inte är allmännyttig: se avsnitt 5.

**Gåva från en privatperson, 2 000 kronor**
Debet 1930 Bank 2 000, kredit 3989 Övriga erhållna bidrag eller ett eget gåvokonto i
3980–3989 2 000.

**Utlägg som en ledare har betalat, 450 kronor**
Kostnaden bokförs mot 2890 när kvittot kommer in, och 2890 mot 1930 när föreningen betalar
tillbaka. Be om kvittot som underlag. Saknas det, gör en egen verifikation enligt
`swedish-daily-bookkeeping`.

**Lagkassa**
Bokför lagets intäkter och kostnader i föreningens bokföring, gärna med en dimension per lag
så att varje lag kan se sitt saldo.

## 8. Arvoden och ersättningar

- Om föreningen betalar 1 000 kronor eller mer per år till en person för arbete ska den
  vanligtvis registrera sig som arbetsgivare, lämna arbetsgivardeklaration, dra skatt och
  betala arbetsgivaravgifter. Det gäller till exempel arvode till kassör eller ordförande.
- Under 1 000 kronor per person och år betalas inga arbetsgivaravgifter. Från 100 kronor ska
  ersättningen ändå redovisas, i en kontrolluppgift eller i arbetsgivardeklarationen, inte i
  båda.
- **Idrottsföreningar:** ersättning till en idrottsutövare är fri från arbetsgivaravgifter och
  skatteavdrag så länge den är under ett halvt prisbasbelopp per person och år (2 kap. 19 §
  socialavgiftslagen). För 2026 är gränsen 29 600 kronor. Når ersättningen gränsen ska skatt
  och avgifter betalas på hela beloppet.
  - **Inte skattefri:** ersättningen är skattepliktig för idrottsutövaren, som tar upp den i
    sin egen inkomstdeklaration. Den är inte pensionsgrundande. Säg aldrig att den är
    skattefri, bara att föreningen slipper dra skatt och betala avgifter.
  - **Bara idrottsutövare:** idrottare, tränare, instruktör, lagledare, domare eller linjeman,
    materialförvaltare och tävlingsfunktionär. Inte kanslipersonal, vaktmästare,
    ordningsvakter, kökspersonal, styrelseledamöter eller försäljningspersonal: de får vanlig
    lön med skatt och arbetsgivaravgifter. Det går inte att göra en anställd till
    idrottsutövare för att slippa skatt och avgifter. Har en person båda rollerna, till
    exempel tränare och kanslist, redovisas kansliarbetet som vanlig lön.
  - **Bara idrottsföreningar:** föreningen ska vara allmännyttig, bedriva idrott och uppmuntra
    till regelbunden fysisk aktivitet. Schack-, bridge- och e-sportföreningar uppfyller inte
    kraven.
  - **Redovisas ändå:** antingen i arbetsgivardeklarationen, med beloppet i fält 131 (kontant
    ersättning) och fält 001 (avdragen skatt) som noll, eller på kontrolluppgift KU10 i fält
    031 (ersättningar som inte är underlag för sociala avgifter). Ett av sätten, inte båda.
  - **Kostnadsersättningar** för resor i tjänsten räknas inte in i gränsen, om de inte
    överstiger schablonbeloppen eller den faktiska kostnaden. Ersättning för resor mellan
    bostaden och träning eller match är däremot skattepliktig ersättning och räknas in.

Kostnadsersättningar mot kvitto, till exempel för material, är inte lön. För lön och
arbetsgivardeklaration i övrigt, se `swedish-payroll`.

## 9. Årets slut

### 9.1 Förenklat årsbokslut eller årsbokslut

En förening får avsluta året med ett förenklat årsbokslut om nettoomsättningen normalt är
högst 3 miljoner kronor. För en förening räknas bidrag, gåvor, medlemsavgifter och liknande
intäkter in i nettoomsättningen. Det förenklade årsbokslutet följer Bokföringsnämndens
allmänna råd BFNAR 2010:1, och Accounted gör det i den uppställningen. En förening som
upprättar förenklat årsbokslut får också använda kontantmetoden.

Över 3 miljoner kronor upprättar föreningen ett årsbokslut enligt BFNAR 2017:3 i stället.
Bokföringsnämndens ändringar av årsbokslutsreglerna i BFNAR 2026:1 gäller från räkenskapsår
som börjar efter den 31 december 2026, och de berör inte föreningar som gör förenklat
årsbokslut. Mycket stora föreningar (mer än 50 anställda, 40 miljoner kronor i
balansomslutning eller 80 miljoner kronor i nettoomsättning, enligt de villkor
bokföringslagen anger) upprättar årsredovisning, vilket den här skillen inte täcker.

Årets resultat förs till 2069 och flyttas vid nästa års början. Styrelsen lämnar
årsbokslutet till revisorerna och årsmötet enligt stadgarna.

### 9.2 Inkomstdeklaration 3

En ideell förening ska vanligtvis lämna Inkomstdeklaration 3 (INK3) efter varje
räkenskapsår, även när den är allmännyttig. Accounted tar fram ett underlag med siffrorna att
skriva in i Skatteverkets e-tjänst.

Kontrollera underlaget innan det används:

- Medlemsavgifter på 3901 hamnar i fält 6.1 Medlemsavgifter.
- Gåvor och bidrag ska stå i fält 6.3 Gåvor och bidrag. Underlaget kan lägga bidragskontona
  (3980–3989) under 6.5 Övriga intäkter, eftersom BAS saknar standardkoppling för dem. Flytta
  i så fall beloppet till 6.3 när deklarationen fylls i, och säg det till kassören.

## 10. Flagga för styrelsen eller revisorn

Bokför inte på egen hand, och säg tydligt att någon behöver titta, när:

- det är oklart om föreningen uppfyller alla fyra kraven för att vara allmännyttig
- en inkomst inte tydligt har naturlig anknytning eller är en hävdvunnen finansieringskälla,
  till exempel konserter, uthyrning till utomstående, kurser för allmänheten eller
  caféverksamhet som drivs som ett företag
- föreningen säljer för mer än 120 000 kronor om året och inte är allmännyttig
- föreningen köper tjänster från utlandet och inte är momsregistrerad
- föreningen betalar ut ersättningar nära gränserna i avsnitt 8
- föreningen äger fastigheter eller aktier i bolag
- tillgångarna närmar sig 1,5 miljoner kronor eller nettoomsättningen 3 miljoner kronor

## 11. Arbetsflöde i Accounted

1. Läs `accounted_get_agent_briefing`. Kontrollera att formen är ideell förening och läs
   sparade fakta, till exempel om föreningen är allmännyttig.
2. Ställ de frågor i avsnitt 2 som saknar svar, och spara svaren med `accounted_remember_fact`.
3. Kontrollera kontona med `accounted_list_accounts`. Föreslå saknade konton med
   `accounted_create_account`.
4. Bokför en bankrad med `accounted_categorize_transaction`, eller lägg en verifikation med
   `accounted_create_voucher`. Båda lägger förslaget för godkännande. Förklara kort för
   kassören varför raden är skattefri och momsfri, eller varför den inte är det.
5. Ladda upp underlaget, till exempel en kassarapport eller ett bidragsbeslut, med
   `accounted_upload_document`.
6. Vid årets slut: ta fram det förenklade årsbokslutet och INK3-underlaget i Accounted och
   gå igenom punkterna i avsnitt 9.

## Källor

Kontrollerade i december 2026. Belopp som ändras varje år anges för 2026.

- Bokföringslag (1999:1078), 2 kap. 2 § och 6 kap.: https://www.riksdagen.se/sv/dokument-och-lagar/dokument/svensk-forfattningssamling/bokforingslag-19991078_sfs-1999-1078/
- Skatteverket, Bokföring och kassaregister för ideella föreningar: https://www.skatteverket.se/foreningar/driva/ideellforening/bokforingochkassaregisterforideellaforeningar
- Skatteverket, Villkor för att vara en allmännyttig ideell förening: https://skatteverket.se/foreningar/driva/ideellforening/villkorforattvaraenallmannyttigideellforening.4.70ac421612e2a997f85800029958.html
- Skatteverket, Moms för ideella föreningar: https://www.skatteverket.se/foreningar/driva/ideellforening/moms.4.18e1b10334ebe8bc80003909.html
- Skatteverket, Betala ut ersättning i en ideell förening: https://www.skatteverket.se/skatter/samlingsmenyer/idrottsligverksamhet.4.6f9866931215a607a4f80009169.html
- Skatteverket, Deklarera och betala skatt i en ideell förening: https://www.skatteverket.se/foretagochorganisationer/inkomstdeklaration/deklareraforenforening.4.1927c51b15e7ee438721ff8.html
- Skatteverkets handledning för ideella föreningar, avsnittet om hävdvunna finansieringskällor: https://www.skatteverket.se/download/18.deeebd104898a3a9c80006969
- HFD 2013 ref. 56, försäljning av skänkta varor som hävdvunnen finansieringskälla: https://domstol.se/globalassets/filer/domstol/hogstaforvaltningsdomstolen/2013/hfd-2013-ref.-56.pdf
- Inkomstskattelag (1999:1229), 7 kap. 7–13 §§, och mervärdesskattelag (2023:200), 4 kap. 6 § och 10 kap. 28–29 §§
- Bokföringsnämnden, Ideella föreningar m.fl. – bokföringsskyldighet och hur den löpande bokföringen ska avslutas: https://www.bfn.se/wp-content/uploads/2020/06/bokforingsskyldig-ideell-kons.pdf
- BFNAR 2010:1, förenklat årsbokslut för ideella föreningar: https://www.bfn.se/wp-content/uploads/2020/06/bfnar10-1-grund.pdf
- BFNAR 2026:1, ändringar i BFNAR 2017:3: https://www.bfn.se/wp-content/uploads/bfnar-2026-1.pdf
- BAS, koppling till INK3 med not om konton för medlemsavgifter, gåvor och bidrag: https://www.bas.se/wp-content/uploads/2024/09/INK3_P1-240828.pdf
- Spelinspektionen och kommunerna om registreringslotterier enligt spellagen (2018:1138): https://www.spelinspektionen.se/globalassets/dokument/kommunala-lotterier/information-och-tillsynsvagledning-for-kommunernas-lotterihandlaggare-och-kontrollanter-maj-2023.pdf
- Accounteds öppna källkod för formen ideell förening, kontona 3901 och 3980–3989 i det förenklade årsbokslutet och INK3-underlaget
