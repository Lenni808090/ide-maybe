# ide-maybe

Ein Texteditor in C# für das Terminal. Er unterstützt Dateiauswahl, Zeilennummern, Syntaxhervorhebung sowie Suchen, Ersetzen und Rückgängig/Wiederholen.

![Aufgezeichnete Terminalausgabe mit zwei Treffern der Suche nach project](terminal-vorschau.svg)

## Lokal starten

Du brauchst das **.NET 10 SDK** und ein interaktives Terminal. Der Einstieg wurde unter Windows geprüft.

```powershell
dotnet run --project .\ide-maybe.csproj
```

Der Editor startet im aktuellen Ordner. Wähle im Dateibrowser mit den Pfeiltasten eine Textdatei aus und öffne sie mit **Enter**.

| Taste | Aktion |
| --- | --- |
| Strg+F | Text suchen |
| Strg+H | Suchen und Ersetzen öffnen |
| Tab im Ersetzen-Modus | Zwischen Suchtext und Ersatztext wechseln |
| Enter im Such- oder Ersetzen-Modus | Zum nächsten Treffer springen oder aktuellen Treffer ersetzen |
| Esc | Such- oder Ersetzen-Modus schließen |
| Strg+Z / Strg+Y | Bearbeitung rückgängig machen oder wiederholen |
| Strg+A | Datei speichern |
| Strg+O | Zum Dateibrowser wechseln |
| Strg+Q | Editor beenden |
