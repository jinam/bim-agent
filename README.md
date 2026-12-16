# BIM Agent

Český open-source asistent přímo v Autodesk Revitu 2026.3. Návrh verze **0.1.0** čeká na schválení. Doplněk ani instalátor zatím nejsou k dispozici.

## Ke schválení

Doporučuji vlastní C# jádro a dokovatelný WPF panel s MVVM. Z BIBIM AI využijeme jako inspiraci plánování, náhled a kontrolu výsledku. Jeho spouštění vygenerovaného C# i webové UI bychom museli nahradit. Viz [analýza BIBIM a ověření kompatibility](docs/BIBIM.md).

Navrhuji pro první verzi [etapy 1–5](ROADMAP.md) a jeden scénář s vybranými dveřmi.

| Režim | Zadání | Výsledek |
|---|---|---|
| Ask | Kolik vybraných dveří nemá komentář? | Počet bez zápisu |
| Plan | Navrhni doplnění hodnoty „Prověřit“ do prázdných komentářů. | Seznam prvků a hodnot před a po |
| Agent | Doplň tyto komentáře. | Po schválení a kontrole jedna vratná změna |

Výběr prvního poskytovatele a licence vlastního kódu zůstává otevřený.

- [Architektura](docs/ARCHITECTURE.md) a [bezpečnost](docs/SECURITY.md)
- [Vývojové prostředí a instalace](docs/INSTALLATION.md)
- [Testy na cílovém počítači](docs/TESTING.md)
- [Pravidla projektu](AGENTS.MD) a [historie změn](CHANGELOG.md)
