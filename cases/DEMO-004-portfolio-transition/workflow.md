# Jak projít DEMO-004 v Copilotu

Začni [zadáním případu](input.md). V místní relaci otevřené nad playgroundem
ověř, že vidíš agenta `system-analyst` z pluginu verze **0.2.0 nebo novější**
a registrované workflow `system-analyst-case`. Například se zeptej:
„Je v této relaci dostupné Dynamic Workflow `system-analyst-case`?“
Pokud chybí podpora nebo povolení rozšíření, použij ruční cestu níže.
Pro příklad není potřeba tracker, přístup k poště ani lokální konfigurace zdrojů.

## Krátká ukázka agenta a skillu

Vyber agenta `system-analyst` a zadej:

> Použij `analyst-discovery` pro `cases/DEMO-004-portfolio-transition/input.md`.
> Jako zdroj použij jen S1 z `cases/DEMO-004-portfolio-transition/discover.json`.
> Odděl požadavek od nedoloženého současného chování. Vypiš jednu nejdůležitější
> otázku a další otevřený bod, obojí s odkazem na S1. Rozhodnutí nedoplňuj.
> Pokud budeš návrh ukládat, ulož ho do tohoto případu jako `discovery.md`.

Výstup ručního průchodu lze porovnat s prvním během workflow, ale nelze jím
nahradit identifikátor dokončeného běhu. Bez workflow lze po potvrzení rozsahu
samostatně použít `requirement-motivation`, `analyst-to-be`,
`requirements-specification` a `logical-data-model`, výsledek prověřit pomocí
`analysis-validation` a po schválení použít `analyst-handover`. Pokud současné
chování nelze ověřit, označ návrh cílového stavu za podmíněný.

## Tři samostatné běhy workflow v jedné relaci

### 1. Rozbor podnětu (`discover`)

> Spusť Dynamic Workflow `system-analyst-case` s obsahem
> `cases/DEMO-004-portfolio-transition/discover.json` jako argumenty.
> Spusť pouze tento běh. Vrať identifikátor běhu, `revision`, výsledek a otázky.

Při stavu `awaiting-scope` si analytik přečte otázky a zapíše vlastní odpovědi
do [rozhodnutí o rozsahu](decisions.md#rozsah-a-odpovědi). Pro názorné cvičení
si může vybrat jednu ze dvou variant: **A — nula bodů přechod blokuje**,
nebo **B — nula bodů vyvolá varování, ale samotná nula přechod neblokuje**.
Samostatně určí formát zadání a zobrazení termínu a vyjasní další blokující
otázky, které běh našel. Jsou to volby pro cvičení, ne schválená pravidla.

### 2. Analýza a nezávislá revize (`analyze`)

Po potvrzení rozsahu požádej ve stejné relaci o `system-analyst-case`
s těmito argumenty. Zástupné hodnoty nahraď skutečnými údaji:

```json
{
  "mode": "analyze",
  "redacted": true,
  "discoveryRunId": "<identifikátor dokončeného discover>",
  "scope": {
    "reference": "cases/DEMO-004-portfolio-transition/decisions.md#rozsah-a-odpovědi",
    "revision": "<revision z výsledku discover>",
    "clarification": "<potvrzený rozsah, vybraná varianta a odpovědi analytika>"
  }
}
```

Analytické podúlohy připraví motivaci, proces, požadavky a logický datový model.
Jiný podagent porovná návrh se zdrojem. Pokud je výsledek `blocked`, vyřeš nález
a spusť nový `analyze`; při změně zdroje začni novým `discover`. Při
`awaiting-analyst` ulož podle potřeby návrh do `analysis.md` a zapiš výslovné
rozhodnutí ke konkrétní revizi do [schválení analýzy](decisions.md#schválení-analýzy).
Teprve potom požádej o krok mimo workflow:

> Použij `analyst-handover` nad schválenou revizí analýzy případu DEMO-004
> a záznamem v `decisions.md`. V `handover.md` připrav uživatelský příběh,
> kritéria přijatelnosti a testy pro povinné údaje, jeden bod, nula bodů a
> schválený formát termínu. Udrž vazby na skutečná ID požadavků a S1.
> Nepřidávej neschválené chování, nevytvářej tickety ani kód.

### 3. Kontrola předání (`review-handover`)

Spusť třetí běh opět ve stejné relaci. Použij identifikátor a revizi
**dokončeného `analyze`**, nikoli údaje z `discover`. Do `handover` předej
samotný text návrhu, ne cestu k souboru.

```json
{
  "mode": "review-handover",
  "redacted": true,
  "analysisRunId": "<identifikátor dokončeného analyze>",
  "decision": {
    "reference": "cases/DEMO-004-portfolio-transition/decisions.md#schválení-analýzy",
    "revision": "<revision z výsledku analyze>",
    "excerpt": "<výslovné rozhodnutí analytika včetně schváleného rozsahu>"
  },
  "handover": "<text návrhu předání z handover.md>"
}
```

Při stavu `blocked` návrh oprav nebo vrať do analýzy, pokud se má změnit
schválené pravidlo. Stav `awaiting-release-decision` znamená, že se kontrola
vrátila analytikovi. Pro workshop zde skonči: **nic nepředávej do vývoje**.

Referenční dokumentace:
[Dynamic Workflow v pluginu](https://github.com/michalmar/analyst-copilot-marketplace/blob/main/docs/dynamic-workflow.md).
