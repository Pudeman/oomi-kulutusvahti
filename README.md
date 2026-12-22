# Kulutusvahti

iPhonelle asennettava verkkosovellus, joka näyttää Suomen varttikohtaisen spot-hinnan ja vertaa sitä kuluvan kuukauden julkaistujen varttihintojen aritmeettiseen keskiarvoon.

## Julkaisu GitHub Pagesilla

Avaa repositoryn **Settings → Pages** ja valitse **Build and deployment → Source: GitHub Actions**. Tämän repositorion workflow julkaisee sivun automaattisesti, kun Pages on otettu käyttöön.

## Asennus iPhoneen

Avaa julkaistu Pages-osoite Safarissa → Jaa → Lisää Koti-valikkoon.

## Laskenta ja rajaukset

- Lähde: Volton Public Data API: https://public-data.volton.energy/v1/day-ahead-spot-fi/
- API:n hinta EUR/MWh muunnetaan sentiksi/kWh jakamalla kymmenellä.
- Näyttöhintaan lisätään 25,5 % ALV.
- Kuukausivertailu on kaikkien kuluvan kuukauden saatavilla olevien varttihintojen tavallinen keskiarvo.
- Tämä ei ole minkään sähkönmyyjän virallinen laskutuslaskenta eikä asiakkaan kulutuksella painotettu keskihinta. Sovellus ei hae mittaus- tai kulutustietoja.
- Päivitys tapahtuu viiden minuutin välein sovelluksen ollessa näkyvissä; iOS ei takaa taustapäivitystä.

Hintatiedot: Volton Public Data API.