
# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Neměřeno | 100/100 |
| WAVE – Errors | Neměřeno | 0 |
| WAVE – Contrast Errors | Neměřeno | 0 |
| W3C HTML Validator | Neměřeno | 0 chyb |

## Ruční testování

| Test | Výsledek | Poznámka |
| --- | --- | --- |
| Ovládání klávesnicí | Splněno | Navigace pomocí Tab, Shift+Tab a Enter funguje. Fokus je viditelný. |
| Viditelný fokus | Splněno | Aktivní prvek má viditelné zvýraznění pomocí `:focus-visible`. |
| Zvětšení na 200 % | Splněno | Stránka zůstává čitelná a obsah je přístupný. |
| Zvětšení na 400 % | Splněno | Stránka zůstává použitelná i při zvětšení na 400 %. |
| Čtečka obrazovky | Splněno | Nadpisy, odkazy a tabulka jsou rozpoznány. |
| Orientace obrazovky | Splněno | Stránka funguje v orientaci na výšku i na šířku. |

## Testování media queries

| Nastavení | Výsledek | Poznámka |
| --- | --- | --- |
| `prefers-color-scheme: dark` | Splněno | Tmavý režim mění barvy stránky. |
| `prefers-contrast: more` | Splněno | Zvýšený kontrast mění barvy textu a pozadí. |
| `prefers-reduced-motion: reduce` | Splněno | Animace a přechody jsou omezeny. |
| `prefers-reduced-transparency: reduce` | Splněno | Karty ztrácejí průhlednost a rozmazání pozadí. |
| `forced-colors: active` | Splněno | Stránka používá vynucené systémové barvy. |
| Kombinace dark mode a increased contrast | Splněno | Nadpisy zůstávají viditelné díky opravě barvy na bílou. |

## Nálezy a opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nedostatečný kontrast odkazů na světlém pozadí | Kontrola kontrastu barev | `bb5b8ff` | 1.4.3 |
| Zvětšení klikacích ploch navigačních odkazů | Ruční kontrola navigace | `a7f90ef` | 2.5.8 |
| Odkazy nebyly podtržené při zapnutém vysokém kontrastu | Kontrola CSS | `16f9c71` | 1.4.1 |

## Kritéria WCAG 2.2 úrovně A a AA

Stav každého kritéria je nutné ověřit na konkrétní stránce. Neověřená kritéria jsou označena jako Neověřeno.

### 1. Vnímatelnost

| Kritérium | Stav | Poznámka |
| --- | --- | --- |
| 1.1.1 Netextový obsah | Splněno | Obrázky mají alternativní text `alt`. |
| 1.2.1 Pouze zvukový a pouze obrazový (předtočený) | Nevztahuje se | Stránka neobsahuje samostatný zvukový ani obrazový obsah. |
| 1.2.2 Titulky (předtočené) | Nevztahuje se | Stránka neobsahuje videa. |
| 1.2.3 Audio popis nebo mediální alternativa (předtočené) | Nevztahuje se | Stránka neobsahuje videa. |
| 1.2.4 Titulky (živé) | Nevztahuje se | Stránka neobsahuje živé vysílání. |
| 1.2.5 Audio popis (předtočený) | Nevztahuje se | Stránka neobsahuje videa. |
| 1.3.1 Informace a vztahy | Splněno | Použity sémantické nadpisy a strukturovaná tabulka. |
| 1.3.2 Smysluplné pořadí | Neověřeno | Neověřeno |
| 1.3.3 Smyslové charakteristiky | Neověřeno | Neověřeno |
| 1.3.4 Orientace | Splněno | Stránka funguje na výšku i na šířku. |
| 1.3.5 Určení účelu vstupu | Nevztahuje se | Stránka neobsahuje formuláře pro osobní údaje. |
| 1.4.1 Použití barev | Splněno | Odkazy jsou ve vysokém kontrastu také podtržené, takže nejsou rozlišeny pouze barvou. |
| 1.4.2 Ovládání zvuku | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 Kontrast (minimální) | Splněno | Barva odkazů byla změněna na `#0645ad`. |
| 1.4.4 Změna velikosti textu | Neověřeno | Neověřeno |
| 1.4.5 Text ve formě obrázku | Neověřeno | Neověřeno |
| 1.4.10 Přeformátování (Reflow) | Neověřeno | Neověřeno |
| 1.4.11 Kontrast netextových prvků | Neověřeno | Neověřeno |
| 1.4.12 Rozestupy textu | Neověřeno | Neověřeno |
| 1.4.13 Obsah při najetí nebo zaostření | Neověřeno | Neověřeno |

