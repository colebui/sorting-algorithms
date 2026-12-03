# SortViz

**Live:** [colebui.github.io/sorting-algorithms](https://colebui.github.io/sorting-algorithms/)

A sorting-algorithm visualizer built with React, TypeScript and Vite. Pick an algorithm and step
through it one comparison at a time: the bars, the highlighted line of source code and a
plain-English explanation all stay in sync.

[![SortViz showing Bubble Sort mid-run: the bar chart, the highlighted source line, the complexity card and the step controls](docs/screenshot.png)](https://colebui.github.io/sorting-algorithms/)

## Features

- Bubble, Selection, Insertion, Merge and Quick Sort
- Step forward and back, play and pause, with adjustable speed
- The active line of each algorithm's source is highlighted on every step
- Bars are colored by what is happening to them: comparing, swapping, overwriting or sorted
- Random arrays of 4 to 30 elements, or type your own comma-separated array
- Best, average and worst-case time and space complexity for each algorithm
- Runs entirely in the browser, with no backend

| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |

## How it works

Each algorithm in `src/algorithms/` is a pure function that takes an array and returns the full
list of steps up front. A step records the array, which indices are being compared or moved, the
source line to highlight and a sentence describing it. The UI only keeps the current step index,
so stepping backward is as cheap as stepping forward, and the components hold no sorting logic.

Adding an algorithm means writing its step generator and adding an entry to
`src/data/algorithmMetadata.ts`; the selector, code panel and complexity card pick it up from there.

```
src/
├── algorithms/   step generators, one per algorithm, plus shared types
├── components/   selector, bar chart, code panel, controls, explanation, complexity card
├── data/         per-algorithm descriptions, complexity and source listings
├── utils/        random and custom array helpers
└── App.tsx       layout and playback state
```

## Run it locally

Requires Node.js 20.19 or later.

```sh
git clone https://github.com/colebui/sorting-algorithms.git
cd sorting-algorithms
npm ci
npm run dev        # http://localhost:5173
```

`npm run build` writes the production site to `dist/`. Every push to `main` is deployed to
GitHub Pages by `.github/workflows/deploy-pages.yml`.

## Built with

React 19, TypeScript, Vite and CSS Modules.

## License

[MIT](LICENSE)
