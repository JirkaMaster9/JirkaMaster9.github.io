# Osobní stránka

Osobní stránka Jiřího Kolínka s krátkým představením, projekty (hra v Godotu, doplněk pro Meteor Client a nastavení Linuxu), přehledem dovedností a kontaktem. Stránka je napsaná v čistém HTML a CSS a splňuje WCAG 2.2 na úrovni AA.

Nasazená verze: https://jirkamaster9.github.io/

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `min-width: 40em`, `60em`, `80em` | Navigace se z řádků pod sebou přeskupí do jednoho řádku, projekty se rozloží do tří sloupců a na širokém monitoru se obsah zúží, aby se stránka dala pohodlně číst na každé velikosti displeje. |
| `prefers-color-scheme: dark` | Barvy v CSS proměnných se přepnou na tmavé a posuvníky ztmavnou, aby stránka neoslňovala uživatele s tmavým režimem. |
| `prefers-contrast: more` | Text je černý na bílé, odkazy jsou podtržené, tabulka má výrazné okraje a za textem není obrázek, aby se stránka dobře četla lidem se slabším zrakem. |
| `prefers-reduced-motion: reduce` | Vypne se animace karet, plynulé rolování i přechod u odkazů, protože pohyb může lidem způsobit nevolnost nebo je rozptylovat. |
| `prefers-reduced-transparency: reduce` | Poloprůhledné pozadí karet s rozostřením se nahradí plnou barvou, aby text na kartách měl jasné a čitelné pozadí. |
| `forced-colors: active` | Karty dostanou rámeček a fokus barvu zvýraznění v systémových barvách, protože v tomto režimu zmizí pozadí a vlastní barvy. |
| `prefers-color-scheme: dark` a `prefers-contrast: more` | Stránka zůstane tmavá a text je bílý na černé, aby vyšší kontrast nepřepnul uživatele s tmavým režimem do světlého schématu. |
