# Plán implementace

Po schválení následují etapy 1–5 pro verzi 0.1.0. Každá vyžaduje úspěšný Release build, průchod dosavadních testů, bezpečnostní kontrolu a aktualizaci dokumentace. Kódy T odkazují na [testovací protokol](docs/TESTING.md).

| Etapa | Výstup | Kritéria dokončení |
|---|---|---|
| 0 · Průzkum | Analýza a návrh | Obě DLL odpovídají 26.3.0.37, sonda kompiluje, návrh předložen |
| 1 · Základ | Řešení, Core, Security, scripts/build.ps1 a scripts/test.ps1 | Bez Revitu projdou oba režimy referencí, ve výstupu 0 DLL Revitu. Otestovány 3 režimy proti čtení, plánování a zápisu |
| 2 · Hostitel | Manifest, český panel, ExternalEvent, kontext | T1–T2. Po 10 otevřeních panelu jediná obsluha požadavku |
| 3 · Ask | První adaptér, stream, historie, přerušení | T3 a testy chybného JSON, HTTP 429, timeoutu, limitu spotřeby a zrušení. Po restartu lze otevřít historii |
| 4 · Plan | Návrhy komentářů a rozdíly | T4 ukáže dvě změny. Neznámý nástroj, cizí prvek a chybný typ zamítnuty. Plan otevře 0 zápisových transakcí |
| 5 · Agent a vydání | Schválený zápis, Undo, scripts/package.ps1 a Inno Setup | T1–T7 projdou na cíli. Opakovaný souhlas i změněný plán zamítnuty. Balíček bez klíčů a DLL Revitu |
| 6 · Rozšíření | Více kroků, tvorba, vlastní nástroje, projektové a firemní pokyny | Vytvořit stěnu a nastavit parametr v jednom schváleném plánu. Chyba druhého kroku zanechá 0 nových stěn. Dva profily standardů a nový nástroj projdou kontrolou oprávnění |
| 7 · Poskytovatelé | Doplnění všech pěti adaptérů | Každý projde testy streamu, zrušení, limitů a chyb a jedním živým dotazem bez změny Core |

Bez cílového počítače lze pokračovat v nezávislých testech jádra. Integrační kritéria zůstávají otevřená a vydání čeká.
