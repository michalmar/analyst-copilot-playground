# Analytické případy

Každý případ má vlastní adresář a `input.md`. Pro nový případ zkopíruj
[`_template/input.md`](_template/input.md) do vhodně pojmenovaného adresáře.
Používej skutečný klíč z trackeru (např. JIRA), pokud existuje; jinak místní
identifikátor, nikoli vymyšlený klíč.

Ukázkové případy zahrnují prázdné šablony i průchozí cvičení:

| Případ | Ukázkový účel | Stav podkladů |
| --- | --- | --- |
| [DEMO-001-discovery](DEMO-001-discovery/input.md) | Nový požadavek / úprava (Scénář A) | Ukázková šablona, obsah nenačtený. |
| [DEMO-002-feature](DEMO-002-feature/input.md) | Nová vlastnost / stav (Scénáře A–D) | Ukázková šablona, obsah nenačtený. |
| [DEMO-003-l3-incident](DEMO-003-l3-incident/input.md) | Eskalovaná chyba po releasu (Scénář E) | Ukázková šablona, symptomy a release neznámé. |
| [DEMO-004-portfolio-transition](DEMO-004-portfolio-transition/input.md) | Přechod projektu do stavu „Probíhá“: skill i [Dynamic Workflow](DEMO-004-portfolio-transition/workflow.md). | Syntetický vstup je připravený; rozhodnutí a výstupy vznikají při cvičení. |

## Výstupy podle potřeby

| Soubor | Kdy vzniká |
| --- | --- |
| `discovery.md` | Strukturování požadavku a podobná zadání. |
| `as-is.md` | Ověřená analýza aktuálního chování v uvedené revizi. |
| `to-be.md` | Návrh změny s variantami a dopady. |
| `decisions.md` | Doložený výběr varianty, schválení a původ rozhodnutí. |
| `handover.md` | Příprava vývoje/testování z vybraného řešení. |
| `l3.md` | Incident, hypotézy, release rozdíly a diagnostický další krok. |

Nevytvářej všechny soubory automaticky. Pro obálku výsledku lze použít
[`../templates/analysis.md`](../templates/analysis.md); konkrétní obsah určuje skill.
U každého výstupu zachovej rozsah, cílovou verzi, skutečně prohlédnuté revize,
zdroje, stav ověření, hypotézy a otázky. Dřívější AI výstup není novým důkazem.

Rozhodnutí zapisuj jen podle výslovného vyjádření nebo originálního artefaktu.
Neznámé očekávané výsledky testů označ jako mezery. Uložení návrhu není schválení
ani založení položek v trackeru.
