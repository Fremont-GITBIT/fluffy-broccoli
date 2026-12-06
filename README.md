# Digital Notebook

A JavaFX desktop notebook built as a first-year Java project. Its freeform canvas supports drawing, translucent highlighting, shapes, text boxes and simple tables.

## Project layout

| File | Purpose |
| --- | --- |
| [Main.java](src/main/java/digitalnotebook/Main.java) | Launches the app and handles the canvas and notebook files |
| [HighlighterFactory.java](src/main/java/digitalnotebook/highlighter/HighlighterFactory.java) | Creates translucent highlighting strokes |
| [ShapeFactory.java](src/main/java/digitalnotebook/shapes/ShapeFactory.java) | Creates rectangles, circles and lines |

## Run locally

You need a JDK and a compatible JavaFX SDK. Open a terminal in the repository root, then set `PATH_TO_FX` to the JavaFX SDK's `lib` folder.

**Windows (PowerShell):**

```powershell
$env:PATH_TO_FX = "C:\path\to\javafx-sdk\lib"
$sources = Get-ChildItem src/main/java -Recurse -Filter *.java | ForEach-Object { $_.FullName }
javac --module-path "$env:PATH_TO_FX" --add-modules javafx.controls -d out $sources
java --module-path "$env:PATH_TO_FX" --add-modules javafx.controls -cp out digitalnotebook.Main
```

**macOS/Linux:**

```bash
export PATH_TO_FX="/path/to/javafx-sdk/lib"
find src/main/java -name '*.java' -print0 | xargs -0 javac --module-path "$PATH_TO_FX" --add-modules javafx.controls -d out
java --module-path "$PATH_TO_FX" --add-modules javafx.controls -cp out digitalnotebook.Main
```

The app stores notebook data locally under `notebooks/`. That folder and compiled output are ignored by Git.
