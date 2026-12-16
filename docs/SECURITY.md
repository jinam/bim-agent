# Bezpečnostní pravidla návrhu

- Ask dostane pouze čtecí nástroje. Plan navíc sestavuje návrh. Pouze Agent může předložit návrh k provedení. Režim ověřuje i vykonavatel. Změnu režimu řídí uživatel.
- Neznámé operace a pole odmítnout. Kontrolovat typy, délky, rozsahy, jednotky a příslušnost k výběru. Žádné generované C#, shell, obecný přístup k souborům, automatické ukládání ani synchronizace.
- Souhlas vznikne výhradně v UI nad úplným rozdílem. Jednorázový záznam v paměti svázat s relací dokumentu, revizí, režimem, cíli a otiskem uspořádaných kroků včetně starých a nových hodnot. Změna, odmítnutí či zrušení souhlas ruší.
- V kontextu API před zápisem ověřit souhlas a aktuální dokument, pohled, výběr, existenci prvků, původní hodnoty, typ a zapisovatelnost parametrů, pracovní sady a oprávnění. Při nesouladu vyžádat nový návrh. Při chybě nebo zrušení před potvrzením rollback. Po potvrzení žádné skryté kompenzační zápisy.
- Texty modelu jsou nedůvěryhodná data. Projektové instrukce a firemní standardy nesmějí rozšířit oprávnění. Externě posílat jen potřebné údaje, pro počty stačí agregace. Přenos celého modelu v první verzi nepodporovat.
- Klíče chránit DPAPI pro aktuálního uživatele. Historii ukládat lokálně s možností smazání. Do diagnostiky jen ID operace, stav, počty a čas. Vyloučit klíče, prompty, odpovědi a hodnoty modelu. Nastavit časový, krokový a tokenový limit pro celou úlohu.
