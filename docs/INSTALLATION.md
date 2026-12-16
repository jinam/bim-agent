# Prostředí a plán instalace

Kontrola 16. 12. 2026 na Windows x64 10.0.19045 bez Revitu. SDK 8.0.428, MSBuild 17.11.71 a Windows Desktop Runtime 8.0.34 fungují přes C:\Program Files\dotnet\dotnet.exe. V aktuální relaci nejsou dotnet, git ani ISCC v PATH. Před vývojem doplnit PATH nebo použít úplnou cestu. Inno Setup 7.1.1 je nainstalovaný. Kompilátor lze spustit přímo z cesty `C:\Program Files\Inno Setup 7\ISCC.exe` bez změny PATH. Pracovní složka neobsahovala .git.

## Reference

Z NuGet byly obnoveny [RevitAPI](https://www.nuget.org/packages/Nice3point.Revit.Api.RevitAPI/2026.3.0) a [RevitAPIUI](https://www.nuget.org/packages/Nice3point.Revit.Api.RevitAPIUI/2026.3.0). Obě ref/net8.0 DLL mají FileVersion 26.3.0.37 podle cílové [aktualizace Autodesk 2026.3](https://help.autodesk.com/cloudhelp/2026/ENU/RevitReleaseNotes/files/2026updates/RevitReleaseNotes_2026updates_2026_3_html.html).

Ověřená konfigurace pro budoucí projekt Revit s UseWPF=true a PlatformTarget=x64 při prázdném RevitApiDir

~~~xml
<ItemGroup Condition="'$(RevitApiDir)' == ''">
  <PackageReference Include="Nice3point.Revit.Api.RevitAPI" Version="[2026.3.0]" PrivateAssets="all" ExcludeAssets="runtime" />
  <PackageReference Include="Nice3point.Revit.Api.RevitAPIUI" Version="[2026.3.0]" PrivateAssets="all" ExcludeAssets="runtime" />
</ItemGroup>
~~~

Alternativně při zadání -p:RevitApiDir=... použít výhradně lokální Reference s HintPath na RevitAPI.dll a RevitAPIUI.dll a Private=false. Chybějící či verzí odlišnou dvojici odmítnout. Lokální cestu neukládat do Gitu. Dnes byl lokální režim ověřen na BIBIM s kopiemi referencí z NuGet.

## Plán balíčku

Inno Setup vytvoří dist/BIMAgent-Setup.exe. Ověří Revit 2026 a podporované sestavení 26.3.0.37, při aktualizaci vyžádá ukončení Revitu. Nasadí doplněk s potřebnými závislostmi a BIMAgent.addin do registrace Addins pro 2026. Aktualizace i odinstalace zachovají uživatelská nastavení. Kontrola obsahu odmítne knihovny Autodesk API, tajemství a lokální konfiguraci.
