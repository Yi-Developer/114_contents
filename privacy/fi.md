# Tietosuojakäytäntö

Päivitetty viimeksi: 12. marraskuuta 2026

Tämä käytäntö kertoo, mitä tietoja sovellus ”114” (Koraani sana sanalta analysoituna) käsittelee, miksi ja miten voit hallita sitä. Kehitän ja ylläpidän sovellusta yksin, joten ”minä” tarkoittaa tässä tekstissä kehittäjää.

## Ilman tiliä

Sovellus toimii ilman kirjautumista. Kirjanmerkit, tallennetut sanat, lukukohta ja edistyminen sekä asetukset tallennetaan vain laitteellesi. En saa niitä.

## Kirjautuminen Google-tilillä

Jos kirjaudut Google-tilillä, saan nimesi, sähköpostiosoitteesi, profiilikuvasi ja tilitunnuksesi [Firebase Authentication](https://firebase.google.com/support/privacy) -palvelun (Google) kautta. Käytän niitä profiilisi näyttämiseen ja tietojesi synkronointiin laitteiden välillä.

## Synkronointi

Kirjautumisen jälkeen palvelimelleni ([Cloudflare](https://www.cloudflare.com/privacypolicy/)) lähetetään ja sinne tallennetaan seuraavat tiedot: kirjanmerkit, tallennetut sanat, lukukohta ja edistyminen sekä keskustelusi tekoälyavustajan kanssa ja kysymyshistoriasi. Näin tietosi ovat turvassa ja käytettävissä kaikilla laitteillasi. Kun kirjaudut ulos, tietosi tallennetaan ensin palvelimelle ja poistetaan sitten puhelimesta.

## Tekoälyavustaja (Premium)

Kysymyksesi, kyseisen keskustelun aiemmat viestit, sen jakeen tai sanan teksti, josta kysyt, ja sovelluksen kieli lähetetään palvelimelleni ja sieltä tekoälypalveluun vastauksen saamiseksi. Älä kirjoita kysymyksiisi henkilötietoja. Päivittäisten kysymysten määrä lasketaan tilauksesi rajaa varten.

## Ostot

Tilaukset hoitaa [Google Play](https://play.google.com/about/play-terms/). Maksutietosi käsittelee [Google](https://policies.google.com/privacy); minä en näe niitä koskaan. Palvelimeni saa sovellukselta ostotiedot (tuotetunnuksen ja ostotunnisteen), jotta se voi tarkistaa tilauksen Googlelta ja ottaa Premiumin käyttöön.

## Ulkoa opettelu ja tila ”Ulkoa”

Osiossa Ulkoa opettelu edistymisesi (mitä suuria opettelet, tila ja prosentti) tallennetaan vain laitteellesi eikä sitä lähetetä palvelimelle. Tila ”Kokoa jae” ei siirrä mitään tietoja.

Tilassa ”Ulkoa” sovellus kuuntelee, kun resitoit suuran ulkomuistista, ja vertaa sitä tekstiin. Tähän tarvitaan mikrofonia: sovellus pyytää lupaa, kun otat tilan käyttöön ensimmäisen kerran, ja mikrofoni toimii vain tarkistuksen aikana. Ääntäsi ei tallenneta eikä lähetetä minulle.

- Jos olet ladannut tunnistusmallin (painike tilassa ”Ulkoa”, noin 60 Mt), resitointi tunnistetaan suoraan puhelimessasi ilman internetiä. Malli on Tarteel AI:n whisper-base-ar-quran (Apache-2.0-lisenssi); se ladataan [Hugging Face](https://huggingface.co/privacy) -palvelusta.
- Kunnes malli on ladattu, käytetään puhelimen omaa puheentunnistusta (Androidissa Google, iPhonessa Apple). Se voi lähettää ääntä yhtiönsä palvelimille kyseisen yhtiön sääntöjen mukaisesti: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Ladattavat tekstit ja ääni

- Käyttöliittymän tekstit, sanojen käännökset ja tämä asiakirja ladataan [GitHubista](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- Jakeiden ääni ladataan osoitteesta [everyayah.com](https://everyayah.com); suurien ääni ja resitoijien luettelo tulevat osoitteesta [mp3quran.net](https://mp3quran.net).
- Tilan ”Ulkoa” tunnistusmalli tulee [Hugging Face](https://huggingface.co/privacy) -palvelusta vain, jos lataat sen.

Nämä palvelut näkevät IP-osoitteesi, kuten mikä tahansa avaamasi verkkosivusto. En jaa niille mitään muita tietoja sinusta.

## Mitä en tee

- En näytä mainoksia enkä käytä mainostunnisteita.
- En myy tietojasi enkä jaa niitä markkinointiin.
- En pyydä pääsyä yhteystietoihisi, kameraasi tai sijaintiisi. Mikrofonia käytetään vain tilassa ”Ulkoa” ja vain luvallasi.

## Säilytys ja poistaminen

Palvelimellani olevia tietoja säilytetään niin kauan kuin sinulla on tili. Voit poistaa tilisi profiilissa: palvelimella olevat tietosi (synkronointitiedot, Premiumin tila, laskurit) ja itse tili poistetaan. Vain laitteellesi tallennetut tiedot poistuvat, kun poistat sovelluksen.

## Muutokset

Jos tämä käytäntö muuttuu, uusi versio ilmestyy sovellukseen ja yläreunan päivämäärä päivitetään.

## Yhteystiedot

Kysymykset tiedoistasi: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Katso myös [Käyttöehdot](terms).
