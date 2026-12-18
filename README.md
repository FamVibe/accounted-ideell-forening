# Bokföring för ideella föreningar

**En skill som hjälper Claude att bokföra en ideell förening rätt i Accounted.**

Kassören i en idrottsförening, kulturförening eller intresseförening är sällan
redovisningskonsult. Ändå ska hen veta om fikat på loppisen är skattefritt, om sponsorn ska ha
moms på fakturan, vilket konto aktivitetsstödet ska på och om tränarens arvode kräver
arbetsgivaravgifter. Skillen ger Claude svaren, med källa på varje regel, och lägger
verifikationerna för godkännande i Accounted.

Inget bokförs förrän kassören har godkänt det.

## Det här kan skillen

- **Frågar först:** om föreningen är allmännyttig, momsregistrerad och arbetsgivarregistrerad, och
  sparar svaren så att kassören bara behöver svara en gång.
- **Bokföringsskyldighet:** när en ideell förening måste föra bok enligt bokföringslagen, och
  att lagkassor alltid ska bokföras.
- **Skatt:** de fyra kraven för att vara allmännyttig och vilka inkomster som är skattefria,
  till exempel lotterier, reklam på tröjor, fester och loppmarknader.
- **Moms:** när föreningen är momsbefriad, varför idrott är momsfri, hur sponsring med reklam
  behandlas och när inköp från utlandet kräver momsregistrering.
- **Rätt konton i Accounted:** 3901 Medlemsavgifter, 3985–3989 för bidrag, 3004 för momsfri
  försäljning, 2890 för utlägg och 2069 för årets resultat, så att allt hamnar rätt i det
  förenklade årsbokslutet.
- **Färdig kontering** för medlemsavgifter, aktivitetsstöd, fika och loppis, lotterier,
  sponsring, gåvor, utlägg och lagkassor.
- **Arvoden:** gränsen på 1 000 kronor och den särskilda gränsen för idrottsutövare (29 600
  kronor 2026). Under den slipper föreningen skatteavdrag och arbetsgivaravgifter, men
  ersättningen är skattepliktig för idrottsutövaren, och den gäller inte kansli eller styrelse.
- **Årets slut:** förenklat årsbokslut enligt BFNAR 2010:1, Inkomstdeklaration 3 och en
  varning för att bidragen ska stå i fält 6.3.
- **Vet när den ska stanna:** listar de lägen där styrelsen eller revisorn behöver titta, i
  stället för att gissa.

## Exempel

> **Kassören:** Vi sålde fika för 4 200 kr på loppisen i lördags, och kommunen betalade ut
> 15 000 kr i aktivitetsstöd. Hur bokför jag det?
>
> **Claude med skillen:** Föreningen är allmännyttig, så båda inkomsterna är skattefria och
> ingen moms ska tas ut. Fika och loppis räknas av hävd som finansiering av ideellt arbete, och
> aktivitetsstödet är ett bidrag utan motprestation. Jag har lagt två verifikationer för
> godkännande: 1930 mot 3004 Försäljning inom Sverige, momsfri, 4 200 kr, och 1930 mot 3987
> Erhållna kommunala bidrag, 15 000 kr. Spara kommunens beslut som underlag.

## Kom igång

1. Koppla Accounted i Claude: [accounted.se/docs/api/anslut-claude](https://www.accounted.se/docs/api/anslut-claude).
2. Installera skillen med `npx skills add FamVibe/accounted-ideell-forening`, eller ladda upp
   [`skills/ideell-forening/SKILL.md`](skills/ideell-forening/SKILL.md) som skill i Claude.
3. Fråga som en kassör, till exempel "Hur bokför jag medlemsavgifterna som kom in via Swish?"
   eller "Måste vi betala arbetsgivaravgift för tränarens arvode?"

## Källor

Varje regel i skillen bygger på en källa, och källorna står listade längst ner i
[`SKILL.md`](skills/ideell-forening/SKILL.md): bokföringslagen, inkomstskattelagen,
mervärdesskattelagen, spellagen, Skatteverkets sidor och handledning för ideella föreningar,
Bokföringsnämndens allmänna råd BFNAR 2010:1 och BAS koppling till INK3. Kontona följer hur
Accounted själv hanterar formen ideell förening i sin öppna källkod.

Belopp som ändras varje år, som prisbasbeloppet, gäller 2026.

## Licens

Skillen är öppen källkod under [MIT-licensen](LICENSE). Copyright (c) 2026 Berglin Studio.

Den ersätter inte råd från en revisor eller redovisningskonsult. Stäm av viktiga frågor med
föreningens revisor. Skillen är ett fristående projekt och inte gjord av Accounted.
