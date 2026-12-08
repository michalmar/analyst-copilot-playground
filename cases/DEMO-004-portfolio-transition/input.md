# DEMO-004 — přechod projektu do stavu „Probíhá“

| Pole | Hodnota |
| --- | --- |
| Účel | Předvést práci agenta `system-analyst` i Dynamic Workflow `system-analyst-case` na stejném případu. |
| Zdroj | [Syntetický výňatek S1 v `discover.json`](discover.json), verze `demo-v1`. Zobecněná rekonstrukce jednoho příkladu z přílohy s pravidly portfolia: část o změně stavu, termínu a ukazateli přidělených zdrojů. |
| Rozsah | Ruční pokus přejít do stavu „Probíhá“: povinné údaje, termín a kontrola, zda je k projektu přidělen alespoň jeden bod. |
| Mimo rozsah | Další stavové přechody, změny alokací, limity kapacity pracovníků, integrace, fyzická databáze a samotný vývoj. |
| Prostředí a release | Výuková ukázka; žádná existující aplikace ani ověřený release. |
| Schválení | Žádné. [Záznam rozhodnutí](decisions.md) vyplní analytik při cvičení. |

## Zadání

Správce portfolia chce při zahájení projektu vidět, co ještě chybí. Výňatek
popisuje existenci a odkaz na požadavek, dokončené zhodnocení, manažera, termín
a přidělené body. U nulové alokace ale mluví současně o podmínce zahájení
i o červeném upozornění. Z toho neplyne, zda má nový nástroj přechod zakázat.
Ani dva zmíněné formáty termínu nelze bez rozhodnutí považovat za jeden formát.

S1 je výukový vstup, ne kopie originálu, doklad o chování existujícího nástroje
ani potvrzené zadání. Neobsahuje skutečné položky portfolia ani osobní údaje.

## Co má ukázka ověřit

- Agent dohledá obě nejasnosti v S1 a označí je jako otázky pro analytika.
- Po lidském rozhodnutí analýza rozliší pokus s úplnými údaji a jedním bodem
  od pokusu se stejnými údaji a nulou bodů. Jeden bod je míra alokace, ne počet lidí.
- Po schválení návrhu lze dohledat vazbu **S1 → požadavek → vývojová položka →
  kritérium přijatelnosti → test**. Očekávaný výsledek testu s nulou bodů musí
  odpovídat vybrané variantě. Bez rozhodnutí zůstane otevřený.

[Postup pro skilly i workflow](workflow.md)
