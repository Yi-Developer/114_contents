# Pravilnik o zasebnosti

Zadnja posodobitev: 12. november 2026

Ta pravilnik pojasnjuje, katere podatke obdeluje aplikacija »114« (Koran z analizo beseda za besedo), zakaj in kako lahko to upravljate. Aplikacijo razvijam in vzdržujem sam, zato »jaz« v tem besedilu pomeni razvijalca.

## Brez računa

Aplikacija deluje brez prijave. Zaznamki, shranjene besede, mesto in napredek branja ter nastavitve so shranjeni samo v vaši napravi. Jaz jih ne prejmem.

## Prijava z Googlom

Če se prijavite z Googlom, prek storitve [Firebase Authentication](https://firebase.google.com/support/privacy) (Google) prejmem vaše ime, e-poštni naslov, profilno fotografijo in identifikator računa. Uporabljam jih za prikaz vašega profila in sinhronizacijo podatkov med napravami.

## Sinhronizacija

Po prijavi se na moj strežnik ([Cloudflare](https://www.cloudflare.com/privacypolicy/)) pošlje in tam shrani naslednje: zaznamki, shranjene besede, mesto in napredek branja ter vaši klepeti s pomočnikom UI in zgodovina vprašanj. Tako so vaši podatki varni in na voljo v vseh vaših napravah. Ko se odjavite, se podatki najprej shranijo na strežnik in nato odstranijo iz telefona.

## Pomočnik UI (Premium)

Vaše vprašanje, prejšnja sporočila tega klepeta, besedilo ajeta ali besede, o kateri sprašujete, in jezik aplikacije se pošljejo na moj strežnik in od tam storitvi umetne inteligence, da prejmete odgovor. Prosim, da v vprašanja ne vključujete osebnih podatkov. Število vprašanj na dan se šteje za omejitev vaše naročnine.

## Nakupi

Naročnine ureja [Google Play](https://play.google.com/about/play-terms/). Vaše plačilne podatke obdeluje [Google](https://policies.google.com/privacy); jaz jih nikoli ne vidim. Moj strežnik od aplikacije prejme podatke o nakupu (identifikator izdelka in žeton nakupa), da preveri naročnino pri Googlu in vklopi Premium.

## Učenje na pamet in način »Na pamet«

V razdelku Učenje na pamet je vaš napredek (katere sure se učite, način in odstotek) shranjen samo v vaši napravi in se ne pošilja na strežnik. Način »Sestavi ajet« ne prenaša nobenih podatkov.

V načinu »Na pamet« aplikacija posluša, kako recitirate suro na pamet, in jo primerja z besedilom. Za to je potreben mikrofon: aplikacija prosi za dovoljenje, ko način prvič vklopite, mikrofon pa deluje samo med preverjanjem. Vaš glas se ne shrani in se ne pošlje meni.

- Če ste prenesli model za prepoznavanje (gumb v načinu »Na pamet«, približno 60 MB), se recitacija prepozna neposredno v vašem telefonu, brez interneta. Model je whisper-base-ar-quran podjetja Tarteel AI (licenca Apache-2.0); prenese se s spletišča [Hugging Face](https://huggingface.co/privacy).
- Dokler model ni prenesen, se uporablja vgrajeno prepoznavanje govora v telefonu (Google v Androidu, Apple v iPhonu). To lahko zvok pošilja na strežnike svojega podjetja po pravilih tega podjetja: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Prenesena besedila in zvok

- Besedila vmesnika, prevodi besed in ta dokument se prenesejo iz [GitHuba](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- Zvok ajetov se nalaga s spletišča [everyayah.com](https://everyayah.com); zvok sur in seznam recitatorjev prihajata s spletišča [mp3quran.net](https://mp3quran.net).
- Model za prepoznavanje za način »Na pamet« prihaja s spletišča [Hugging Face](https://huggingface.co/privacy), samo če ga prenesete.

Te storitve vidijo vaš naslov IP, tako kot vsako spletno mesto, ki ga odprete. Nobenih drugih podatkov o vas jim ne posredujem.

## Česa ne počnem

- Ne prikazujem oglasov in ne uporabljam oglaševalskih identifikatorjev.
- Ne prodajam vaših podatkov in jih ne posredujem za trženje.
- Ne zahtevam dostopa do vaših stikov, kamere ali lokacije. Mikrofon se uporablja samo za način »Na pamet« in samo z vašim dovoljenjem.

## Hramba in izbris

Podatki na mojem strežniku se hranijo, dokler imate račun. Račun lahko izbrišete v profilu: izbrisani bodo vaši podatki na strežniku (podatki sinhronizacije, stanje Premiuma, števci) in sam račun. Podatki, shranjeni samo v vaši napravi, se odstranijo, ko odstranite aplikacijo.

## Spremembe

Če se ta pravilnik spremeni, se bo nova različica pojavila v aplikaciji, datum na vrhu pa bo posodobljen.

## Stik

Vprašanja o vaših podatkih: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Oglejte si tudi [Pogoje uporabe](terms).
