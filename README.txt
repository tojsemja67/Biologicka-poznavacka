BIOLOGICKÁ POZNÁVAČKA – NÁVOD

CO JE UVNITŘ
- index.html: samotná aplikace
- manifest.webmanifest + ikony: instalace na plochu telefonu
- sw.js: základní offline cache aplikace

RYCHLÉ VYZKOUŠENÍ
1. Otevři index.html v aktuálním prohlížeči na počítači.
2. Vlož seznam druhů na kartě Přehled. Každý druh dej na vlastní řádek.
3. Můžeš psát jen český název, nebo formát:
   český název | latinský název
4. Klikni na Přidat druhy a potom na Začít poznávat.
5. Fotografie můžeš vybrat jednotlivě hromadně, nebo použít tlačítko „Nahrát celou složku“ a vybrat složku s JPG/JPEG (včetně podsložek).
6. Aplikace projde všechny soubory ve složce, vyfiltruje JPG/JPEG, načte názvy souborů a nabídne české názvy ke kontrole. Před importem lze názvy opravit. Pro složku s několika stovkami obrázků se zobrazí postup přípravy a jejich uložení proběhne hromadně.
   Pro nejpřesnější párování nejdřív importuj seznam druhů; název souboru pak může být
   bez mezer a diakritiky (např. borovicelesni.jpg se spojí s „Borovice lesní“).

SEZNAM DRUHŮ A SLOŽKY
- „Všechny druhy“ je nadřazený seznam; jednotlivé složky jsou zobrazené pod ním.
- Druh přesuneš jednotlivě tlačítkem se šipkou, nebo hromadně zaškrtnutím více kartiček.
- Nově vytvořená složka nepřepne automaticky zobrazení a nikdy neskryje celý seznam.

INSTALACE JAKO APLIKACE DO TELEFONU
Pro skutečnou instalaci na plochu musí být soubory zveřejněné na HTTPS adrese.
Nejjednodušší bezplatná možnost je GitHub Pages:
1. Vytvoř na GitHubu nový veřejný repozitář.
2. Nahraj do něj všechny soubory z tohoto ZIPu (ne samotný ZIP).
3. V nastavení repozitáře otevři Pages a zapni publikování z větve main, složka /(root).
4. Po zveřejnění otevři přidělenou HTTPS adresu v telefonu.
   Android/Chrome: menu ⋮ → Nainstalovat aplikaci nebo Přidat na plochu.
   iPhone/Safari: Sdílet → Přidat na plochu.

FOTOGRAFIE A SOUKROMÍ
- Vlastní JPG fotografie se ukládají lokálně v tomto zařízení (pomocí IndexedDB) a při učení mají přednost před fotografiemi z internetu.
- U názvů souborů se nejprve hledá přesná shoda s již vloženým seznamem po odstranění diakritiky, mezer, oddělovačů a všech číslic. Několik dalších běžných názvů zná vestavěný slovník; ostatní názvy se označí ke kontrole.
- Pokud vlastní fotka u druhu není, aplikace hledá fotografii online na Wikimedia Commons podle latinského názvu, pokud ho zadáš, jinak podle českého názvu.
- Automatický výběr nemusí být vždy správný. Kontroluj popisek a zdroj, případně
  přepni na další fotografii.
- Seznam a pokrok se ukládají do úložiště prohlížeče v daném zařízení.
- Záloha přes Seznam druhů → Stáhnout zálohu nyní obsahuje také vlastní JPG fotografie. Soubor může být podle velikosti snímků velký.
- Fotografie vyžadují internet. Samotné rozhraní se po prvním načtení může načíst
  i bez připojení, ale nové fotky se offline nedohledají.


NOVÉ FUNKCE – ROZPOZNÁNÍ NÁZVŮ A VÍCE FOTOGRAFIÍ
- Před importem fotografií nejdřív vlož svůj seznam druhů. Aplikace porovnává název JPG se seznamem po odstranění diakritiky, mezer, oddělovačů a čísel. Např. zajicpolni_003.jpg se spojí s kartičkou „Zajíc polní“.
- Více JPG, které odpovídají stejnému druhu, se uloží do jedné kartičky. Při učení se mezi nimi přepíná tlačítky „Předchozí / Další foto“.
- Chybějící latinské názvy se automaticky dohledávají v iNaturalist API podle přesné shody českého obecného názvu. Při nejednoznačné nebo nenalezené shodě zůstane pole prázdné, aby aplikace nepřiřadila nesprávný druh. Vyžaduje internet.
- Latinský název, a pokud je dostupné také taxon ID, se používá pro sloučení duplicitních kartiček.
- Záloha podporuje více lokálních fotografií u jedné kartičky a je kompatibilní se staršími zálohami.
- Před aktualizací aplikace si stáhni zálohu. Pokud používáš nasazenou verzi na GitHub Pages, nahraď soubory v tom samém repozitáři a zachovej stejnou HTTPS adresu, aby se nezměnil původ dat uložených v prohlížeči.


NOVÉ FUNKCE – SLOŽKY, ŘAZENÍ A ÚPRAVA NÁZVU PŘI UČENÍ
- V části Seznam druhů vytvoř vlastní složky (např. Ryby, Plazi, Ptáci).
- Složku přiřadíš konkrétní kartičce přes tlačítko Upravit v seznamu nebo při přidání nového druhu.
- Výběrem složky můžeš zobrazit jen její druhy; k dispozici je také filtr Bez složky.
- Seznam lze řadit abecedně A–Z, Z–A nebo podle složky a potom abecedně.
- Po odhalení odpovědi v režimu Učit se můžeš přímo na kartičce stisknout Upravit. Opravený český název se okamžitě uloží do databáze.
- Oprava názvu už nemaže tvoje lokálně nahrané JPG fotografie. Složky jsou součástí zálohy. Záloha ve starším formátu zůstává podporovaná.
- Po aktualizaci webové aplikace se automaticky obnoví cache rozhraní; data kartiček a fotek zůstávají v původním úložišti prohlížeče.

OPRAVA – VYTVOŘENÍ SLOŽKY
- Tlačítko „＋ Složka“ nyní otevírá vlastní okno přímo v aplikaci. Není závislé na systémovém dialogu window.prompt, který může být blokován v nainstalované mobilní aplikaci.
- Novou složku pojmenuj a potvrď tlačítkem „Vytvořit složku“ nebo klávesou Enter. Po vytvoření zůstane otevřený celý seznam; nová složka se objeví jako podřízená skupina.
- Verze offline cache byla zvýšena, aby se při další návštěvě načetla opravená aplikace.

PROCVIČOVÁNÍ PODLE SLOŽEK
- Na kartě Přehled v části „Co chceš procvičovat?“ vyber všechny druhy, konkrétní složku (např. Ryby nebo Rostliny), nebo nezařazené druhy.
- „Opakovat podle plánu“ procvičí jen druhy z vybraného rozsahu, kterým už nastal čas opakování.
- „Procvičit všechny ve výběru“ procvičí všechny druhy z vybrané složky bez ohledu na plán opakování.
- Počet druhů a počet druhů k opakování se zobrazují přímo pod výběrem. Změna rozsahu nemění zařazení druhů ani jejich dosavadní pokrok.
