# Integritetspolicy

Senast uppdaterad: 12 november 2026

Den här policyn förklarar vilka data appen ”114” (Koranen med analys ord för ord) behandlar, varför, och hur du kan styra det. Jag utvecklar och underhåller appen på egen hand, så ”jag” i den här texten betyder utvecklaren.

## Utan konto

Appen fungerar utan inloggning. Bokmärken, sparade ord, din läsplats och ditt läsförlopp samt inställningar sparas bara på din enhet. Jag får inte del av dem.

## Inloggning med Google

Om du loggar in med Google får jag ditt namn, din e-postadress, din profilbild och ditt konto-ID via [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Jag använder dem för att visa din profil och synkronisera dina data mellan enheter.

## Synkronisering

När du har loggat in skickas följande till min server ([Cloudflare](https://www.cloudflare.com/privacypolicy/)) och sparas där: bokmärken, sparade ord, läsplats och läsförlopp samt dina chattar med AI-assistenten och din frågehistorik. Då är dina data säkra och tillgängliga på alla dina enheter. När du loggar ut sparas dina data först på servern och tas sedan bort från telefonen.

## AI-assistent (Premium)

Din fråga, de tidigare meddelandena i den chatten, texten i den vers eller det ord du frågar om och appens språk skickas till min server och därifrån till en tjänst för artificiell intelligens för att få ett svar. Ta inte med personuppgifter i dina frågor. Antalet frågor per dag räknas för gränsen i din prenumeration.

## Köp

Prenumerationer hanteras av [Google Play](https://play.google.com/about/play-terms/). [Google](https://policies.google.com/privacy) behandlar dina betalningsuppgifter; jag ser dem aldrig. Min server får köpuppgifter från appen (produkt-ID och köptoken) för att verifiera prenumerationen hos Google och aktivera Premium.

## Memorering och läget ”Utantill”

I avsnittet Memorering sparas ditt förlopp (vilka suror du lär dig, läget och procentandelen) bara på din enhet och skickas inte till servern. Läget ”Bygg versen” överför inga data.

I läget ”Utantill” lyssnar appen när du reciterar en sura ur minnet och jämför den med texten. Det kräver mikrofonen: appen ber om tillstånd första gången du slår på läget, och mikrofonen är bara aktiv under kontrollen. Din röst sparas inte och skickas inte till mig.

- Om du har laddat ner igenkänningsmodellen (knapp i läget ”Utantill”, cirka 60 MB) känns recitationen igen direkt på din telefon, utan internet. Modellen är whisper-base-ar-quran från Tarteel AI (Apache-2.0-licens); den laddas ner från [Hugging Face](https://huggingface.co/privacy).
- Tills modellen är nedladdad används telefonens inbyggda taligenkänning (Google på Android, Apple på iPhone). Den kan skicka ljud till sitt företags servrar enligt det företagets regler: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Nedladdade texter och ljud

- Gränssnittstexter, ordöversättningar och det här dokumentet laddas ner från [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- Versljud hämtas från [everyayah.com](https://everyayah.com); surornas ljud och listan över recitatörer kommer från [mp3quran.net](https://mp3quran.net).
- Igenkänningsmodellen för läget ”Utantill” kommer från [Hugging Face](https://huggingface.co/privacy), bara om du laddar ner den.

De här tjänsterna ser din IP-adress, precis som alla webbplatser du öppnar. Jag delar ingen annan information om dig med dem.

## Det jag inte gör

- Jag visar ingen reklam och använder inga annons-ID:n.
- Jag säljer inte dina data och delar dem inte för marknadsföring.
- Jag begär inte åtkomst till dina kontakter, din kamera eller din plats. Mikrofonen används bara för läget ”Utantill” och bara med ditt tillstånd.

## Lagring och radering

Data på min server sparas så länge du har ett konto. Du kan radera ditt konto i profilen: dina data på servern (synkroniseringsdata, Premium-status, räknare) och själva kontot raderas. Data som bara sparas på din enhet tas bort när du avinstallerar appen.

## Ändringar

Om den här policyn ändras visas den nya versionen i appen och datumet högst upp uppdateras.

## Kontakt

Frågor om dina data: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Se även [Användarvillkoren](terms).
