# Testování

16. 12. 2026 samostatná dočasná sonda WPF x64 s Document, DockablePane a IExternalEventHandler prošla Release buildem bez varování a chyb. Ve výstupu nebyla žádná Revit API DLL. [Testy BIBIM](BIBIM.md) jsou samostatné. BIM Agent zatím nemá spustitelný projekt ani vlastní testy.

## Automatizace po schválení

Bez Revitu simulovat hodiny, AI stream a úložiště modelu. Počítat volání zápisu. Pro Ask, Plan, odmítnutí, neplatný parametr, změněný dokument, pozměněný návrh, použitý souhlas a zrušení očekávat nulu. U platného návrhu očekávat jedinou dávku. Ověřit chyby poskytovatele, opožděné odpovědi a nepřítomnost testovacího klíče v historii, logu a balíčku.

## Ruční zkoušky – všechny neověřené

Použít Revit 2026.3 (26.3.0.37), dvě místní kopie A a B bez synchronizace. V A vybrat troje dveře, dva prázdné komentáře a jeden „Ponechat“. Před každou zkouškou obnovit výchozí stav.

| ID | Postup a očekávání |
|---|---|
| T1 | Načíst manifest, desetkrát skrýt a otevřít panel, zadat jeden dotaz. Jedna odpověď, ukončení bez chyby |
| T2 | Změnit pohled, výběr, dokument a zavřít všechny dokumenty. Panel vždy ukáže aktuální kontext nebo prázdný stav |
| T3 | Ask vrátí počet 2. Vyžádat zápis, přerušit stream a zopakovat dotaz. UI reaguje, stará odpověď nepřibývá, hodnoty beze změny |
| T4 | Plan navrhne „Prověřit“ pro dva prvky. Ověřit ID a oba rozdíly, odmítnout v Agentu. Žádný zápis |
| T5 | Před obsluhou schválené dávky pozastavit testovací frontu. Přepnout na B, v dalších bězích změnit komentář nebo odstranit prvek. Po obnovení pokaždé zamítnout celou dávku |
| T6 | V testovacím sestavení vyvolat chybu druhého zápisu. První se vrátí. Bez chyby se změní právě dva komentáře, třetí zůstane. Jedno Undo obnoví výchozí stav |
| T7 | Ověřit odmítnutí jiné verze a aktualizace při běžícím Revitu. Na podporované verzi instalovat, aktualizovat a odinstalovat. Ověřit jediný manifest, jeho odstranění a zachování nastavení |

Zapsat verzi doplňku a hostitele, ID testu, skutečný výsledek, stav a anonymizovanou diagnostiku.
