# Zásady ochrany súkromia

Posledná aktualizácia: 12. novembra 2026

Tieto zásady vysvetľujú, aké údaje aplikácia „114“ (Korán s rozborom slovo za slovom) spracúva, prečo a ako to môžete ovplyvniť. Aplikáciu vyvíjam a spravujem sám, preto „ja“ v tomto texte znamená vývojára.

## Bez účtu

Aplikácia funguje bez prihlásenia. Záložky, uložené slová, miesto a postup čítania a nastavenia sa ukladajú len vo vašom zariadení. Ja ich nedostávam.

## Prihlásenie cez Google

Ak sa prihlásite cez Google, dostávam vaše meno, e-mailovú adresu, profilovú fotku a identifikátor účtu prostredníctvom [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Používam ich na zobrazenie vášho profilu a na synchronizáciu údajov medzi zariadeniami.

## Synchronizácia

Po prihlásení sa na môj server ([Cloudflare](https://www.cloudflare.com/privacypolicy/)) odosielajú a tam ukladajú: záložky, uložené slová, miesto a postup čítania a vaše chaty s asistentom AI a história otázok. Vďaka tomu sú vaše údaje v bezpečí a dostupné na všetkých vašich zariadeniach. Keď sa odhlásite, údaje sa najprv uložia na server a potom sa odstránia z telefónu.

## Asistent AI (Premium)

Vaša otázka, skoršie správy z tohto chatu, text verša alebo slova, na ktoré sa pýtate, a jazyk aplikácie sa odosielajú na môj server a odtiaľ službe umelej inteligencie, aby bolo možné získať odpoveď. Neuvádzajte prosím v otázkach osobné údaje. Počet otázok za deň sa počíta pre limit vášho predplatného.

## Nákupy

Predplatné zabezpečuje [Google Play](https://play.google.com/about/play-terms/). Platobné údaje spracúva [Google](https://policies.google.com/privacy); ja ich nikdy nevidím. Môj server dostáva z aplikácie údaje o nákupe (identifikátor produktu a token nákupu), aby overil predplatné v Googli a zapol Premium.

## Učenie naspamäť a režim „Naspamäť“

V sekcii Učenie naspamäť sa váš postup (ktoré súry sa učíte, režim a percento) ukladá len vo vašom zariadení a neodosiela sa na server. Režim „Poskladaj verš“ neprenáša žiadne údaje.

V režime „Naspamäť“ aplikácia počúva, ako recitujete súru naspamäť, a porovnáva ju s textom. Na to je potrebný mikrofón: aplikácia požiada o povolenie pri prvom zapnutí režimu a mikrofón funguje len počas kontroly. Váš hlas sa neukladá a neposiela sa mi.

- Ak ste si stiahli rozpoznávací model (tlačidlo v režime „Naspamäť“, asi 60 MB), recitácia sa rozpoznáva priamo vo vašom telefóne, bez internetu. Ide o model whisper-base-ar-quran od Tarteel AI (licencia Apache-2.0); sťahuje sa z [Hugging Face](https://huggingface.co/privacy).
- Kým model nie je stiahnutý, používa sa vstavané rozpoznávanie reči telefónu (Google v Androide, Apple v iPhone). To môže odosielať zvuk na servery svojej spoločnosti podľa jej pravidiel: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Sťahované texty a zvuk

- Texty rozhrania, preklady slov a tento dokument sa sťahujú z [GitHubu](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- Zvuk veršov sa načítava z [everyayah.com](https://everyayah.com); zvuk súr a zoznam recitátorov pochádzajú z [mp3quran.net](https://mp3quran.net).
- Rozpoznávací model pre režim „Naspamäť“ pochádza z [Hugging Face](https://huggingface.co/privacy), len ak si ho stiahnete.

Tieto služby vidia vašu IP adresu, rovnako ako každý web, ktorý otvoríte. Žiadne iné informácie o vás im neposkytujem.

## Čo nerobím

- Nezobrazujem reklamy a nepoužívam reklamné identifikátory.
- Nepredávam vaše údaje a neposkytujem ich na marketing.
- Nežiadam o prístup k vašim kontaktom, fotoaparátu ani polohe. Mikrofón sa používa len pre režim „Naspamäť“ a len s vaším povolením.

## Uchovávanie a mazanie

Údaje na mojom serveri sa uchovávajú, kým máte účet. Účet môžete vymazať v profile: vymažú sa vaše údaje na serveri (synchronizačné údaje, stav Premium, počítadlá) aj samotný účet. Údaje uložené len vo vašom zariadení sa odstránia pri odinštalovaní aplikácie.

## Zmeny

Ak sa tieto zásady zmenia, nová verzia sa objaví v aplikácii a dátum hore sa aktualizuje.

## Kontakt

Otázky k vašim údajom: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Pozrite si aj [Podmienky používania](terms).
