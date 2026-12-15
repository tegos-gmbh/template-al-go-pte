# tegos – Kunden-Repo (PTE)

> Wird über `tegos-gmbh/template-al-go-pte` verteilt. Nicht hier ändern, sondern im Template.
> Repo-spezifisches (Prozesse, Sonderfälle, Architektur) gehört in die `CLAUDE.md` im Repo-Root.

Business-Central-Extensions in AL für einen Kunden (Per-Tenant-Extensions). Antworten auf Deutsch; Code, Captions und Kommentare im Code auf Englisch.

## Aufbau

- Ein Repo mit AL-Go (`.AL-Go/`, `.github/`), darin meist mehrere Apps – eine App ist ein Ordner mit `app.json`:
  - `app` / `core`: Anpassungen am Standard-BC
  - `enwis` / `tegossuite`: Anpassungen an der tegossuite (enwis). **Achtung:** dieser Ordner ist eigener Code, nicht die tegossuite selbst.
  - `migration*`, `rapidstart*`, `POC/`, `temp`: Hilfs-Apps – nur anfassen, wenn die Aufgabe es verlangt
- Arbeite in der App, zu der die Aufgabe gehört; lies vorher dort `app.json` (`dependencies`, `application`, `runtime`, `target`, `idRanges`) und `AppSourceCop.json` (`mandatoryPrefix`).
- `.alpackages` und `.snapshots` nie ändern.

## Referenzcode

Wir hängen ab von tegossuite (tegossuite.Core, WeighME, eANV, CyclicDocuments …), unseren Produkten (TE 365, eDocuments 365, Dispatching 365, Movatix 365, Connect 365 …) und Fremd-Apps (Continia OPplus, ECM, SIEVERS DATEV).
- Bevor du ein Event, eine Tabelle oder ein Interface daraus verwendest: im Quellcode nachsehen, nicht raten, Signaturen exakt übernehmen. Wo der Quellcode lokal liegt, steht in der persönlichen Claude-Konfiguration; sonst in den Symbolen unter `.alpackages`.
- Vor eigener Entwicklung prüfen, ob tegossuite oder ein Produkt das schon kann oder ein Event dafür anbietet.
- Referenzcode (tegossuite, Microsoft, andere Repos) nie ändern.

## Konventionen

- **Präfix** aus `AppSourceCop.json` der betroffenen App (je App verschieden) – für neue Objekte sowie Felder und Aktionen in Extensions.
- **Dateinamen:** `<Prefix><ObjectNameShort>.<ObjectTypeShortPascalCase>.al`, z. B. `ASFSalesHeader.TableExt.al`.
- **Objekt-IDs** über das ID-Ninja-MCP vergeben, nur aus den `idRanges` der App, nie selbst ausdenken.
- **Captions** im Code englisch; Übersetzungen nur in den XLF-Dateien unter `Translations/`, die `.g.xlf` nie von Hand bearbeiten.
- **Modernes AL:** `SetLoadFields` bei Teil-Lesezugriffen, `IsEmpty()` statt `Count()`, `actionref` in `area(Promoted)` statt `Promoted*`-Properties, kein `with`, kein `CaptionML`, Labels statt Text-Konstanten.
- **Events** nach IsHandled-Muster (`OnBefore…(var …; var IsHandled: Boolean)`); fremde Objekte nur über Extensions und Events anpassen.
- **Kein `Commit()`** ohne zwingenden Grund. Schreibzugriffe in `[TryFunction]` sind erlaubt (Cloud-Standard, bei OnPrem-Kunden im Dienst aktiviert).
- **Code-Analyse:** `CodeCop` + `PerTenantExtensionCop`, Ruleset `.vscode/ruleset.json` – Warnungen beheben, nicht unterdrücken.
- `target: OnPrem` erlaubt OnPrem-only APIs, sonst nicht.
- Kein Obsolete-Zyklus nötig, Felder/Objekte dürfen nach Absprache entfernt werden. Datenverlust trotzdem vermeiden: Schema-Änderungen an Tabellen mit Daten nur mit Upgrade-Codeunit.
- Kleinste sinnvolle Änderung, bestehende Architektur respektieren, keine Nebenbei-Refactorings.

## Grenzen

- Nie publishen, deployen, `ForceSync` ausführen oder in eine Kunden-/Produktivumgebung schreiben. Das Business-Central-MCP nur lesend nutzen, außer es wird ausdrücklich anders verlangt.
- Nie committen oder pushen ohne Aufforderung.
- Keine Kundendaten oder Zugangsdaten in Dateien, Commits oder Tickets schreiben.
