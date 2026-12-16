# BIBIM AI – rozhodnutí z 16. 12. 2026

Posouzena [revize feea707](https://github.com/SquareZero-Inc/bibim-revit/blob/feea7077d0f072aea9813733ed8b8bb8be452ce2/README.md) projektu SquareZero-Inc/bibim-revit. Jde o cílenou kontrolu zdrojů a sestavení, nikoli kompletní bezpečnostní audit.

## Licence

Copyright 2026 SquareZero Inc. [Apache License 2.0](https://github.com/SquareZero-Inc/bibim-revit/blob/feea7077d0f072aea9813733ed8b8bb8be452ce2/LICENSE) umožňuje úpravy a distribuci. Při distribuci odvozeného díla přiložit licenci, označit upravené soubory, zachovat příslušná autorská a další oznámení ve zdrojích a případné relevantní údaje NOTICE. Samostatně zkontrolovat [licence závislostí](https://github.com/SquareZero-Inc/bibim-revit/blob/feea7077d0f072aea9813733ed8b8bb8be452ce2/THIRD-PARTY-NOTICES.md) podle skutečně dodávaných verzí. V této fázi nebyl převzat kód ani grafika.

## Technická zjištění

- BibimApp zavádí doplněk a pás karet. Panel propojuje React/TypeScript přes WebView2 s C#. LlmOrchestrationService řídí poskytovatele, nástroje a opravy. Roslyn kompiluje a analyzuje návrh. [BibimExecutionHandler](https://github.com/SquareZero-Inc/bibim-revit/blob/feea7077d0f072aea9813733ed8b8bb8be452ce2/Bibim.Core/BibimExecutionHandler.cs#L445) volá metodu reflexí s přístupem k aplikaci. Náhled vrací transakční skupinu zpět.
- Přínosem jsou oddělené služby, ochrana klíčů přes DPAPI, náhled, ověřování výsledků a testy. Statickou kontrolu lze konfiguračně vypnout. Rollback modelu nevrací vedlejší účinky mimo dokument. Už samotný náhled vykonává kód. Diagnostické artefakty mohou obsahovat zadání a projektová data.
- Přidávání poskytovatelů usnadňuje společná orchestrace. Změny pracovního postupu komplikují rozsáhlé části třídy panelu (samotný Bridge přibližně 75 kB), dvojí frontendový a .NET build a podpora více verzí Revitu.

## Kompatibilita

[Projekt](https://github.com/SquareZero-Inc/bibim-revit/blob/feea7077d0f072aea9813733ed8b8bb8be452ce2/Bibim.Core/Bibim.Core.csproj) má konfiguraci R2026. V dočasné kopii jsme nastavili RevitSdkPath na složku s oběma referencemi Nice3point a omezili sestavení na .NET 8.

~~~powershell
dotnet build Bibim.Core/Bibim.Core.csproj -c R2026 -p:TargetFrameworks=net8.0-windows "-p:RevitSdkPath=$refs"
dotnet test Bibim.Core.Tests/Bibim.Core.Tests.csproj "-p:RevitSdkPath=$refs"
~~~

Výsledek sestavení byl 0 chyb a 0 varování. Testy BIBIM prošly 151/151. Potvrzena kompilace C# vůči API 2026.3. Frontend, distribuce, načítání závislostí a běh v Revitu nebyly testovány.

## Rozhodnutí

Fork by urychlil získání chatu a více poskytovatelů. Po výměně webového panelu, generátoru kódu a vykonavatele by však hlavní tok vyžadoval nové testy od vstupu po zápis. Doporučuji vlastní architekturu. Cena je nové UI a adaptéry, proto začneme jedním poskytovatelem a jedinou editací. Zachováme princip odděleného návrhu, souhlasu a kontroly výsledku.
