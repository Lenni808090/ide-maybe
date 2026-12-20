# ide-maybe

Experimental C# terminal text editor with its own text buffer, file browser, syntax highlighting, search/replace and undo/redo.

## Start

Requires .NET 10 SDK and a real interactive terminal. Run `dotnet build ide-maybe.csproj` then `dotnet run --project ide-maybe.csproj`. Program.cs currently hardcodes the original workspace path. If your clone is elsewhere, change the path passed to StateManager in [src/Program.cs](src/Program.cs).

## Tutorial

1. Open a disposable text file from the explorer using the arrow keys and Enter.
2. Type text and move the cursor with the arrow keys. Shift + arrow selects text.
3. Try Ctrl+Z (undo) and Ctrl+Y (redo).
4. Ctrl+F opens search; type a term and use Enter / Shift+Enter to navigate matches. Escape leaves search.
5. Ctrl+H switches to the search/replace interface; the search mode handles Ctrl+H for toggling replace.
6. **Ctrl+A saves** (not select-all!). Ctrl+O returns to the explorer; if unsaved changes exist, you are warned before discarding them.
7. Ctrl+Q closes the program; save first.

| Layer | Source |
| --- | --- |
| Editing and cursor | src/Backend/Buffer.cs |
| File operations | src/Backend/Files |
| Commands and interaction | src/Backend/States |
| Search/replace | src/Backend/SearchReplace |
| Undo and redo | src/Backend/Redo |
| Rendering and highlighting | src/Frontend |

The application is a prototype, not a full IDE. The controls above come from EditorState and FileExplorerState. Use test copies, especially when testing destructive editing operations. The original workspace has a local test project under tests/, which is not part of this repository. The tutorial has not been manually exercised in an interactive terminal.
