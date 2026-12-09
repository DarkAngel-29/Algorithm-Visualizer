# AlgoLab — Interactive Algorithm Visualizer

Learn algorithms by watching them work.

[Live Demo](https://algorithm-visualizer-ten-sigma.vercel.app/#/hub) ·
[GitHub
Repository](https://github.com/DarkAngel-29/Algorithm-Visualizer)

------------------------------------------------------------------------

## Overview

**AlgoLab** is an interactive, browser-based algorithm visualization
platform built to make important algorithmic concepts easier to
understand. Instead of only reading pseudocode or looking at a final
output, users can follow an algorithm through its individual execution
steps.

The platform brings together visual representations, step explanations,
pseudocode highlighting, playback controls, and complexity information.
It currently includes seven algorithm modules covering sorting,
backtracking, dynamic programming, network flow, graph algorithms, and
string matching.

**Try it here:**
<https://algorithm-visualizer-ten-sigma.vercel.app/#/hub>

## Algorithms included

| Algorithm                   | Category / Technique                | Time Complexity | Space Complexity |
|-----------------------------|-------------------------------------|----------------:|-----------------:|
| Merge Sort                  | Sorting · Divide and Conquer        |      O(n log n) |             O(n) |
| N-Queens                    | Backtracking                        |           O(N!) |             O(N) |
| 0/1 Knapsack                | Dynamic Programming                 |        O(n × W) |         O(n × W) |
| Matrix Chain Multiplication | Dynamic Programming                 |           O(n³) |            O(n²) |
| Edmonds–Karp Maximum Flow   | Network Flow · BFS augmenting paths |       O(V × E²) |         O(V + E) |
| Bellman–Ford                | Graph · Edge relaxation             |        O(V × E) |             O(V) |
| KMP String Matching         | String · LPS + pattern matching     |        O(m + n) |             O(m) |

Here, `n` is the number of elements/items/matrices as applicable, `W` is
the knapsack capacity, `V` is the number of graph vertices, `E` is the
number of graph edges, and `m` and `n` denote pattern and text lengths
for KMP.

### 1. Merge Sort

A divide-and-conquer sorting algorithm that recursively divides an array
into smaller segments, sorts them, and merges the sorted segments. The
visualization follows the splitting, comparison, writing, and
merge-completion stages.

### 2. N-Queens Problem

A backtracking problem that places `N` queens on an `N × N` chessboard
so that no two queens attack one another. The visualization represents
candidate placements, conflicts, safe placements, backtracking, and
discovered solutions.

### 3. 0/1 Knapsack

A dynamic programming problem that selects items to maximize total value
without exceeding a given capacity. Each item can either be selected or
excluded. The module visualizes the DP table and the reconstruction of
selected items.

### 4. Matrix Chain Multiplication

A dynamic programming algorithm that finds the most efficient
parenthesization for multiplying a sequence of matrices. It evaluates
candidate split positions using cost and split tables, then presents the
optimal parenthesization and minimum scalar multiplication count.

### 5. Maximum Flow — Edmonds–Karp

A network-flow algorithm that repeatedly finds augmenting paths using
breadth-first search in the residual network. The module visualizes flow
updates, residual capacities, bottleneck capacity, and the minimum cut
information.

### 6. Bellman–Ford Shortest Path

A single-source shortest-path algorithm that repeatedly relaxes graph
edges. It supports negative edge weights and detects reachable
negative-weight cycles. The visualization follows distance updates, edge
relaxation, and path information.

### 7. KMP String Matching

The Knuth–Morris–Pratt algorithm searches for occurrences of a pattern
in a text without repeatedly moving backward through the text. It first
builds the Longest Proper Prefix which is also a Suffix (LPS) table,
then uses that table to guide pattern matching.

------------------------------------------------------------------------

## Platform features

- **Seven interactive algorithm modules** across multiple algorithmic
  paradigms.
- **Step-by-step execution** to inspect how an algorithm progresses.
- **Playback controls** to play, pause, move forward or backward, reset,
  and replay an execution.
- **Timeline scrubbing** to jump to a selected execution step.
- **Adjustable playback speed** for slower learning or faster
  demonstrations.
- **Live step explanations** describing the current operation.
- **Pseudocode panel** with the active line highlighted and an option to
  copy the pseudocode.
- **Complexity panel** showing best-, average-, and worst-case time
  complexity, auxiliary space, paradigm, and an algorithm description.
- **Algorithm-specific visualizations**, including arrays, chessboards,
  DP tables, matrix-chain cost/split tables, flow networks, graph
  distances, and string-matching state.
- **Algorithm hub** that lists the available modules and their
  complexity information.
- **Dark claymorphism interface** with responsive layouts and animated
  UI elements.

The exact visualization and available inputs vary by algorithm module.

## How to use

1.  Open the [live
    application](https://algorithm-visualizer-ten-sigma.vercel.app/#/hub).
2.  Browse the algorithm cards in the hub.
3.  Select an algorithm to open its visualization.
4.  Use the controls to play or pause the execution, step through it,
    reset it, or move along the timeline.
5.  Change the playback speed to inspect complex operations at a
    comfortable pace.
6.  Read the live explanation and follow the highlighted pseudocode
    line.
7.  Refer to the complexity panel to understand the algorithm’s
    efficiency.

## Technology stack

| Technology      | Role                                         |
|-----------------|----------------------------------------------|
| React 19        | Component-based user interface               |
| TypeScript      | Typed application and algorithm-step models  |
| Vite            | Development server and production build      |
| Tailwind CSS    | Utility-first styling and responsive layouts |
| Framer Motion   | UI animation support                         |
| Lucide React    | Interface icons                              |
| Canvas Confetti | Confetti effects                             |
| Oxlint          | Code linting                                 |

The application is a client-side React application. Its algorithm
execution and visualizations are implemented in the frontend; the
supplied project does not require a backend service to run the included
modules.

## Project architecture

The code is organized around algorithm implementations, a shared step
model, playback state, reusable visualization components, and individual
pages.

``` text
Algorithm-Visualizer/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── algorithms/
│   │   ├── backtracking/
│   │   │   └── nQueens.ts
│   │   ├── dp/
│   │   │   └── knapsack.ts
│   │   ├── flow/
│   │   │   └── edmondsKarp.ts
│   │   ├── graph/
│   │   │   └── bellmanFord.ts
│   │   ├── matrix/
│   │   │   └── matrixChain.ts
│   │   ├── sorting/
│   │   │   └── mergeSort.ts
│   │   └── string/
│   │       └── kmp.ts
│   ├── components/
│   │   ├── layout/
│   │   │   └── Navbar.tsx
│   │   └── visualizer/
│   │       ├── flow/
│   │       ├── graph/
│   │       ├── knapsack/
│   │       ├── matrix/
│   │       ├── nqueens/
│   │       ├── string/
│   │       ├── ArrayInput.tsx
│   │       ├── ArrayVisualizer.tsx
│   │       ├── CodePanel.tsx
│   │       ├── ComplexityPanel.tsx
│   │       ├── PlaybackControls.tsx
│   │       ├── StepExplanation.tsx
│   │       └── Legend.tsx
│   ├── engine/
│   │   ├── playback.ts
│   │   └── types.ts
│   ├── hooks/
│   │   └── useAlgorithmPlayback.ts
│   ├── pages/
│   │   ├── AlgorithmsHubPage.tsx
│   │   ├── BellmanFordPage.tsx
│   │   ├── KMPPage.tsx
│   │   ├── KnapsackPage.tsx
│   │   ├── MatrixChainPage.tsx
│   │   ├── MaxFlowPage.tsx
│   │   ├── MergeSortPage.tsx
│   │   └── NQueensPage.tsx
│   ├── utils/
│   │   ├── arrayUtils.ts
│   │   └── navigation.ts
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

### Main architectural parts

- **`src/algorithms/`** — contains the algorithm implementations and
  step generators. Each generator produces execution steps that the UI
  can display.
- **`src/engine/types.ts`** — defines shared TypeScript models for
  algorithm steps, metadata, and algorithm-specific state.
- **`src/engine/playback.ts`** — defines playback speed configuration.
- **`src/hooks/useAlgorithmPlayback.ts`** — manages playback state,
  current step, timers, speed selection, navigation between steps, and
  reset behavior.
- **`src/components/visualizer/`** — contains reusable controls and
  algorithm-specific visual components.
- **`src/pages/`** — contains the individual algorithm pages and the
  algorithm hub.
- **`src/App.tsx`** — coordinates page selection and hash-based
  navigation.

## Run locally

### Prerequisites

- [Node.js](https://nodejs.org/) (use a current LTS release).
- npm (included with Node.js).
- Git (optional, if cloning the repository).

### 1. Clone the repository

``` bash
git clone https://github.com/DarkAngel-29/Algorithm-Visualizer.git
cd Algorithm-Visualizer
```

### 2. Install dependencies

``` bash
npm install
```

### 3. Start the development server

``` bash
npm run dev
```

Open the local URL printed by Vite in your terminal. It is commonly:

``` text
http://localhost:5173
```

The development server supports hot module replacement, so supported
code changes appear in the browser as you work.

## Available scripts

| Command           | Description                                                   |
|-------------------|---------------------------------------------------------------|
| `npm run dev`     | Starts the Vite development server                            |
| `npm run build`   | Runs TypeScript project checks and creates a production build |
| `npm run preview` | Serves the production build locally for preview               |
| `npm run lint`    | Runs Oxlint                                                   |

Before deploying, run:

``` bash
npm run build
```

Resolve any TypeScript or build errors before proceeding.

## Deployment

The application is deployed on **Vercel**.

- **Live application:**
  <https://algorithm-visualizer-ten-sigma.vercel.app/#/hub>
- **Source repository:**
  <https://github.com/DarkAngel-29/Algorithm-Visualizer>

### Deploy your own copy to Vercel

1.  Push the project to a GitHub repository.

2.  Sign in to [Vercel](https://vercel.com/) using GitHub.

3.  Select **Add New → Project**.

4.  Import the repository.

5.  Use the following build settings:

    | Setting          | Value           |
    |------------------|-----------------|
    | Framework preset | Vite            |
    | Install command  | `npm install`   |
    | Build command    | `npm run build` |
    | Output directory | `dist`          |

6.  Select **Deploy**.

Vercel can create a deployment for new commits pushed to the connected
repository and branch.

## Contributing

Contributions, suggestions, and bug reports are welcome.

1.  Fork the repository.

2.  Create a feature branch:

    ``` bash
    git checkout -b feature/your-feature
    ```

3.  Make your changes.

4.  Run the checks:

    ``` bash
    npm run lint
    npm run build
    ```

5.  Commit and push your changes:

    ``` bash
    git add .
    git commit -m "Describe your changes"
    git push origin feature/your-feature
    ```

6.  Open a pull request against the main repository.

When adding an algorithm, keep its implementation, step data,
visualization, and page integration consistent with the existing
architecture. Include accurate complexity information and clear step
explanations.

## Future enhancements

Potential directions for expanding the platform include:

- Additional algorithms from sorting, graph theory, dynamic programming,
  greedy methods, and backtracking.
- Side-by-side comparison of multiple algorithms.
- More detailed operation counters and execution statistics.
- Additional learning material, examples, and guided challenges.
- More input customization and visualization options.

These are possible future improvements, not claims about features
currently implemented.

## License

No license file was present in the supplied project source. If you
intend to make the project open source, add a `LICENSE` file and select
a license before inviting reuse or redistribution.

------------------------------------------------------------------------

Built to make algorithms easier to see, explore, and understand.
