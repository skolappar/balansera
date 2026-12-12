# Balansera

Balansera is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://balansera.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/balansera

> Räkna atomer och ställ in koefficienterna tills reaktionen är balanserad.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Räkna atomer och ställ in koefficienterna tills reaktionen är balanserad.

![Balansera](public/kort.png)

**Spela:** https://balansera.skolappar.org · **På Skolappar:** [skolappar.org/app/balansera](https://www.skolappar.org/app/balansera) · öppen källkod (MIT)

## Om appen

Balansera är ett övningsspel i kemi för åk 7–9. En färdig reaktion visas, till exempel _ H2 + _ O2 → _ H2O, och eleven ändrar talen framför ämnena med − och + tills antalet atomer av varje grundämne är lika stort på båda sidor om pilen. Under reaktionen finns en räknetabell som visar varje grundämne med antal atomer till vänster och till höger – raden blir grön med en bock när den stämmer. Då firar Kotten och eleven går vidare till nästa reaktion.

Appen tränar massans oförstörbarhet och hur en koefficient multiplicerar hela formeln, vilket är momentet i centralt innehåll för kemi åk 7–9: ”Materiens uppbyggnad, kretslopp och oförstörbarhet visualiserat med hjälp av partikelmodeller. Grundämnen, molekyl- och jonföreningar samt hur ämnen omvandlas genom kemiska reaktioner.” (Skolverket, Lgr22.)

Innehållet är 16 riktiga reaktioner (förbränning, rostning, sönderdelning, syra–bas) som kontrollerats maskinellt: varje formel räknas atom för atom, så inget obalanserat eller påhittat exempel kan hamna i appen.

En runda är 5 reaktioner och tar ungefär 5 minuter. Runda 1–2 har två ämnen per sida, därefter upp till fyra. Fel svar kostar ingenting: Kotten pekar i stället på vilket grundämne som inte stämmer och ger en ny chans. Gratis, ingen inloggning, inga annonser, inga länkar ut, inga barnuppgifter.

## Läroplanen

Balansera följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Materiens uppbyggnad, kretslopp och oförstörbarhet visualiserat med hjälp av partikelmodeller. Grundämnen, molekyl- och jonföreningar samt hur ämnen omvandlas genom kemiska reaktioner. Atomer, elektroner och kärnpartiklar. (KE.7-9.1.1)
- **Kemi, åk 7–9 – Systematiska undersökningar och granskning av information:** Sambandet mellan kemiska undersökningar och utvecklingen av begrepp och förklaringsmodeller. De kemiska förklaringsmodellernas historiska framväxt, användbarhet och föränderlighet. (KE.7-9.2.2)

## Om Skolappar

Balansera är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Balansera körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.mjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
