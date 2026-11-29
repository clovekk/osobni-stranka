# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors, 0 Alerts | 0 Errors, 0 Contrast Errors, 0 Alerts |
| Test klávesnicí | Funguje | Funguje|
| W3C HTML Validator | Bez chyb | Bez chyb |
| Přiblížení 200% a 400% | Obsah se naztrácí | Obsah se naztrácí |
| Čtečka obrazovky (NVDA) | Správně čteno | Správně čteno |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Malá klikací plocha odkazů | Kontrola v devtools | `1041722` | 2.5.8 |
| Alt obrázku prvního projektu byl přílíš obecný | Ruční kontrola souboru index.html | `6343a01` | 1.1.1 |
| Alt obrázku druhého projektu byl taky přílíš obecný | Ruční kontrola souboru index.html | `8c4d5ec` | 1.1.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka je v tmavém režimu čitelná | Ano |
| prefers-contrast: more | Zvýší se kontrast, zvýrazní se okraje | Ano |
| prefers-reduced-motion: reduce | Animace a přechody jsou vyplé | Ano |
| prefers-reduced-transparency: reduce | Stránka ani v základu nepoužívá průhlednost ani rozmazání, takže je stejná | Ano |
| forced-colors: active | Barvy se přizpůsobí vynucenému barevnému schématu | Ano |
| prefers-color-scheme: dark + prefers-contrast: more | Stránka je v tmavém režimu, ale zároveň je nastaven vysoký kontrast | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obsahové obrázky mají smysluplný alternativní text v atributu alt. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje pouze zvukový ani pouze obrazový záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Struktura stránky používá sémantické prvky, nadpisy mají logickou hierarchii a tabulka obsahuje caption, thead, tbody a správně označená záhlaví. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí obsahu v HTML je logické: hlavička, navigace, jednotlivé sekce hlavního obsahu a patička. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Stránka neobsahuje pokyny, které by závisely pouze na barvě, tvaru, velikosti nebo umístění prvků. |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje správně při orientaci zařízení na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová vstupní pole. |
| 1.4.1 | Use of Color | A | Splněno | Význam odkazů není sdělován pouze barvou, odkazy mají také textové popisky a podtržení. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Barevné kombinace textu a pozadí mají dostatečný kontrast v běžném, tmavém i kontrastním režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Při zvětšení stránky na 200 % zůstává obsah čitelný a nedochází ke ztrátě informací. |
| 1.4.5 | Images of Text | AA | Splněno | Obrázky neobsahují důležitý text, který by nahrazoval běžný textový obsah. |
| 1.4.10 | Reflow | AA | Splněno | Při zvětšení na 400 % zůstává obsah stránky přístupný bez ztráty informací. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Vizuální hranice a indikátory mají dostatečný kontrast, včetně vynuceného barevného režimu. |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvětšení řádkování a rozestupů textu nedochází ke ztrátě obsahu ani čitelnosti. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Při najetí myší nebo zaměření odkazu se mění pouze jeho barva a nezobrazuje se žádný další obsah. |

## 2. Operable (Ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Odůvodnění |
|---|---|---|---|---|
| 2.1.1 | Keyboard | A | Splněno | Ovládání stránky pomocí klávesnice Tab, Shift+Tab a Enter funguje. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení stránky nevzniká past klávesnice. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá klávesové zkratky tvořené jednotlivými znaky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje automaticky se pohybující ani aktualizující obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Stránka obsahuje odkaz „Přejít na obsah“, který umožňuje přeskočit navigaci. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný titulek „Adam Dluhoš – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí procházení pomocí klávesnice odpovídá logickému pořadí obsahu. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy v navigaci a kontaktní e-mail mají srozumitelný účel. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web obsahuje pouze jednu stránku, takže není potřeba více způsobů vyhledání stránky v rámci webu. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky sekcí jasně popisují jejich obsah. |
| 2.4.7 | Focus Visible | AA | Splněno | Zaměřený odkaz má viditelný obrys pomocí :focus-visible. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Zaměřené prvky zůstávají při procházení klávesnicí viditelné a nejsou zakryté. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje složitá vícedotyková nebo trajektoriová gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy používají standardní HTML chování a aktivují se běžným kliknutím. |
| 2.5.3 | Label in Name | A | Splněno | Viditelné texty odkazů odpovídají jejich přístupným názvům. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka neobsahuje ovládání pomocí pohybu zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje prvky vyžadující přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Klikací plocha všech odkazů byla zvětšena a jejich rozměry byly ověřeny v Chrome DevTools. |

## 3. Understandable (Srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Odůvodnění |
|---|---|---|---|---|
| 3.1.1 | Language of Page | A | Splněno | HTML obsahuje lang="cs", takže jazyk stránky je správně určen. |
| 3.1.2 | Language of Parts | AA | Splněno | Stránka je napsána česky a neobsahuje delší cizojazyčné úseky vyžadující samostatné určení jazyka. |
| 3.2.1 | On Focus | A | Splněno | Zaměření odkazu nemění kontext ani automaticky nepřesměrovává uživatele. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje formulářová vstupní pole. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Navigace má jednoznačné a konzistentní pořadí odkazů. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy a další prvky používají konzistentní označení. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neobsahuje opakující se funkci nápovědy nebo podpory napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře, ve kterých by mohly vznikat chyby při zadávání údajů. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formulářová pole vyžadující popisky nebo instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře, u kterých by bylo potřeba navrhovat opravu chybných údajů. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani jiné důležité transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícekrokové formuláře vyžadující opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlašování ani ověřování identity. |

## 4. Robust (Robustnost)

| Kritérium | Název | Úroveň | Stav | Odůvodnění |
|---|---|---|---|---|
| 4.1.2 | Name, Role, Value | A | Splněno | Stránka používá standardní HTML prvky, sémantickou navigaci, odkazy a správně strukturovanou tabulku. HTML prošlo validací bez chyb a stránka byla vyzkoušena pomocí čtečky obrazovky NVDA. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka neobsahuje dynamické stavové zprávy, které by bylo potřeba oznamovat čtečce obrazovky. |