### 2. Ovladatelnost

| Kritérium | Stav | Poznámka |
| --- | --- | --- |
| 2.1.1 Klávesnice | Splněno | Navigace funguje pomocí klávesnice. |
| 2.1.2 Žádná klávesnicová past | Neověřeno | Neověřeno |
| 2.1.4 Klávesové zkratky znaků | Nevztahuje se | Stránka nemá vlastní klávesové zkratky. |
| 2.2.1 Načasování nastavitelné | Nevztahuje se | Stránka nemá časové limity. |
| 2.2.2 Pozastavení, zastavení, skrytí | Neověřeno | Neověřeno |
| 2.3.1 Tři záblesky nebo méně | Neověřeno | Neověřeno |
| 2.4.1 Přeskočení bloků | Splněno | Stránka obsahuje odkaz pro přeskočení na hlavní obsah. |
| 2.4.2 Stránka s titulkem | Splněno | Stránka má vlastní titulek. |
| 2.4.3 Pořadí fokusu | Neověřeno | Neověřeno |
| 2.4.4 Účel odkazu (v kontextu) | Neověřeno | Neověřeno |
| 2.4.5 Více způsobů | Nevztahuje se | Stránka je jednoduchá jednostránková prezentace. |
| 2.4.6 Nadpisy a popisky | Neověřeno | Neověřeno |
| 2.4.7 Viditelný fokus | Splněno | Fokus je zvýrazněn pomocí `:focus-visible`. |
| 2.4.11 Fokus není zakrytý (minimální) | Neověřeno | Neověřeno |
| 2.5.1 Gesta ukazatele | Nevztahuje se | Stránka nevyžaduje složitá gesta. |
| 2.5.2 Zrušení ukazatele | Neověřeno | Neověřeno |
| 2.5.3 Popisek v názvu | Neověřeno | Neověřeno |
| 2.5.4 Ovládání pohybem | Nevztahuje se | Stránka neobsahuje ovládání pohybem. |
| 2.5.7 Pohyby tažením | Nevztahuje se | Stránka neobsahuje prvky ovládané tažením. |
| 2.5.8 Velikost cíle (minimální) | Splněno | Klikací plochy navigačních odkazů byly zvětšeny. |

### 3. Srozumitelnost

| Kritérium | Stav | Poznámka |
| --- | --- | --- |
| 3.1.1 Jazyk stránky | Splněno | Dokument obsahuje `lang="cs"`. |
| 3.1.2 Jazyk částí | Neověřeno | Neověřeno |
| 3.2.1 Při zaostření | Neověřeno | Neověřeno |
| 3.2.2 Při vstupu | Neověřeno | Neověřeno |
| 3.2.3 Konzistentní navigace | Neověřeno | Neověřeno |
| 3.2.4 Konzistentní identifikace | Neověřeno | Neověřeno |
| 3.2.6 Konzistentní nápověda | Nevztahuje se | Stránka nemá opakující se mechanismus nápovědy. |
| 3.3.1 Identifikace chyb | Nevztahuje se | Stránka neobsahuje formulář. |
| 3.3.2 Popisky nebo pokyny | Nevztahuje se | Stránka neobsahuje formulář. |
| 3.3.3 Návrhy na opravu chyb | Nevztahuje se | Stránka neobsahuje formulář. |
| 3.3.4 Předcházení chybám (právní, finanční, data) | Nevztahuje se | Stránka neprovádí právní ani finanční transakce. |
| 3.3.7 Nadbytečné zadávání | Nevztahuje se | Stránka nevyžaduje opakované zadávání údajů. |
| 3.3.8 Přístupné ověřování (minimální) | Nevztahuje se | Stránka nemá přihlašování ani ověřování uživatele. |

### 4. Robustnost

| Kritérium | Stav | Poznámka |
| --- | --- | --- |
| 4.1.2 Název, role, hodnota | Neověřeno | Neověřeno |
| 4.1.3 Zprávy o stavu | Nevztahuje se | Stránka nemá dynamické zprávy o stavu. |

## Závěr

Na stránce byly provedeny opravy přístupnosti zaměřené na kontrast odkazů, velikost klikacích ploch navigace a vizuální rozlišení odkazů při zapnutém vysokém kontrastu.

Automatické testy Lighthouse, WAVE a W3C validátoru byly provedeny. Stránka obsahuje základní prvky přístupnosti, například alternativní texty obrázků, sémantickou strukturu, viditelný fokus a přístupnou navigaci.

Úplný soulad s WCAG 2.2 AA zatím není doložen, protože některá kritéria a nastavení zůstávají neověřená.

