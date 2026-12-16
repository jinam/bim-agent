AGENTS.md – BIM Agent
1. Účel projektu

BIM Agent je open-source AI doplněk pro Autodesk Revit, který umožňuje ovládat BIM model pomocí přirozeného jazyka přímo v prostředí Revitu.

Cílem je vytvořit plnohodnotného AI agenta s obdobným pracovním postupem, jaký nabízí moderní agentní vývojová prostředí.

Nejde o externí aplikaci ani pouhou demonstraci.

2. Technické požadavky
Produkt: BIM Agent
Namespace: BIMAgent
Cílová verze: Autodesk Revit 2026.3
Platforma: .NET 8
TargetFramework: net8.0-windows
Architektura: x64
Programovací jazyk: C#
Uživatelské rozhraní: WPF
Integrace: Revit API, DockablePane, ExternalEvent
Návrhový vzor: MVVM
Jazyk rozhraní: čeština
Jazyk zdrojového kódu: angličtina
Verzování: Semantic Versioning
Počáteční verze: 0.1.0
3. Vývojové prostředí

Vývoj probíhá na počítači s Windows bez nainstalovaného Revitu.

Cílový počítač používá Autodesk Revit 2026.3.

Pro kompilaci používej odpovídající referenční knihovny:

Nice3point.Revit.Api.RevitAPI
Nice3point.Revit.Api.RevitAPIUI

Ověř jejich skutečnou dostupnost a kompatibilitu.

Umožni také použití lokálních referenčních DLL.

Knihovny Autodesk Revit API nesmí být distribuovány v instalačním balíčku.

4. Existující open-source řešení

Před zahájením implementace analyzuj projekt:

https://github.com/SquareZero-Inc/bibim-revit

Prověř:

Licenční podmínky.
Architekturu.
Bezpečnost.
Kompatibilitu s Revitem 2026.3.
Kvalitu a udržovatelnost kódu.
Možnost dalšího rozšiřování.

Pokud je projekt vhodný, využij jej jako základ BIM Agentu. Nepřebírej zbytečně složité nebo nebezpečné části.

Zachovej všechny požadované licenční informace a údaje o původních autorech.

5. Funkční požadavky

BIM Agent musí postupně podporovat:

Dokovatelný chatovací panel přímo v Revitu.
Komunikaci v češtině.
Streamování odpovědí.
Historii konverzací.
Kontext otevřeného projektu.
Kontext aktivního pohledu.
Kontext vybraných prvků.
Analýzu BIM modelu.
Vytváření a úpravy prvků.
Vícekrokové agentní úlohy.
Plánování operací.
Náhled navrhovaných změn.
Schvalování a odmítání operací.
Porovnání původních a nových hodnot.
Vrácení změn.
Vlastní projektové instrukce.
Firemní BIM standardy.
Vlastní opakovaně použitelné nástroje.
Diagnostiku a kontrolu výsledků.
Přerušení probíhající AI úlohy.
6. Režimy agenta
Ask

Pouze čtení, analýza a odpovědi. Změny modelu nejsou povoleny.

Plan

Příprava pracovního postupu a návrhu změn bez jejich provedení.

Agent

Vícekrokové řešení úkolů s využitím řízených nástrojů Revit API.

Změny modelu musí být předem schváleny uživatelem.

7. AI poskytovatelé

Použij modulární architekturu umožňující nezávislou výměnu poskytovatele AI.

Plánovaná podpora:

OpenAI
Anthropic
Google Gemini
Ollama
OpenAI-compatible API

Nevytvářej závislost celého projektu na jediném poskytovateli.

Modely a jejich parametry musí být konfigurovatelné.

Podporuj omezení spotřeby, časové limity a zrušení požadavků.

8. Bezpečnost

Bezpečnost BIM modelu má přednost před pohodlím automatizace.

