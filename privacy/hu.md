# Adatvédelmi szabályzat

Utolsó frissítés: 2026. november 12.

Ez a szabályzat elmagyarázza, hogy a „114” alkalmazás (a Korán szóról szóra történő elemzéssel) milyen adatokat kezel, miért, és hogyan szabályozhatja ezt. Az alkalmazást egyedül fejlesztem és tartom karban, ezért az „én” ebben a szövegben a fejlesztőt jelenti.

## Fiók nélkül

Az alkalmazás bejelentkezés nélkül is működik. A könyvjelzők, a mentett szavak, az olvasási hely és az előrehaladás, valamint a beállítások csak az Ön eszközén tárolódnak. Én nem kapom meg őket.

## Bejelentkezés Google-fiókkal

Ha Google-fiókkal jelentkezik be, a [Firebase Authentication](https://firebase.google.com/support/privacy) (Google) szolgáltatáson keresztül megkapom a nevét, az e-mail-címét, a profilképét és a fiókazonosítóját. Ezeket a profilja megjelenítésére és az adatai eszközök közötti szinkronizálására használom.

## Szinkronizálás

Bejelentkezés után a következők kerülnek a szerveremre ([Cloudflare](https://www.cloudflare.com/privacypolicy/)), és ott tárolódnak: könyvjelzők, mentett szavak, olvasási hely és előrehaladás, valamint az MI-asszisztenssel folytatott csevegései és a kérdések előzményei. Így az adatai biztonságban vannak, és minden eszközén elérhetők. Kijelentkezéskor az adatok először a szerverre mentődnek, majd törlődnek a telefonról.

## MI-asszisztens (Premium)

A kérdése, az adott csevegés korábbi üzenetei, annak a versnek vagy szónak a szövege, amelyről kérdez, valamint az alkalmazás nyelve a szerveremre, onnan pedig egy mesterségesintelligencia-szolgáltatáshoz kerül, hogy választ kapjon. Kérem, ne adjon meg személyes adatokat a kérdéseiben. A napi kérdések számát az előfizetése korlátja miatt számolom.

## Vásárlások

Az előfizetéseket a [Google Play](https://play.google.com/about/play-terms/) kezeli. A fizetési adatait a [Google](https://policies.google.com/privacy) dolgozza fel; én soha nem látom őket. A szerverem az alkalmazástól megkapja a vásárlás adatait (termékazonosító és vásárlási token), hogy ellenőrizze az előfizetést a Google-nél, és bekapcsolja a Premiumot.

## Memorizálás és a „Fejből” mód

A Memorizálás részben az előrehaladása (mely szúrákat tanulja, a mód és a százalék) csak az Ön eszközén tárolódik, és nem kerül a szerverre. Az „Állítsd össze a verset” mód semmilyen adatot nem továbbít.

A „Fejből” módban az alkalmazás meghallgatja, ahogy fejből recitál egy szúrát, és összeveti a szöveggel. Ehhez mikrofon szükséges: az alkalmazás engedélyt kér, amikor először kapcsolja be a módot, és a mikrofon csak az ellenőrzés alatt működik. A hangja nem kerül mentésre, és nem kerül hozzám.

- Ha letöltötte a felismerő modellt (gomb a „Fejből” módban, körülbelül 60 MB), a recitálás felismerése közvetlenül a telefonján történik, internet nélkül. A modell a Tarteel AI whisper-base-ar-quran modellje (Apache-2.0 licenc); a [Hugging Face](https://huggingface.co/privacy) oldaláról töltődik le.
- Amíg a modell nincs letöltve, a telefon beépített beszédfelismerője működik (Androidon a Google, iPhone-on az Apple). Ez a hangot a saját cége szabályai szerint elküldheti annak szervereire: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Letöltött szövegek és hang

- A felület szövegei, a szavak fordításai és ez a dokumentum a [GitHubról](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com) töltődnek le.
- A versek hangja az [everyayah.com](https://everyayah.com) oldalról töltődik be; a szúrák hangja és a recitálók listája az [mp3quran.net](https://mp3quran.net) oldalról származik.
- A „Fejből” mód felismerő modellje a [Hugging Face](https://huggingface.co/privacy) oldaláról származik, csak akkor, ha letölti.

Ezek a szolgáltatások látják az Ön IP-címét, ahogyan bármely megnyitott weboldal. Semmilyen más információt nem osztok meg velük Önről.

## Amit nem teszek

- Nem jelenítek meg hirdetéseket, és nem használok hirdetési azonosítókat.
- Nem adom el az adatait, és nem adom át őket marketing céljára.
- Nem kérek hozzáférést a névjegyeihez, a kamerájához vagy a helyadataihoz. A mikrofont csak a „Fejből” módhoz és csak az Ön engedélyével használom.

## Megőrzés és törlés

A szerveremen lévő adatok addig maradnak meg, amíg Önnek van fiókja. A fiókját a profiljában törölheti: a szerveren lévő adatai (szinkronizálási adatok, Premium-állapot, számlálók) és maga a fiók is törlődik. A csak az eszközén tárolt adatok az alkalmazás eltávolításakor törlődnek.

## Változások

Ha ez a szabályzat megváltozik, az új változat megjelenik az alkalmazásban, és a fenti dátum frissül.

## Kapcsolat

Kérdések az adataival kapcsolatban: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Lásd még a [Felhasználási feltételeket](terms).
