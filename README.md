# hockey-team-management
# Informační systém pro správu hokejového týmu – Hockey Team Manager

## Krátký popis
Webový informační systém sloužící trenérům, hráčům a vedení hokejového klubu ke správě tréninků, zápasů, docházky, výkonů hráčů, trestů, statistik a klubových událostí.

## Cíl systému a cílová skupina
Systém má usnadnit organizaci hokejového týmu a zpřehlednit všechny informace o hráčích a jejich účasti. Slouží zejména:

- **Trenérům** – pro plánování tréninků a zápasů, vedení statistik hráčů.
- **Manažerům klubu** – pro evidenci hráčů, smluv, plateb a zdravotních dokumentů.
- **Hráčům** – pro sledování tréninkového plánu, své účasti a výkonů.
- **Rodičům mladších hráčů** – pro kontrolu docházky a informací o zápasech.

Systém nahrazuje papírové tabulky, přenáší komunikaci do jednoho místa a automaticky počítá statistiky (absence, góly, asistence, tresty, atd.).

## Základní funkce (role a oprávnění)

### Hráč
- Přihlášení do osobního profilu.
- Zobrazení kalendáře tréninků a zápasů.
- Potvrzení/odmítnutí účasti na tréninku nebo zápase.
- Náhled vlastních statistik (góly, asistence, tresty, hodnocení).
- Prohlížení klubových oznámení.

### Rodič (u mladších hráčů)
- Stejný přístup jako hráč + možnost reagovat za dítě.
- Přehled plateb členských příspěvků.

### Trenér
- Správa soupisky hráčů (přidání, odebrání, úprava údajů).
- Plánování tréninků a zápasů (datum, místo, instrukce).
- Záznam docházky (přítomen / omluven / neomluven).
- Zapisování statistik zápasů:
  - Góly
  - Asistence
  - Vyloučení a délka trestů
  - Úspěšnost brankářů
- Vyhodnocení výkonnosti hráčů.

### Manažer klubu (Admin)
- Úprava oprávnění uživatelů.
- Evidence smluv, zdravotních prohlídek, plateb příspěvků.
- Export statistik (např. PDF / Excel).
- Správa klubových oznámení a dokumentů.

## Spravovaná data

| Název dat | Popis |
|----------|-------|
| **Hráč** | jméno, pozice, datum narození, kontakty, statistiky, zdravotní dokumentace |
| **Trénink** | datum, čas, hala, účast, poznámky trenéra |
| **Zápas** | datum, soupeř, výsledek, sestava, statistiky výkonů |
| **Statistiky** | góly, asistence, vyloučení, čas na ledě, úspěšnost brankáře |
| **Docházka** | účast hráčů na trénincích a zápasech |
| **Uživatelé** | role, přístupová práva, přihlašovací údaje |
| **Klubové události** | soustředění, turnaje, schůzky, interní oznámení |

## Shrnutí
Systém slouží jako centrální nástroj pro řízení hokejového týmu. Automatizuje evidenci docházky, vede statistiky výkonů hráčů a zlepšuje komunikaci mezi trenéry, hráči a vedením klubu. Díky jednotné databázi zvyšuje přehlednost a efektivitu organizace celého týmu.
