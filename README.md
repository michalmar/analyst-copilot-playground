# Analyst Copilot playground

Univerzální pracovní repo pro systémového nebo byznys analytika: vstupy
požadavků a incidentů, analytické výstupy a doložená rozhodnutí. **Agent, skilly,
společný katalog zdrojů a volitelné Dynamic Workflow jsou v pluginu
`system-analyst`, ne v tomto repu.**

Playground není implementací cílového systému a nemá automatický přístup
k repozitářům, databázím ani trackeru. Pro reálné analytické případy a interní
data ho provozuj jako privátní repo s řízeným přístupem.

## Začít pracovat

1. Naklonuj a otevři tuto složku jako pracovní repo v Copilot aplikaci.
2. Pokud plugin ještě není dostupný, nainstaluj ho z marketplace
   [`analyst-copilot-marketplace`](https://github.com/michalmar/analyst-copilot-marketplace).
   V **Customize → Installed** ověř dostupnost pluginu, vyber agenta
   `system-analyst` a ověř, že skilly pocházejí z něj.
3. Samostatně zajisti přístup k potřebným zdrojům. Volitelně zkopíruj
   `context.local.example.yaml` na ignorovaný `context.local.yaml`, nastav
   `template_only: false` a vyplň skutečné bindingy. Neukládej hesla ani tokeny.
4. Volitelně spusť `assistant-setup` pro doplnění pracovního profilu týmu.
5. Vyber demo případ nebo vytvoř nový podle
   [`cases/_template/input.md`](cases/_template/input.md).

**Průchozí ukázka:** [DEMO-004 — přechod projektu do stavu „Probíhá“](cases/DEMO-004-portfolio-transition/workflow.md)
ukazuje stejný syntetický případ s agentem a skillem i s Dynamic Workflow
z pluginu 0.2.0. Zahrnuje připravené vstupy a místa pro rozhodnutí analytika.

Příklady zadání:

> Použij `analyst-discovery` pro `cases/DEMO-001-discovery/input.md`. Pokud je
> tracker dostupný, načti skutečné zadání; jinak si vyžádej redigovaný text.
> Strukturalizuj požadavek, hledej podobná zadání v dostupných zdrojích a uveď
> mezery. Ulož výsledek do `cases/DEMO-001-discovery/discovery.md`. Nic v trackeru neměň.

> Použij `analyst-as-is` pro tento případ a ověř chování v cílovém releasu.
> Ulož analýzu do jeho `as-is.md`.

> Použij `analyst-to-be` nad požadavkem a ověřenou AS-IS analýzou; navrhni dvě
> varianty a ulož je do `to-be.md`. Neoznačuj žádnou za schválenou.

> Vybraný návrh je schválený v přiloženém rozhodnutí. Použij `analyst-handover`,
> připrav AC a testy do `handover.md`. Nic v trackeru nezakládej.

> Použij `analyst-l3-analysis` pro `cases/DEMO-003-l3-incident/input.md`.
> Porovnej dostupné postižené a poslední funkční revize; ulož hypotézy a další
> ověření do `l3.md`.

A–D nejsou automatický řetězec. Ukázkové případy v `cases/` jsou obecné demo
šablony bez skutečných externích dat.

## Obsah

| Cesta | Účel |
| --- | --- |
| `AGENTS.md`, `CONTEXT.md` | Projektové instrukce a pravidla pracovního prostoru. |
| `context.local.example.yaml` | Neaktivní šablona lokálních vazeb, nikoli kopie katalogu. |
| `cases/` | Jednotlivé požadavky/incidenty a jejich výstupy. |
| `templates/analysis.md` | Společná obálka ukládaného analytického výstupu. |

Podrobnosti: [`CONTEXT.md`](CONTEXT.md), [`cases/README.md`](cases/README.md).

## Bezpečné ukládání

Používej pouze syntetické nebo redigované podklady bez osobních/zákaznických
identifikátorů a tajných údajů. Před uložením i sdílením zkontroluj obsah.
Ignorované adresáře nejsou bezpečným úložištěm citlivých dat.

Výstupy ukládej jako návrhy s odkazy, revizemi, jistotou a otevřenými otázkami.
Commit ani publikování analýzy není automatickou součástí práce agenta.
