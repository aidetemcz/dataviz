# looker/

Přepis reportu z Looker Studia (`58bfb851-3d32-4fac-b528-fa1d9eae0cb5`) do statických stránek v tomto repu.

## Co je v původním reportu

| Stránka v Lookeru | Zdroj dat | Jak se plní |
|---|---|---|
| `kIV1C` | GA4 + sociální sítě | GA4 automaticky, sociální sítě ručně |
| `p_k8n2m8s6pd` | GA4 + sociální sítě | GA4 automaticky, sociální sítě ručně |
| `p_ev5o6t54bd` | Google Sheets na Disku (pravděpodobně `Events_Looker`) | ručně v tabulce |
| `p_6xb9ro7tpd` | statická data | jednou |

Obsah grafů zatím neznáme: Looker Studio není z prostředí, kde to připravujeme, dostupné. Potřebujeme screenshoty nebo PDF export každé stránky.

## Tabulka `Events_Looker`

Listy po letech: `2022—23 Events/Target`, `2024 Events/Target`, `2025 Events/Target`, `2025 data`, `2026 Events/Target`, `Eva_2026 Events/Target`, `Online/In-person`.

Pozor, struktura se mezi roky liší:
- **2025:** jeden řádek na typ akce a sloupce `Events` a `People`, čísla s mezerou jako oddělovačem tisíců (`2 452`).
- **2026:** dva řádky hlavičky, měsíce zvlášť pro počet akcí a pro počet lidí, sloupec `CELKEM` a pomocné sloupce (překlad, mapování na Airtable). Typy akcí jsou číslované (`1 - Training in staff rooms`).

Při převodu se to musí sjednotit do jednoho dlouhého formátu: `rok, měsíc, typ_akce, akce, lidé`.

## Plán (návrh)

1. **Statická stránka:** data přepsat přímo do HTML, stejně jako u ostatních stránek v repu.
2. **Tabulky z Disku:** skript stáhne listy jako CSV, sjednotí je a uloží `data/events.csv`. Stránka si CSV načte.
3. **Návštěvnost:**
   - Historii z GA4 vyexportovat jednou (GA4 Data API nebo export CSV) do `data/traffic_ga4.csv` a dál ji neměnit.
   - Nová data z Vercel Web Analytics pravidelně stahovat do `data/traffic_vercel.csv`.
   - Stránka obě řady spojí podle webu a dne a vyznačí, kde u kterého webu končí GA4 a začíná Vercel. GA4 počítá jinak než Vercel, takže v místě přechodu bude zlom v číslech.
4. **Sociální sítě:** ruční tabulka na Disku zůstane jako dosud a stahuje se stejně jako bod 2.
5. **Aktualizace:** GitHub Action jednou denně spustí skripty a commitne nová CSV. GitHub Pages pak stránku přegeneruje.
