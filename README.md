# Volymverkstan

Volymverkstan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://volymverkstan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/volymverkstan

> Volym och area för åk 7–9: bygg rätblock av kuber, byt enheter mellan liter och dm³, räkna prisma, cylinder, kon och klot, skala och överslag.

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

Volym och area för åk 7–9: bygg rätblock av kuber, byt enheter mellan liter och dm³, räkna prisma, cylinder, kon och klot, skala och överslag.

![Volymverkstan](https://www.skolappar.org/images/2cd5807a949a0fcaefc9dffc8c75ad96.png)

**Spela:** https://volymverkstan.skolappar.org · **På Skolappar:** [skolappar.org/app/volymverkstan](https://www.skolappar.org/app/volymverkstan) · öppen källkod (MIT)

## Om appen

Volymverkstan tränar volym, area och enhetsbyten i matematik för åk 7–9. Du bygger rätblock av centimeterkuber och ser att volym är basyta gånger höjd, och räknar begränsningsarea. I Enhetstrappan delar du en liter i kubikcentimeter och flyttar kommat mellan m³, dm³, liter, dl, cl och ml, och mellan m², dm², cm² och mm². Du bygger prismor och cylindrar till en given volym, gissar först och häller sedan för att se att tre koner fyller en cylinder och att klotet fyller två tredjedelar. Du förstorar en kub i skala och ser att arean växer med k² och volymen med k³, gör överslag och avgör vad som är rimligt. Efter ett fel visas varför, och ett slutquiz knyter ihop allt.

## Läroplanen

Volymverkstan följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Taluppfattning och tals användning:** Rimlighetsbedömning vid uppskattningar och beräkningar. (MA.7-9.1.6)
- **Matematik, åk 7–9 – Geometri:** Metoder för beräkning av area, omkrets och volym hos geometriska objekt, samt enhetsbyten i samband med detta. (MA.7-9.3.2)
- **Matematik, åk 7–9 – Geometri:** Skala vid förminskning och förstoring av två- och tredimensionella objekt. (MA.7-9.3.4)

## Om Skolappar

Volymverkstan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Volymverkstan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Stationerna

Varje station börjar med en modell att utforska och fortsätter med en utmaning på 6 uppgifter
(quizet 8). Uppgifterna slumpas. Efter ett fel visas varför, efter två fel hela lösningen, och en
missad uppgift kommer tillbaka i ny form senare i omgången.

1. **Kubbygget** – bygg rätblock av centimeterkuber: volym = basyta · höjd, begränsningsarea.
2. **Enhetstrappan** – dela en liter i kubikcentimeter, flytta sedan kommat mellan m³, dm³ = liter,
   dl, cl, ml = cm³ och areaenheterna m², dm², cm², mm².
3. **Basyta × höjd** – prisma och cylinder: bygg till en given volym, räkna och välj.
4. **Kon och klot** – gissa först, häll sedan: tre koner fyller cylindern, klotet fyller två tredjedelar.
5. **Skala** – förstora en kub: längd ×k, area ×k², volym ×k³; modeller och ritningar i skala.
6. **Uppskatta** – överslag på en logaritmisk skala, och rimligt eller orimligt.
7. **Quiz** – åtta blandade frågor ur en bank på 30 (några kombinerar skala, volym och enhetsbyte), med förklaring till varje fel svar.

## Så lär sig eleven

- **Gissa först:** Kubbygget, Enhetstrappan, Basyta × höjd och Skala börjar med en fråga – sedan visar
  modellen svaret och eleven utforskar själv. Kon och klot gissar och häller i uppgifterna.
- **Löst exempel:** varje station har ett uträknat exempel steg för steg att öppna vid behov.
- **Klar:** en station är klar efter 4 rätt i rad på första försöket; det syns under uppgifterna och
  med ✓ Klar på startsidan.
- **Prata om det:** resultatet avslutas med en fråga att diskutera i klassen.

## Integritet

Inget konto, ingen reklam. Stjärnor och ljudval sparas bara på enheten (`localStorage`).
Skolappars kodsnutt `kotten.js` räknar anonymt hur appen används (`round_start`, `level`, `hint`,
`round_done`, `sound_off`).

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