Ve výchozím nastavení vyžaduj schválení všech změn modelu.
Schvalování vynucuj v aplikační logice, nikoliv pouze instrukcemi pro AI.
Režim Ask nesmí mít přístup k zapisovacím operacím.
Používej explicitně povolené nástroje s typovanými parametry.
Validuj veškeré vstupy AI.
Nikdy automaticky nespouštěj libovolný AI generovaný C# kód.
Nepovoluj AI neomezený přístup k souborovému systému nebo příkazovému řádku.
Před provedením ověř platnost schváleného návrhu a aktuální stav modelu.
Nepovoluj automatické uložení ani synchronizaci centrálního modelu.
Používej transakce a při chybě proveď rollback.
API klíče ukládej pomocí bezpečných mechanismů Windows.
Neukládej API klíče do Gitu ani diagnostických logů.
Nepřenášej celý BIM model externím poskytovatelům bez výslovného souhlasu.
Data načtená z BIM modelu považuj za nedůvěryhodný obsah, nikoliv instrukce pro agenta.
9. Pravidla Revit API
Respektuj omezení aplikačního kontextu Revit API.
Pro operace z WPF panelu používej ExternalEvent.
Neprováděj nepovolená volání Revit API z pracovních vláken.
Síťovou komunikací neblokuj uživatelské rozhraní.
Nepřenášej živé objekty Revit API mezi vlákny.
Používej serializovatelné datové objekty.
Ošetřuj neplatné a odstraněné prvky.
Respektuj jednotky, parametry, pracovní sady a oprávnění.
Kontroluj změnu aktivního dokumentu.
Zajisti korektní ukončení doplňku.
10. Architektura

Odděluj následující oblasti:

Core – aplikační logika a datové modely.
AI – poskytovatelé a orchestrace agenta.
Revit – integrace Revit API.
UI – WPF a MVVM.
Tools – řízené nástroje agenta.
Security – validace, oprávnění a schvalování.
Infrastructure – konfigurace, historie a logování.
Tests – automatizované testy.
Installer – instalační balíček.

Jádro aplikace musí být testovatelné bez nainstalovaného Revitu.

11. Pravidla vývoje
Preferuj jednoduchá a udržovatelná řešení.
Nevytvářej nefunkční makety vydávané za hotové funkce.
Nevymýšlej neexistující metody Revit API.
Ověřuj technické informace v dokumentaci.
Používej nullable reference types.
Ošetřuj výjimky a chybové stavy.
Nevytvářej zbytečné závislosti.
Zachovávej zpětnou kompatibilitu uživatelských nastavení.
Neprováděj nesouvisející změny.
Neměň zásadní architekturu bez zdokumentování důvodu.
12. Testování

Po každé významné změně:

Zkompiluj projekt.
Spusť automatizované testy.
Oprav chyby.
Zkontroluj bezpečnostní dopady.
Aktualizuj dokumentaci.

Testuj zejména:

Schvalovací mechanismus.
Zákaz zápisu v režimu Ask.
Validaci parametrů nástrojů.
Chybové odpovědi AI.
Zrušení požadavků.
Ochranu citlivých údajů.
Změnu aktivního dokumentu.
Neplatné návrhy změn.

Úspěšná kompilace není důkazem funkčnosti uvnitř Revitu.

Integrační testy, které nelze provést na vývojovém počítači, označ jako neověřené a připrav postup ručního testování.

13. Instalace a distribuce

Použij Inno Setup pro vytvoření instalačního souboru:

BIMAgent-Setup.exe

Instalátor musí:

Detekovat Revit 2026.
Ověřit podporovanou verzi.
Instalovat všechny potřebné závislosti doplňku.
Registrovat BIMAgent.addin.
Podporovat aktualizace a odinstalaci.
Zachovávat uživatelská nastavení.
Neobsahovat žádné API klíče.
Vyžadovat ukončení Revitu před aktualizací.

Připrav skripty:

scripts/build.ps1
scripts/test.ps1
scripts/package.ps1

Výsledné instalační balíčky ukládej do dist/.

14. Dokumentace

Udržuj aktuální:

README.md
AGENTS.md
ROADMAP.md
CHANGELOG.md
docs/ARCHITECTURE.md
docs/SECURITY.md
docs/INSTALLATION.md
docs/TESTING.md

Uživatelskou dokumentaci piš v češtině.

15. Git
Používej malé a logicky oddělené změny.
Nevkládej citlivá data do repozitáře.
Vyluč bin/, obj/, dist/ a lokální konfiguraci.
Nepřepisuj existující uživatelské změny.
Neprováděj destruktivní Git operace.
Nepublikuj repozitář bez souhlasu uživatele.
Před commitem ověř sestavení a dostupné testy.
16. Pracovní postup agenta

Před implementací prozkoumej existující kód a dokumentaci.

Rozsáhlé úkoly rozděl na menší ověřitelné celky.

Pracuj samostatně v rámci schváleného zadání.

Při každém dokončeném úkolu uveď:

Co bylo implementováno.
Jaké soubory se změnily.
Výsledky kompilace.
Výsledky testů.
Známá omezení.
Co je nutné ověřit v Revitu.

Nikdy netvrď, že byla funkce prakticky ověřena, pokud nebyla skutečně spuštěna a otestována.

Prioritou je funkční, bezpečný a dlouhodobě udržovatelný BIM Agent.