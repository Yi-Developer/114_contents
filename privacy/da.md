# Privatlivspolitik

Senest opdateret: 12. november 2026

Denne politik forklarer, hvilke data appen ”114” (Koranen med analyse ord for ord) behandler, hvorfor, og hvordan du kan styre det. Jeg udvikler og vedligeholder appen alene, så ”jeg” i denne tekst betyder udvikleren.

## Uden konto

Appen virker uden login. Bogmærker, gemte ord, dit læsested og dine læsefremskridt samt indstillinger gemmes kun på din enhed. Jeg modtager dem ikke.

## Login med Google

Hvis du logger ind med Google, modtager jeg dit navn, din e-mailadresse, dit profilbillede og dit konto-id via [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Jeg bruger dem til at vise din profil og synkronisere dine data mellem enheder.

## Synkronisering

Når du er logget ind, sendes følgende til min server ([Cloudflare](https://www.cloudflare.com/privacypolicy/)) og gemmes der: bogmærker, gemte ord, læsested og læsefremskridt samt dine chats med AI-assistenten og din spørgsmålshistorik. Så er dine data sikre og tilgængelige på alle dine enheder. Når du logger ud, gemmes dine data først på serveren og fjernes derefter fra telefonen.

## AI-assistent (Premium)

Dit spørgsmål, de tidligere beskeder i den pågældende chat, teksten i det vers eller ord, du spørger om, og appens sprog sendes til min server og derfra til en tjeneste med kunstig intelligens for at få et svar. Skriv venligst ikke personlige oplysninger i dine spørgsmål. Antallet af spørgsmål pr. dag tælles af hensyn til grænsen i dit abonnement.

## Køb

Abonnementer håndteres af [Google Play](https://play.google.com/about/play-terms/). [Google](https://policies.google.com/privacy) behandler dine betalingsoplysninger; jeg ser dem aldrig. Min server modtager købsoplysninger fra appen (produkt-id og købstoken) for at bekræfte abonnementet hos Google og slå Premium til.

## Udenadslære og tilstanden ”Udenad”

I afsnittet Udenadslære gemmes dine fremskridt (hvilke suraer du lærer, tilstanden og procenten) kun på din enhed og sendes ikke til serveren. Tilstanden ”Saml verset” overfører ingen data.

I tilstanden ”Udenad” lytter appen til, at du reciterer en sura udenad, og sammenligner den med teksten. Det kræver mikrofonen: appen beder om tilladelse, første gang du slår tilstanden til, og mikrofonen er kun aktiv under kontrollen. Din stemme gemmes ikke og sendes ikke til mig.

- Hvis du har downloadet genkendelsesmodellen (knap i tilstanden ”Udenad”, ca. 60 MB), genkendes recitationen direkte på din telefon, uden internet. Modellen er whisper-base-ar-quran fra Tarteel AI (Apache-2.0-licens); den downloades fra [Hugging Face](https://huggingface.co/privacy).
- Indtil modellen er downloadet, bruges telefonens indbyggede talegenkendelse (Google på Android, Apple på iPhone). Den kan sende lyd til sin virksomheds servere efter den virksomheds regler: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Downloadede tekster og lyd

- Tekster i brugerfladen, ordoversættelser og dette dokument downloades fra [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- Verslyd hentes fra [everyayah.com](https://everyayah.com); suraernes lyd og listen over recitatorer kommer fra [mp3quran.net](https://mp3quran.net).
- Genkendelsesmodellen til tilstanden ”Udenad” kommer fra [Hugging Face](https://huggingface.co/privacy), kun hvis du downloader den.

Disse tjenester ser din IP-adresse, som ethvert websted, du åbner. Jeg deler ingen andre oplysninger om dig med dem.

## Det gør jeg ikke

- Jeg viser ikke reklamer og bruger ikke annonce-id'er.
- Jeg sælger ikke dine data og deler dem ikke til markedsføring.
- Jeg beder ikke om adgang til dine kontakter, dit kamera eller din placering. Mikrofonen bruges kun til tilstanden ”Udenad” og kun med din tilladelse.

## Opbevaring og sletning

Data på min server opbevares, så længe du har en konto. Du kan slette din konto i profilen: dine data på serveren (synkroniseringsdata, Premium-status, tællere) og selve kontoen slettes. Data, der kun er gemt på din enhed, fjernes, når du afinstallerer appen.

## Ændringer

Hvis denne politik ændres, vises den nye version i appen, og datoen øverst opdateres.

## Kontakt

Spørgsmål om dine data: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Se også [Brugsvilkårene](terms).
