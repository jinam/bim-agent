# Návrh architektury 0.1.0

Jeden doplněk v procesu Revitu. Namespace BIMAgent, C#, nullable, x64, net8.0-windows. České texty UI, anglické názvy v kódu. Níže jsou hranice modulů, samostatné projekty mají vznikat podle potřeb testování.

| Modul | Odpovědnost |
|---|---|
| Core | Případy užití, režimy, neměnné datové objekty, smlouvy pro adaptéry. Bez WPF, Revitu a SDK poskytovatelů |
| UI | WPF UserControl v DockablePane, MVVM, chat, režim, přerušení, rozdíly a souhlas |
| AI | Orchestrace a IChatProvider pro OpenAI, Anthropic, Gemini, Ollama a OpenAI-compatible API. Konfigurovatelný model, parametry a limity |
| Tools | Katalog povolených operací, schémata a typované návrhy. Bez přímého přístupu k dokumentu |
| Security | Pravidla režimů, validace rozsahu a jednorázových souhlasů |
| Revit | IExternalApplication, registrace panelu, fronta, čtení, zápis, transakce a sestavení závislostí |
| Infrastructure | Windows DPAPI, verzovaná konfigurace s migracemi, lokální historie a diagnostika |
| Tests / Installer | Testy jádra s náhradami adaptérů, integrační protokol a Inno Setup |

Adaptéry implementují rozhraní Core. Pouze Revit odkazuje na Autodesk DLL. AI nemá rozhraní pro zápis ani vydání souhlasu.

## Od dotazu po zápis

1. Panel vloží požadavek s identifikátorem do sériové fronty a vyvolá ExternalEvent.Raise(). Obsluha IExternalEventHandler.Execute zkontroluje aktivní dokument a pořídí omezený snímek pohledu a výběru. Bez dokumentu vrátí stav UI.
2. Mezi vlákny procházejí jen serializovatelné hodnoty. Síť běží asynchronně mimo obsluhu Revitu, stream aktualizuje UI přes Dispatcher. Zrušené a opožděné odpovědi se zahodí podle ID.
3. Pro první scénář nástroj načte instanční komentáře vybraných dveří. Prázdné hodnoty vybere místní logika. AI navrhne text, aplikace sestaví přesné rozdíly podle UniqueId. Plan skončí zde.
4. V režimu Agent následuje [schválení](SECURITY.md). Další ExternalEvent znovu načte cíle. Jedna transakce provede dávku. Před potvrzením ověří hodnoty, při chybě vrátí celou dávku. Úspěch oznámí až po potvrzeném výsledku transakce a opětovném čtení. Pozdější nesoulad hlásí uživateli s možností nativního Undo.
5. Při zavírání zrušit požadavky, dokončit čekající úlohy se stavem zrušeno, odpojit události a uvolnit ExternalEvent.

[Autodesk – External Events](https://help.autodesk.com/cloudhelp/2026/ENU/Revit-API/files/Revit_API_Developers_Guide/Advanced_Topics/Revit_API_Revit_API_Developers_Guide_Advanced_Topics_External_Events_html.html)
