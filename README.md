# MyChessAnalyzer
![img.png](img.png)
A desktop chess application written in **Java Swing**. Play a game against a bot or against yourself while the **Stockfish** engine evaluates the position and every move in real time.

The project was created as coursework for an Object-Oriented Programming course.

---

## Features

- **Play against a bot** with *Easy / Medium / Hard* difficulty (strength is limited via Stockfish's `UCI_Elo`, range 1320–3190).
- **Solo mode**: both sides move on the same board, handy for reviewing your own games.
- **Side selection**: White, Black or Random.
- **Real-time analysis**: a separate Stockfish process continuously analyzes the current position.
- **Evaluation bar** next to the board shows who is better and by how much.
- **Move classification** with a badge on the board: *Best, Excellent, Good, Inaccuracy, Mistake, Blunder*.
- **Accuracy** of each player in percent, similar to popular chess sites.
- **Move list** in SAN notation with a classification for every move.
- **Game navigation**: first, previous, next, last, plus **take back** (undo a move).
- **"Show analysis"** toggle to hide all hints and play "blind".
- Vector (SVG) pieces that look sharp at any window size.
- Moves by click-click or drag-and-drop.

## How the analysis works

1. Stockfish returns a position evaluation in centipawns (`cp`) or "mate in N".
2. `WinChance` converts the evaluation into **White's winning chance** (0–100 %) using a logistic curve: 0 cp gives 50 %, about +300 cp gives 75 %.
3. `MoveClassifier` compares the winning chance before and after a move. The difference (how many percent the moving side lost) determines the move class:

   | Winning chance lost | Move class |
   |---|---|
   | the move matches the engine's best move | **Best** |
   | < 2 % | Excellent |
   | < 5 % | Good |
   | < 10 % | Inaccuracy |
   | < 20 % | Mistake |
   | ≥ 20 % | **Blunder** |

4. `AccuracyCalculator` maps each move's loss to an accuracy value with an exponential curve (a loss of 0 gives 100 %) and averages it over all of the player's moves.

## Architecture

The application follows an **MVC-like** structure: the model knows nothing about the UI, and the UI passes user actions to the controller through callbacks.

```
Main ──► starts 2 Stockfish processes, builds the window and wires everything together
 │
 ├─ GameController ── the "conductor": accepts moves, asks the bot to reply,
 │                    runs analysis, updates the board, eval bar and move list
 │
 ├─ model/      game state (no Swing at all)
 ├─ engine/     communication with Stockfish over the UCI protocol
 ├─ analysis/   math: winning chance, move classification, accuracy
 └─ ui/         Swing components
```

| Package | Classes | Responsibility |
|---|---|---|
| `chess` | `Main`, `GameController` | Entry point; connects the model, engines and UI. |
| `chess.model` | `GameModel`, `GameResult`, `MoveResult` | Board, move history, current position, game result (built on the *chesslib* library). |
| `chess.engine` | `PipeEngine`, `Bot`, `Analyzer`, `Evaluation` | `PipeEngine` launches `stockfish.exe` and exchanges text with it via stdin/stdout. `Bot` picks a move at limited strength. `Analyzer` analyzes positions and caches the deepest evaluation per FEN. `Evaluation` parses an `info ... score ... pv ...` line. |
| `chess.analysis` | `WinChance`, `MoveClassifier`, `MoveClass`, `MoveReview`, `AccuracyCalculator` | Turn engine evaluations into winning chance, move class and accuracy. |
| `chess.ui` | `MainFrame`, `BoardPanel`, `EvalBar`, `MoveListPanel`, `NavigationPanel`, `GameOptionPanel`, `PieceIcons`, `MoveHandler` | Window, board with drag-and-drop, eval bar, move list, navigation buttons and game settings. |

Communication with Stockfish is asynchronous (`CompletableFuture`), so the UI does not freeze while the engine is thinking. All Swing component updates run on the Swing thread (`SwingUtilities.invokeLater`).

## Requirements

- **JDK 21** or newer
- **Maven 3.9+** (or IntelliJ IDEA, which has Maven built in)
- **Windows** (the engine path in the code is `stockfish/stockfish.exe`)
- **Stockfish** 16 or newer (see below)

Maven dependencies are downloaded automatically:

- [chesslib](https://github.com/bhlangonijr/chesslib) 1.3.6 (chess rules, move generation, FEN/SAN), via the JitPack repository
- [JSVG](https://github.com/weisj/jsvg) 2.2.0 (rendering SVG pieces)
- slf4j-nop (silences library logging)

## Installing Stockfish

`stockfish.exe` is about 100 MB, so **it is not stored in this repository**.

1. Download Stockfish for Windows from the official site: <https://stockfishchess.org/download/>.
2. Extract the archive and rename the executable (e.g. `stockfish-windows-x86-64-avx2.exe`) to **`stockfish.exe`**.
3. Put it in the `stockfish/` folder at the project root:

```
MyChessAnalyzer/
└── stockfish/
    └── stockfish.exe
```

The path is relative, so the program must be started from the project root (that must be the working directory). If the file is not found, the program shows `Engine not found: <full path>`.

## Building and running

### In IntelliJ IDEA

1. `File → Open` and select the project folder (IDEA detects `pom.xml` automatically).
2. Open `src/main/java/chess/Main.java` and click the green ▶ button next to the `main` method.
3. If the program cannot find the engine, check in `Run → Edit Configurations…` that the **Working directory** points to the project root.

### From the command line

```powershell
mvn clean compile
```

```powershell
mvn exec:java "-Dexec.mainClass=chess.Main"
```

Run both commands from the project root.

## Project structure

```
MyChessAnalyzer/
├── pom.xml
├── stockfish/
│   ├── Copying.txt          Stockfish GPL v3 license
│   ├── README.md            Stockfish README
│   └── stockfish.exe        (not in the repository, download separately)
└── src/main/
    ├── java/chess/
    │   ├── Main.java
    │   ├── GameController.java
    │   ├── model/
    │   ├── engine/
    │   ├── analysis/
    │   └── ui/
    └── resources/
        ├── pieces/          SVG pieces (wK.svg, bQ.svg, ...)
        └── badges/          PNG move-classification icons
```

## Stockfish license

This project **uses** the [Stockfish](https://stockfishchess.org/) chess engine, which is distributed under the **GNU General Public License v3**. Stockfish runs as a separate process and is not part of this project's source code. The full license text is in [`stockfish/Copying.txt`](stockfish/Copying.txt).

## Author

Ivan Stelmakh, OOP coursework.
