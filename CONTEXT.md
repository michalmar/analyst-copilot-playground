# Kontext analytického playgroundu

Toto repo je pracovní prostor analytika napříč komponentami cílového systému.
Může sloužit jednomu analytikovi nebo celému týmu. Není to checkout konkrétní
aplikace ani kopie pluginu. Repo je zatím lokální, bez remote a bez načtených
externích podkladů.

## Rozdělení odpovědnosti

| Vrstva | Co je v ní |
| --- | --- |
| Plugin `system-analyst` | Agent, postupy A–E, 4 údržbové skilly a společný katalog zdrojů (repozitáře, DB, API, tracker, dokumentace). |
| Tento playground | Vstupy konkrétních případů, uložené analýzy, doložená rozhodnutí, osobní profil a vlastní projektové skilly. |
| Lokální konfigurace | Zpřístupněné checkouty, explicitní vazby na prostředí/revize; přihlášení je spravované mimo soubory. |
| Aplikační repozitáře | Skutečná implementace, migrace, kontrakty a jejich historie; zůstávají samostatně. |

Společný katalog (`sources.yaml`) záměrně není zkopírovaný do tohoto repa. Při
práci ho načítá plugin. Doplnění nebo opravy sdílených zdrojů se řeší v jeho
zdrojovém repu.

## Lokální zdroje

Volitelný `context.local.yaml` vytvoř podle
[`context.local.example.yaml`](context.local.example.yaml). Vyplň jen skutečně
ověřené bindingy. Šablona obsahuje neaktivní ukázku, žádná připojení.
YAML je dohoda pro čtení agentem, ne automatická konfigurace Copilota.

Adresa nebo cesta nestačí: relace musí mít zdroj opravdu dostupný a uživatel
příslušné oprávnění. Konfigurace sama nestahuje repa, nepřipojuje služby ani
neuděluje přístup. Při práci nad více lokálními repozitáři zpřístupni potřebné
adresáře prostředky dané relace.

Pro každý případ uveď cílové prostředí, release a známou vazbu na revize služeb.
Neznámé hodnoty označ jako neznámé; výchozí větev ani aktuální checkout
nenahrazují informaci o nasazení.

## Tým a schvalování

Vlastnictví modulů, schvalovatelé a týmový proces se doplňují podle konkrétního
projektu (např. přes `assistant-setup`). Nedoplňuj automaticky jména,
odpovědnosti ani schválení. Vybraný TO-BE může být označený za schválený jen na
základě výslovného rozhodnutí nebo doloženého artefaktu.

Začni podklady případu, ne povinným řetězcem všech pěti skillů. L3 je samostatný
vstup. Discovery může skončit otázkami; TO-BE může zůstat podmíněným návrhem.
