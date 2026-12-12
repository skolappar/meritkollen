# Meritkollen – ditt meritvärde och gymnasievalet

Meritkollen – ditt meritvärde och gymnasievalet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://meritkollen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/meritkollen

> Räkna ut ditt meritvärde, se vilka höjningar som ger mest, kolla behörigheten och förstå hur gymnasieantagningen fungerar.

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

Räkna ut ditt meritvärde, se vilka höjningar som ger mest, kolla behörigheten och förstå hur gymnasieantagningen fungerar.

![Meritkollen – ditt meritvärde och gymnasievalet](https://www.skolappar.org/images/cbe67ecca6a0892bf4f06732d98c368c.png)

**Spela:** https://meritkollen.skolappar.org · **På Skolappar:** [skolappar.org/app/meritkollen](https://www.skolappar.org/app/meritkollen) · öppen källkod (MIT)

## Om appen

Meritkollen tar gymnasievalet som utgångspunkt för matte och samhällskunskap i åk 7–9. Eleven ställer in egna eller påhittade betyg och ser meritvärdet räknas ut steg för steg: de 16 bästa plus moderna språk som 17:e betyg. I Vad händer om …? upptäcker eleven att F → E ger 10 poäng men varje annat steg bara 2,5 och hittar den snabbaste vägen till ett mål. Eleven kollar behörigheten till olika program, lär sig vart de 18 nationella programmen leder och ser i en påhittad antagning varför antagningspoängen ändras varje år. Allt eleven fyller i stannar på enheten.

## Läroplanen

Meritkollen följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Taluppfattning och tals användning:** Metoder för beräkningar med tal i bråk- och decimalform vid överslagsräkning, huvudräkning och skriftlig beräkning. Användning av digitala verktyg vid beräkningar. (MA.7-9.1.5)
- **Matematik, åk 7–9 – Sannolikhet och statistik:** Lägesmått och spridningsmått samt hur de används för bedömning av resultat vid statistiska undersökningar. (MA.7-9.4.4)
- **Matematik, åk 7–9 – Problemlösning:** Strategier för att lösa matematiska problem i olika situationer och inom olika ämnesområden samt värdering av valda strategier och metoder. (MA.7-9.6.1)
- **Samhällskunskap, åk 7–9 – Samhällsresurser och fördelning:** Arbetsmarknadens och arbetslivets förändringar och villkor, till exempel med avseende på lönebildning, arbetsmiljö och arbetsrätt. (SH.7-9.2.4)

## Om Skolappar

Meritkollen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Meritkollen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Stations

1. **Räknaren** – set your own (or invented) grades with steppers and see the meritvärde, the sum per
   grade and the mean per subject live. Challenge: grade values, a 16-grade card, the 17th grade
   (modern language), mean per subject, which meritvärde is impossible, a Kluring.
2. **Vad händer om …?** – predict first, then raise and lower grades; each + shows what the next step
   gives (+10 for F → E, +2,5 otherwise). Challenge: the value of a raise, which raise gives most,
   reach a target with as few raises as possible (on the board), how many steps at least.
3. **Behörig?** – toggle subjects between passed and F and see which programmes you are eligible for,
   with the reasoning step by step. Challenge: six invented grade cards, choose every programme group.
4. **Programmen** – the 18 national programmes (6 högskoleförberedande, 12 yrkesprogram) and what they
   lead to. Challenge: sort programmes, match jobs and further studies, facts.
5. **Antagningen** – an invented school: places, applicants and your meritvärde on sliders; the dot
   plot shows who gets in and the admission score. Challenge: admission score, will you get in,
   median, mean, why last year's score is not a requirement, how to rank your choices.
6. **Slutquiz** – 8 of 26 questions, an explanation for every wrong answer, misses come back once.

Every station ends with "Det här kan du nu". Wrong answers get an explanation of that mistake; a missed
task comes back once at the end of the round.

## Facts (source: Skolverket and gymnasieantagningen)

- Grade values A 20, B 17,5, C 15, D 12,5, E 10, F 0.
- Meritvärde = the 16 best grades (max 320) + modern language as språkval as a 17th grade (max 340).
- Yrkesprogram: pass in Swedish/Swedish as a second language, English, mathematics + at least 5 other subjects.
- Högskoleförberedande: the same three + at least 9 other subjects; Ekonomi, Humanistiska and
  Samhällsvetenskap also need geography, history, religion and social studies among them; Naturvetenskap
  and Teknik biology, physics and chemistry. Estetiska has no specific subjects.
- 18 national programmes, three years each. Eligibility is computed on the 16 subjects in the app.
- All pupils, schools, applicants and admission scores are invented and marked as examples; the app
  links to utbildningsinfo.se and tells the pupil to check their region's gymnasieantagning.

## Privacy

Nothing leaves the device. The grades in Räknaren are kept in `localStorage` (the app says so, with a
"Rensa" button); stars and the sound setting too. Play data via Skolappar's `kotten.js` snippet only
(`round_start`, `level`, `hint`, `round_done`, `sound_off`).

## Files

`index.html` (screens, teacher info), `app.js` (content and stations), `core.js` (the starter's engine,
unchanged), `style.css`, `icon.svg`, `manifest.webmanifest`, `card.png` (catalogue card).

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
