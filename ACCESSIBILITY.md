# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 95 (malé klikací plochy v navigaci) | TODO |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Všechny odkazy dostupné, fokus viditelný | Všechny odkazy dostupné, fokus viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Odkazy v navigaci měly na mobilu výšku jen 17 px a byly těsně pod sebou | Lighthouse (Touch targets) | `cd6d973` | 2.5.8 |
| Barva odkazů `#2e8b57` měla na bílém pozadí kontrast jen 4,25 : 1 | Výpočet kontrastu | `3507e2a` | 1.4.3 |
| Titulek stránky obsahoval jen zástupný text z kostry a nepopisoval obsah | Ruční kontrola kostry | `4dd7bfc` | 2.4.2 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, tmavé posuvníky, odkazy světle modré | Ano |
| prefers-contrast: more | Černý text na bílé, podtržené odkazy, tabulka s výraznými okraji | Ano |
| prefers-reduced-motion: reduce | Karty se zobrazí bez animace, rolování skočí hned, odkazy mění barvu bez přechodu | Ano |
| prefers-reduced-transparency: reduce | Karty mají plnou barvu bez průhlednosti a rozostření | Ano |
| forced-colors: active | Karty mají rámeček v systémové barvě, fokus je vidět | Ano |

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
| 1.1.1 | Non-text Content | A | Splněno | Všechny tři obrázky projektů mají výstižný alt |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video |
| 1.3.1 | Info and Relationships | A | Splněno | Prvky header, nav, main, section, footer, nadpisy h1 až h3, tabulka s caption a th se scope, kontakt v address |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá pořadí na obrazovce |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný text neodkazuje na tvar, barvu ani polohu prvků |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku, orientace není omezená |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka nemá formulář |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené, informace se nepředává jen barvou |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce není zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text 15,8 : 1 ve světlém a 15 : 1 v tmavém schématu, odkazy 6,5 : 1 a 8,9 : 1 |
| 1.4.4 | Resize Text | AA | Splněno | Písmo je v rem, při přiblížení na 200 % se nic neztratí |
| 1.4.5 | Images of Text | AA | Splněno | Všechen text je text, obrázky žádný text neobsahují |
| 1.4.10 | Reflow | AA | Splněno | Na šířce 320 px (přiblížení 400 %) se stránka vodorovně neposouvá, obrázky mají max-width 100 % |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámeček fokusu má kontrast 6,5 : 1 ve světlém a 8,2 : 1 v tmavém schématu |
| 1.4.12 | Text Spacing | AA | Splněno | Ověřeno s line-height 1,5, letter-spacing 0,12em, word-spacing 0,16em a mezerou za odstavcem 2em, nic nepřeteče |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí ani zaostření se nezobrazuje žádný další obsah |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jdou ovládat klávesami Tab a Enter |
| 2.1.2 | No Keyboard Trap | A | Splněno | Tab i Shift+Tab projdou celou stránku, fokus nikde neuvízne |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Animace karet trvá 0,5 s a nic se nepohybuje ani neaktualizuje samo |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic na stránce nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | Odkaz „Přejít na obsah“ na začátku stránky vede na main |
| 2.4.2 | Page Titled | A | Splněno | Titulek „Jiří Kolínek – osobní stránka“ |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá pořadí v HTML |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Text odkazů popisuje cíl: názvy sekcí, e-mail a adresa profilu na GitHubu |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web má jen jednu stránku |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy popisují obsah sekcí |
| 2.4.7 | Focus Visible | AA | Splněno | Pravidlo :focus-visible přidává rámeček 3 px |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není pevně ukotvený prvek, který by zakryl prvek s fokusem |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Nic se neovládá gesty |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až po uvolnění tlačítka, jak je v prohlížeči výchozí |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů je zároveň jejich přístupným názvem |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nic se neovládá pohybem zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce se nic netahá myší |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají výšku aspoň 26 px, odkazy v textu spadají pod výjimku |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Element html má lang="cs" |
| 3.1.2 | Language of Parts | AA | Splněno | Cizí slova jsou jen vlastní jména a odborné výrazy (Meteor Client, KillAura), které se nepřekládají |
| 3.2.1 | On Focus | A | Splněno | Zaostření prvku nic nezmění |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá formulářové prvky |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jen jednu stránku |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web má jen jednu stránku |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Web má jen jednu stránku a nenabízí nápovědu |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formulář |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá formulář |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka nemá formulář |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nemá formulář |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nemá formulář |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používají se jen nativní HTML prvky, navigace má aria-label |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce nejsou stavové zprávy, nic se nemění samo |
