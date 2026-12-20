# ide-maybe

Ein experimenteller Texteditor in C# für das Terminal. Er unterstützt Dateiauswahl, Zeilennummern, Syntaxhervorhebung sowie Suchen, Ersetzen und Rückgängig/Wiederholen.

![Aufgezeichnete Terminalausgabe mit zwei Treffern der Suche nach project](terminal-vorschau.svg)

## Lokal starten

Du brauchst das **.NET 10 SDK** und ein interaktives Terminal. Der Einstieg wurde unter Windows geprüft.

```powershell
dotnet build ide-maybe.csproj
dotnet run --project .\ide-maybe.csproj
```

Der Editor startet im aktuellen Ordner. Wähle im Dateibrowser mit den Pfeiltasten eine Textdatei aus und öffne sie mit **Enter**.

| Taste | Aktion |
| --- | --- |
| Strg+F | Text suchen |
| Strg+H | Suchen und Ersetzen öffnen / Ersetzen umschalten |
| Tab im Ersetzen-Modus | Zwischen Suchtext und Ersatztext wechseln |
| Enter / Umschalt+Enter im Suchmodus | Zum nächsten / vorherigen Treffer springen |
| Enter / Umschalt+Enter im Ersetzen-Modus | Treffer ersetzen / alle Treffer ersetzen |
| Esc | Such- oder Ersetzen-Modus schließen |
| Strg+Z / Strg+Y | Bearbeitung rückgängig machen oder wiederholen |
| Strg+A | Datei speichern (nicht alles auswählen!) |
| Strg+O | Zum Dateibrowser wechseln |
| Strg+Q | Editor beenden |
| Umschalt+Pfeiltasten | Text auswählen |

## Tutorial

1. Öffne eine Kopie einer Textdatei im Dateibrowser.
2. Tippe zwei Zeilen, etwa «Projekt Alpha» und «Projekt Beta».
3. Markiere einen Teil des Textes mit Umschalt+Pfeiltasten und probiere Rückgängig sowie Wiederholen aus.
4. Öffne mit Strg+F die Suche nach Projekt. Springe zwischen den beiden Treffern und beende den Suchmodus mit Esc.
5. Nutze Strg+H und den Ersetzen-Modus, um Projekt durch Beispiel zu ersetzen.
6. Speichere mit Strg+A. Strg+O öffnet wieder den Dateibrowser. Bei ungespeicherten Änderungen warnt der Editor vor dem Verwerfen.
7. Beende den Editor mit Strg+Q.

## Architektur

| Bereich | Quellcode |
| --- | --- |
| Textpuffer und Cursor | [src/Backend/Buffer.cs](src/Backend/Buffer.cs) |
| Dateien und Dateibrowser | [src/Backend/Files](src/Backend/Files) |
| Eingaben und Zustandswechsel | [src/Backend/States](src/Backend/States) |
| Suchen und Ersetzen | [src/Backend/SearchReplace](src/Backend/SearchReplace) |
| Undo und Redo | [src/Backend/Redo](src/Backend/Redo) |
| Rendering und Syntaxhervorhebung | [src/Frontend](src/Frontend) |

Der Editor ist ein Prototyp, keine vollständige IDE. Verwende Testkopien für Bearbeitungsexperimente. Im ursprünglichen Arbeitsordner existiert ein lokales Testprojekt unter tests/, das nicht Teil dieses Repositories ist.
