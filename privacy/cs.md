# Zásady ochrany soukromí

Poslední aktualizace: 12. listopadu 2026

Tyto zásady vysvětlují, jaká data aplikace „114“ (Korán s rozborem slovo za slovem) zpracovává, proč a jak to můžete ovlivnit. Aplikaci vyvíjím a spravuji sám, proto „já“ v tomto textu znamená vývojáře.

## Bez účtu

Aplikace funguje bez přihlášení. Záložky, uložená slova, místo a postup čtení a nastavení se ukládají jen ve vašem zařízení. Já je nedostávám.

## Přihlášení přes Google

Pokud se přihlásíte přes Google, dostávám vaše jméno, e-mailovou adresu, profilovou fotku a identifikátor účtu prostřednictvím [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Používám je k zobrazení vašeho profilu a k synchronizaci dat mezi zařízeními.

## Synchronizace

Po přihlášení se na můj server ([Cloudflare](https://www.cloudflare.com/privacypolicy/)) odesílají a tam ukládají: záložky, uložená slova, místo a postup čtení a vaše chaty s asistentem AI a historie otázek. Díky tomu jsou vaše data v bezpečí a dostupná na všech vašich zařízeních. Když se odhlásíte, data se nejprve uloží na server a potom se odstraní z telefonu.

## Asistent AI (Premium)

Vaše otázka, dřívější zprávy z tohoto chatu, text verše nebo slova, na které se ptáte, a jazyk aplikace se odesílají na můj server a odtud službě umělé inteligence, aby bylo možné získat odpověď. Neuvádějte prosím v otázkách osobní údaje. Počet otázek za den se počítá kvůli limitu vašeho předplatného.

## Nákupy

Předplatné zajišťuje [Google Play](https://play.google.com/about/play-terms/). Platební údaje zpracovává [Google](https://policies.google.com/privacy); já je nikdy nevidím. Můj server dostává z aplikace údaje o nákupu (identifikátor produktu a token nákupu), aby ověřil předplatné u Googlu a zapnul Premium.

## Učení zpaměti a režim „Zpaměti“

V sekci Učení zpaměti se váš postup (které súry se učíte, režim a procento) ukládá jen ve vašem zařízení a neodesílá se na server. Režim „Slož verš“ nepřenáší žádná data.

V režimu „Zpaměti“ aplikace poslouchá, jak recitujete súru zpaměti, a porovnává ji s textem. K tomu je potřeba mikrofon: aplikace požádá o svolení při prvním zapnutí režimu a mikrofon funguje jen během kontroly. Váš hlas se neukládá a neposílá se mi.

- Pokud jste si stáhli rozpoznávací model (tlačítko v režimu „Zpaměti“, asi 60 MB), recitace se rozpoznává přímo ve vašem telefonu, bez internetu. Jde o model whisper-base-ar-quran od Tarteel AI (licence Apache-2.0); stahuje se z [Hugging Face](https://huggingface.co/privacy).
- Dokud model není stažen, používá se vestavěné rozpoznávání řeči telefonu (Google v Androidu, Apple v iPhonu). To může odesílat zvuk na servery své společnosti podle jejích pravidel: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Stahované texty a zvuk

- Texty rozhraní, překlady slov a tento dokument se stahují z [GitHubu](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- Zvuk veršů se načítá z [everyayah.com](https://everyayah.com); zvuk súr a seznam recitátorů pocházejí z [mp3quran.net](https://mp3quran.net).
- Rozpoznávací model pro režim „Zpaměti“ pochází z [Hugging Face](https://huggingface.co/privacy), jen pokud si jej stáhnete.

Tyto služby vidí vaši IP adresu, stejně jako každý web, který otevřete. Žádné jiné informace o vás jim nepředávám.

## Co nedělám

- Nezobrazuji reklamy a nepoužívám reklamní identifikátory.
- Neprodávám vaše data a nepředávám je pro marketing.
- Nežádám o přístup k vašim kontaktům, fotoaparátu ani poloze. Mikrofon se používá jen pro režim „Zpaměti“ a jen s vaším svolením.

## Uchovávání a mazání

Data na mém serveru se uchovávají, dokud máte účet. Účet můžete smazat v profilu: smažou se vaše data na serveru (synchronizační data, stav Premium, počítadla) i samotný účet. Data uložená jen ve vašem zařízení se odstraní při odinstalování aplikace.

## Změny

Pokud se tyto zásady změní, nová verze se objeví v aplikaci a datum nahoře se aktualizuje.

## Kontakt

Dotazy k vašim datům: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Viz také [Podmínky používání](terms).
