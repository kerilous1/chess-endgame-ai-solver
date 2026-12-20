<div align="center">

# 6×6 Chess Endgame AI Search Solver & Visualizer

[![Download Android APK](https://img.shields.io/badge/Download-Android%20APK%20v1.1.0-0F766E?style=for-the-badge&logo=android)](https://github.com/kerilous1/chess-endgame-ai-solver/releases/latest)


https://github.com/user-attachments/assets/8bf506f7-3b29-4865-8859-eca6dbe6b58c



https://github.com/user-attachments/assets/35924de7-599b-4773-9fdf-d94aeb4edd2e


https://github.com/user-attachments/assets/94733a40-cf68-4aef-84ae-e196a00934cb


**A 100% offline Flutter & Pure Dart mobile/desktop application with a plug-and-play AI search engine for solving, visualizing, and benchmarking 6×6 chess endgames across 7 algorithms and all 4 AI search categories.**

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%3E%3D3.4-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-2.6.1-2DD4BF?style=for-the-badge)
![Algorithms](https://img.shields.io/badge/AI%20Algorithms-7%20Across%204%20Categories-818CF8?style=for-the-badge)
![Offline-First](https://img.shields.io/badge/Offline--First-100%25%20Local-F59E0B?style=for-the-badge)
![Bilingual](https://img.shields.io/badge/Localization-AR%20%7C%20EN-A78BFA?style=for-the-badge)
![Tests](https://img.shields.io/badge/Engine%20Tests-11%2F11%20Passing-10B981?style=for-the-badge)

</div>

---

## Live Demo & Screenshots Showcase

### Live Demo Video



### Application Screenshots

| Interactive 6×6 Board & Tactical Vision | Live Algorithm Explainer & Analysis |
| :---: | :---: |
| ![Interactive 6x6 Board & Tactical Vision](docs/media/screenshots/board_tactical.png) | ![Live Algorithm Explainer & Analysis](docs/media/screenshots/explainer_analysis.png) |
| **Benchmark Dashboard & Winner Cards** | **Arabic RTL UI & Strict LTR Chessboard** |
| ![Benchmark Dashboard & Winner Cards](docs/media/screenshots/benchmark_dashboard.png) | ![Arabic RTL UI & Strict LTR Chessboard](docs/media/screenshots/arabic_rtl.png) |

---

## Academic Overview & Problem Formulation (AIM 315)

The **6×6 Chess Endgame AI Search Solver & Visualizer** models forced checkmate planning on a reduced 6×6 chessboard (`a6`–`f1`). It supports five endgame modes out of the box—**KRK** (King + Rook vs. King), **KQK** (King + Queen vs. King), **KRRK** (King + Two Rooks vs. King), **KRBK** (King + Rook + Bishop vs. King), and **Custom** setups—solving against a deterministic Black King defender (**Center-Seeking** or **Smart Evasive**) completely offline on-device.

### AI Formulation & PEAS Summary

| Dimension | Formal Specification in `lib/ai_engine/` |
| :--- | :--- |
| **Agent Type** | **Goal-Based Problem-Solving Agent** using single-agent graph/tree search and heuristic planning to reach checkmate. |
| **PEAS — Performance** | Reach legal checkmate (`SearchStatus.solved`), minimize White moves (`solutionCost`), expanded nodes (`expandedNodes`), peak frontier (`maxFrontierSize`), and wall-clock runtime (`executionTimeMs`). |
| **PEAS — Environment** | **Fully Observable**, **Deterministic**, **Sequential**, **Static**, **Discrete** (`36` squares), and **Single-Agent** (Black's reply is governed by a deterministic policy embedded inside the transition model). |
| **PEAS — Actuators / Sensors** | **Actuators:** Legal White `ChessMove` execution (`MovesEngine.applyMove`). **Sensors:** Full `BoardState` inspection (`pieces`, `boardSize`, `turn`, attack/escape maps). |
| **Initial State** | Any legal 6×6 `BoardState` passing `MovesEngine.validatePosition()` (in-bounds, zero overlaps, one king per side, Chebyshev king gap `> 1`, Black not initially in check, sufficient mating material). |
| **Canonical State Space** | Canonically sorted `BoardState` snapshots (`_canonicalize` + `stateKey` + cached `hashCode`) that automatically deduplicate symmetric positions (e.g., swapped Rooks in `KRRK`). |
| **Transition Model** | `MovesEngine.getSuccessors()` pairs each legal White move with immediate checkmate or Black's deterministic reply (`Center-Seeking` or `Evasive`, capturing undefended material first), using X-ray attack projection (`ignoreBlackKing: true`) and dead-end pruning (stalemates and material blunders). |
| **Goal Test** | `MovesEngine.isCheckmate(state)` — Black King is in check (`isCheck`) with zero legal escape moves (`getBlackKingMoves(state).isEmpty`). |
| **Path Cost** | Uniform cost `stepCost = 1.0` per full White turn (`g(n)` counts White moves to checkmate). |
| **Default Heuristic $h(n)$** | Single built-in admissible heuristic `endgameHeuristic(state)`: `0.0` on checkmate, `max(1, d_edge + 1, ⌈(d_kings - 1) / 2⌉)` for single-major endgames (`KRK`/`KQK`), and `1.0` strict lower bound for multi-piece endgames (`KRRK`/`KRBK`/`Custom`). |

---

## Implemented Search Algorithms (All 7 Across 4 Categories)

All 7 solvers are implemented in **100% Pure Dart** inside `flutter_app/lib/ai_engine/algorithms/` and registered dynamically in `AlgorithmRegistry.registeredAlgorithms`:

| Algorithm (`id`) | Category | Data Structure | Evaluation / Expansion Rule | Time Complexity | Space Complexity | Complete | Optimal |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **BFS** (`bfs`) | Uninformed | FIFO Queue (`Queue`) | `level(n) = depth(n)` | `O(b^d)` | `O(b^d)` | Yes | Yes |
| **DFS** (`dfs`) | Uninformed | LIFO Stack (`List`, `depthCap <= 16`) | `LIFO expansion ≤ depthCap` | `O(b^m)` | `O(b · m)` | No | No |
| **IDS / IDDFS** (`ids`) | Uninformed | Depth-Limited Stack (`onPath`) | `DLS(l = 1, 2, …, d)` | `O(b^d)` | `O(b · d)` | Yes | Yes |
| **Greedy Best-First** (`greedy`) | Informed | Min-Heap (by `h` only) | `f(n) = h(n)` | `O(b^m)` | `O(b^m)` | No | No |
| **A\* Search** (`astar`) | Informed | Binary Min-Heap (`MinHeap`) | `f(n) = g(n) + h(n)` | `O(b^d)` | `O(b^d)` | Yes | Yes |
| **IDA\*** (`ida_star`) | Memory-Bounded | `f`-Threshold DFS Stack (`onPath`) | `f(n) = g(n) + h(n) ≤ limit` | `O(b^d)` | `O(b · d)` | Yes | Yes |
| **Hill Climbing** (`hill_climbing`) | Local Search | Current State Only (8 Restarts) | `argmin h(n′)` (`Random(7)`) | `O(k · b · m)` | `O(1)` | No | No |

---

## Real Experimental Benchmark Results

Measured directly on a physical Android device via `AiEngineRunner.benchmarkAllInBackground` (**Policy:** `Center-Seeking`, **Node Cap:** `50,000`):

### Experiment 1 — KRK Endgame (Optimal Mate in 5)

| Algorithm | Status | Moves (`g`) | Expanded Nodes | Peak Frontier | Time (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **BFS** | Solved | **5** | 926 | 978 | 670.11 |
| **DFS** | Solved | 16 | 1,557 | 157 | 313.39 |
| **IDS** | Solved | **5** | 8,567 | **6** | 5,283.30 |
| **Greedy Best-First** | Solved | **5** | **9** | 97 | **7.52** |
| **A\* Search** | Solved | **5** | 52 | 343 | 40.36 |
| **IDA\*** | Solved | **5** | 80 | **6** | 69.47 |
| **Hill Climbing** | Solved | 36 | 65 | **1** | 40.45 |

### Experiment 2 — Custom KRBK (`WK b2, WR a1, WB b1, BK c6`, Optimal Mate in 4)

| Algorithm | Status | Moves (`g`) | Expanded Nodes | Peak Frontier | Time (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **BFS** | Solved | **4** | 452 | 2,466 | 531.30 |
| **DFS** | Solved | 15 | 6,377 | 162 | 1,335.48 |
| **IDS** | Solved | **4** | 863 | **5** | 873.37 |
| **Greedy Best-First** | Solved | **4** | **407** | 2,328 | 537.24 |
| **A\* Search** | Solved | **4** | 408 | 2,344 | **506.09** |
| **IDA\*** | Solved | **4** | 780 | **5** | 896.57 |
| **Hill Climbing** | Failed (`LOCAL_MINIMUM`) | — | 270 | **1** | 321.25 |

### Key Empirical Takeaways
- **Massive Heuristic Speedup in KRK:** On `KRK`, our admissible `endgameHeuristic` enabled **A\*** (`52` nodes, `40.36 ms`) and **IDA\*** (`80` nodes, `69.47 ms`) to find the exact 5-move optimal mate **~18× fewer expansions and ~16× faster** than uninformed **BFS** (`926` nodes, `670.11 ms`).
- **>99% Peak Frontier Reduction via Memory-Bounded & Linear-Space Search:** Both **IDS** and **IDA\*** matched BFS's optimal checkmate length while slashing peak frontier memory from `978` → `6` (**99.4% reduction**) in KRK and from `2,466` → `5` (**99.8% reduction**) in Custom KRBK.
- **Local-Search Plateau Incompleteness:** **Hill Climbing** maintained strict `O(1)` frontier memory (`1`), but wandered to a 36-move solution on KRK and terminated in a `LOCAL_MINIMUM` plateau on KRBK—vividly illustrating why local search is incomplete on coarse discrete heuristics.

---

## Core Features & Architecture

### User-Facing Features
- **Interactive 6×6 Board with Tap/Drag Setup & Live Validation:** Switch across `KRK`, `KQK`, `KRRK`, `KRBK`, and `Custom` modes, load smart presets or guaranteed-legal random positions, move or swap pieces via Tap-to-Place or Drag-and-Drop, and validate all 9 legality constraints in real time.
- **Tactical Vision & Smooth Playback:** Inline SVG chess pieces (`WK`, `WQ`, `WR`, `WB`, `BK`), White attack-zone shading, pulsing Black King escape dots, check/checkmate halos, animated dashed move arrows, `360ms` `AnimatedPositioned` piece gliding, playback scrubber (`0.5×` / `1×` / `2×`), and keyboard shortcuts (`←`, `→`, `Space`, `Home`, `End`).
- **Live Animated Explainers & Heuristic Telemetry:** Tailored looping `CustomPainter` visualizations for every registered algorithm (`bfs`, `dfs`, `ids`, `greedy`, `astar`, `ida_star`, `hill_climbing`), plain-language bilingual move storytelling (`buildTacticalStory`), and live `g(n)` / `h(n)` / `f(n)` inspection.
- **Benchmark Dashboard with Tap-to-Replay:** Runs all 7 algorithms in a single background `Isolate.run` call, surfaces Winner Cards (Shortest Path, Fastest Execution, Fewest Nodes), auto-generates bilingual analytical takeaways, renders animated comparative bar charts, and loads any solved row directly onto the board on tap.
- **Built-in User Guide & Full Arabic RTL / English LTR Support:** Instant language toggle with a responsive 2-column desktop/tablet workspace and 3-tab mobile layout, while keeping chessboard algebraic coordinates (`a`–`f`, `1`–`6`) strictly LTR.

### Tech Stack (`flutter_app/pubspec.yaml`)

| Technology | Version / Spec | Role |
| :--- | :--- | :--- |
| **Flutter** | `Material 3` + `flutter_localizations` | Cross-platform Android & Desktop UI with native RTL/LTR support |
| **Dart** | `>=3.4.0 <4.0.0` | Zero-dependency Pure Dart AI search engine & background Isolates |
| **flutter_riverpod** | `^2.6.1` | Reactive state management across settings, setup, solver, playback, and benchmarks |
| **flutter_svg** | `^2.0.10+1` | Crisp inline SVG chess piece rendering |
| **google_fonts** | `^6.2.1` | Offline-configured (`allowRuntimeFetching = false`) `Cairo`, `Plus Jakarta Sans`, and `JetBrains Mono` |
| **intl** | `any` | Locale and formatting utilities |
| **flutter_test & flutter_lints** | `^5.0.0` | Automated unit/widget tests (`11/11` AI engine tests passing, `0` analyzer issues) |

### Project Structure

```text
chess_ai_solver/
├── .gitignore
├── README.md                                          # Portfolio overview, benchmarks & setup
├── docs/
│   ├── report/
│   │   └── AIM315_Chess_Endgame_AI_Solver_Report.docx # Academic AIM 315 project report
│   ├── guides/
│   │   ├── TEAM_GUIDE.md                              # Engineering reference handbook (AR)
│   │   ├── TEAM_DEFENSE_GUIDE.md                      # Academic study & 20-question Viva Q&A (AR)
│   │   └── CODE_WALKTHROUGH_GUIDE.md                  # Verbatim code-level walkthrough (AR)
│   └── media/
│       ├── app_demo.mp4                               # Recorded application walkthrough video
│       └── screenshots/                               # UI & benchmark screenshots
└── flutter_app/
    ├── pubspec.yaml
    ├── lib/
    │   ├── main.dart                                  # Offline font setup & ProviderScope root
    │   ├── app.dart                                   # MaterialApp, AR/EN Directionality, Dark Theme
    │   ├── ai_engine/                                 # 100% Pure Dart search engine (Isolate-safe)
    │   │   ├── ai_engine.dart                         # Barrel export
    │   │   ├── search_models.dart                     # Canonical BoardState, ChessMove, MinHeap
    │   │   ├── moves_engine.dart                      # 6×6 rules, X-ray attacks, policies, getSuccessors
    │   │   ├── heuristics.dart                        # Default admissible endgameHeuristic
    │   │   ├── base_algorithm.dart                    # SearchAlgorithm contract, SearchTelemetry
    │   │   ├── algorithm_registry.dart                # Dynamic 7-algorithm plug-and-play registry
    │   │   ├── isolate_runner.dart                    # Isolate.run single & batch benchmark runner
    │   │   └── algorithms/
    │   │       ├── bfs_algorithm.dart                 # Breadth-First Search
    │   │       ├── dfs_algorithm.dart                 # Depth-First Search
    │   │       ├── ids_algorithm.dart                 # Iterative Deepening Search (IDS)
    │   │       ├── greedy_algorithm.dart              # Greedy Best-First Search
    │   │       ├── astar_algorithm.dart               # A* Search
    │   │       ├── ida_star_algorithm.dart            # Iterative Deepening A* (IDA*)
    │   │       └── hill_climbing_algorithm.dart       # Steepest-Ascent Hill Climbing (8 Restarts)
    │   ├── core/
    │   │   ├── l10n/                                  # Bilingual AppStrings & storytelling builders
    │   │   ├── providers/                             # 5 decoupled Riverpod NotifierProviders
    │   │   ├── theme/                                 # Cyber-Slate Dark Neon colors & offline typography
    │   │   └── widgets/                               # GlassCard, NeonButton, radar loader, metric chips
    │   └── features/
    │       ├── benchmark/                             # BenchmarkDashboard & BenchmarkBarChart
    │       ├── board_setup/                           # InteractiveChessBoard, SVGs, overlays, setup panel
    │       ├── explainer/                             # AlgorithmExplainerCard & CustomPainter animations
    │       ├── playback/                              # PlaybackBar & keyboard shortcuts
    │       ├── solver/                                # Dynamic AlgorithmSelectorPanel
    │       ├── telemetry/                             # HeuristicInspectorCard & TacticalStoryCard
    │       └── workspace/                             # Responsive WorkspaceScreen, TopBar, GuideModal
    └── test/
        ├── ai_engine_test.dart                        # 11/11 rules, heuristic & 7-algorithm proofs
        ├── core_layer_test.dart                       # Localization, theme & Riverpod provider tests
        ├── board_and_playback_test.dart               # Coordinates, gliding & playback tests
        └── widget_test.dart                           # End-to-end UI smoke tests
```

---

## Extending the Engine (Plug-and-Play in 2 Steps)

Every UI selector, category pill, animated explainer, and benchmark row reads dynamically from `AlgorithmRegistry.all`, requiring **zero UI modifications** to add a new solver:

1. **Create a Pure Dart solver class in `flutter_app/lib/ai_engine/algorithms/`** extending `SearchAlgorithm` and implementing `solve(BoardState start, ...)` using `MovesEngine.getSuccessors(...)`, `SearchTelemetry`, and `reconstructPath(...)` / `buildStepsFromTransitions(...)`.
2. **Register one line in `flutter_app/lib/ai_engine/algorithm_registry.dart`** inside `AlgorithmRegistry.registeredAlgorithms` (and optionally export it in `lib/ai_engine/ai_engine.dart`).

---

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/kerilous1/chess-endgame-ai-solver.git

# 2. Enter the Flutter application directory
cd chess-endgame-ai-solver/flutter_app

# 3. Install dependencies
flutter pub get

# 4. Run on a connected device, emulator, or desktop
flutter run

# 5. Run static analysis (0 issues)
flutter analyze

# 6. Run the AI engine unit tests (11/11 passing)
flutter test test/ai_engine_test.dart

# 7. Build a standalone offline ARM64 Android release APK
flutter build apk --release --target-platform android-arm64
```

---

## Documentation, Report & Team

| Resource | Description | Link |
| :--- | :--- | :--- |
| **Academic Project Report** | Full AIM 315 course report with methodology, formulations, and empirical evaluation | [`docs/report/AIM315_Chess_Endgame_AI_Solver_Report.docx`](./docs/report/AIM315_Chess_Endgame_AI_Solver_Report.docx) |
| **Engineering Team Guide (AR)** | Concise Arabic architecture & `lib/ai_engine/` API reference | [`docs/guides/TEAM_GUIDE.md`](./docs/guides/TEAM_GUIDE.md) |
| **Viva Defense & Q&A Guide (AR)** | PEAS, worked 6×6 numeric examples, and 20 defense Q&As with code citations | [`docs/guides/TEAM_DEFENSE_GUIDE.md`](./docs/guides/TEAM_DEFENSE_GUIDE.md) |
| **Code-Level Walkthrough (AR)** | Verbatim code-level trace across core engine files, all 7 algorithms, and UI layers | [`docs/guides/CODE_WALKTHROUGH_GUIDE.md`](./docs/guides/CODE_WALKTHROUGH_GUIDE.md) |

### Course & Project Team

- **Course:** AIM 315 — Artificial Intelligence Project (Department of Artificial Intelligence, Faculty of Computer Science & Information Systems, October 6 University)
- **Supervision:** Dr. Reham Hassan | Eng. Ahmed Ismail & Eng. Shaimaa Anwar

| Team Member | Student ID | GitHub |
| :--- | :---: | :--- |
| **Kerilous Samy Sedky** | `24003868` | [@kerilous1](https://github.com/kerilous1) |
| **Maged Khaled Abdelghaffar** | `24007607` | — |
| **Amr Maged Abdelhamid** | `24003014` | — |
