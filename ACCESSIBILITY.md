# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 95| 100 |
| WAVE (Errors a Contrast Errors) | 0|0 |
| Test klávesnicí | funguje| funguje |

## Nalezené problémy a jejich opravy


| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nedostatečný kontrast odkazu v tmavém režimu (poměr 1,9:1 místo min. 4,5:1) | Lighthouse | `9c2c13d` | 1.4.3 |
| Chybějící výchozí hodnoty CSS proměnných pro světlý režim a nekonzistentní barva rámečků/focusu | Lighthouse / kontrola kódu | `acd885d` | 1.4.3, 1.4.11 |
| Chybějící sémantické prvky a atributy přístupnosti v HTML (např. `alt` popisky / přeskočení navigace) | WAVE / test klávesnicí | `f82c8ad` | 1.1.1, 2.4.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | tmavy rezim | v poradku |
| prefers-contrast: more | oramované obrázky z projektu | v poradku |
| prefers-reduced-motion: reduce | nic | vporadku |
| prefers-reduced-transparency: reduce | rozmzany background karty| v poradku  |
| forced-colors: active | zakladni barvy | v poradku  |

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
| 1.1.1 | Non-text Content | A | Splněno | Obrázky mají `alt` (nebo `alt=""` u dekorativních). |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Není audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Není předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Není předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Není živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Není předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické HTML (`<header>`, `<nav>`, `<main>`, `<footer>`), nadpisy, `<label>`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | DOM pořadí odpovídá zobrazení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny nespoléhají jen na barvu, tvar či polohu. |
| 1.3.4 | Orientation | AA | Splněno | Funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Nejsou pole pro osobní údaje. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou odlišeny i podtržením (`prefers-contrast: more`). |
| 1.4.2 | Audio Control | A | Nevztahuje se | Žádný automatický zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast ≥ 4,5:1 v CSS proměnných (`--barva-*`). |
| 1.4.4 | Resize Text | AA | Splněno | Jednotky `rem`/`em`, zvětšení na 200 % bez rozbití. |
| 1.4.5 | Images of Text | AA | Splněno | Text je v HTML/CSS, ne v obrázcích. |
| 1.4.10 | Reflow | AA | Splněno | Mobile-first `min-width` v `em`, bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámečky a `:focus-visible` mají kontrast ≥ 3:1. |
| 1.4.12 | Text Spacing | AA | Splněno | Rozestupy textu nerozbíjí layout. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Žádné hover/focus popupy ani tooltips. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Vše ovladatelné klávesnicí (`Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Žádná past na klávesnici. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Žádné jednopísmenné zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Žádný automatický obsah; `prefers-reduced-motion: reduce`. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Žádné blikání nad limit. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link na `#main` a sémantické landmarky. |
| 2.4.2 | Page Titled | A | Splněno | Výstižný `<title>` na každé stránce. |
| 2.4.3 | Focus Order | A | Splněno | Logické pořadí `Tab` podle DOM. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Jasný text odkazů v kontextu. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jednoduchý web s přímou navigací. |
| 2.4.6 | Headings and Labels | AA | Splněno | Výstižné nadpisy a popisky. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` s `outline: 3px solid var(--barva-focus)`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Fokus není překryt fixními prvky. |
| 2.5.1 | Pointer Gestures | A | Splněno | Stačí prosté kliknutí/klepnutí. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Akce proběhne při `click` (uvolnění). |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odpovídá přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Žádné ovládání pohybem/nakláněním. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Žádné přetahování (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Cíle ≥ 24×24 px nebo dostatečný `gap`. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Cizí výrazy mají `lang="..."`. |
| 3.2.1 | On Focus | A | Splněno | Focus nemění kontext ani nepřesměrovává. |
| 3.2.2 | On Input | A | Splněno | Změna vstupu neodesílá ani nepřesměrovává sama. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Stejná navigace napříč webem. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky stejně pojmenované i stylované. |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Kontakt konzistentně v patičce. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Není formulář s chybami. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Nejsou formulářová pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Není validace formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Žádné právní/finanční/citlivé transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Žádné vícekrokové formuláře. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Žádné přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní HTML elementy (`<a>`, `<button>`, `<nav>`, `<main>`). |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Žádné dynamické stavové zprávy. |

