# Optimal Cost Computation in Matrix Chain Multiplication using DP Technique

An interactive, single-page visualizer for the classic **Matrix Chain Multiplication** dynamic
programming algorithm. Enter a chain of matrix dimensions and watch the DP cost table get filled
in — diagonal by diagonal, exactly as the algorithm runs — while a live trace panel explains every
comparison behind each `m[i, j]` value.

## Why this problem

Multiplying a chain of matrices gives the same final result no matter what order you group the
multiplications in — but the number of scalar multiplications needed can differ by orders of
magnitude depending on that order. This project finds the grouping (parenthesization) that
minimizes total scalar multiplications, using the standard optimal-substructure recurrence:

```
m[i, i] = 0
m[i, j] = min over i ≤ k < j of ( m[i, k] + m[k+1, j] + p[i-1]·p[k]·p[j] )
```

## Features

- **Dimension input** — enter a chain as a comma-separated dimension sequence (`p0, p1, ..., pn`),
  or pick a preset, including the classic CLRS textbook example.
- **Animated DP table** — an n×n grid rendered as an upper-triangular cost table, filled diagonal
  by diagonal with play / pause / step-through / speed controls.
- **Live computation trace** — every `k` tried at every cell, showing the exact recurrence
  arithmetic and which choice won.
- **Results** — minimum total scalar multiplications, the optimal parenthesization string, and an
  ordered breakdown of each individual matrix multiplication with its own cost.
- Pure HTML/CSS/JavaScript, no build step, no dependencies — open the file and it runs.

## Tech stack

- HTML5, CSS3 (custom properties, CSS Grid)
- Vanilla JavaScript (no frameworks/libraries)
- Google Fonts (Space Grotesk, JetBrains Mono, Inter)

## Getting started

No installation required.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

Then just open `index.html` in any modern browser — or double-click the file.

## How to use

1. Enter a dimension sequence for your matrix chain (e.g. `30, 35, 15, 5, 10, 20, 25` for 6
   matrices), or click a preset.
2. Click **Compute optimal cost**.
3. Use **Play**, **Step**, or the speed selector to watch the DP table fill in, or let it play
   automatically.
4. Scroll down to see the minimum cost, the optimal parenthesization, and the exact multiplication
   order.

## Complexity

| | |
|---|---|
| Time  | O(n³) |
| Space | O(n²) |

## Project structure

```
.
├── index.html      # everything — markup, styles, and logic in one file
└── README.md
```

## License

This project is open source and available under the [MIT License](LICENSE).
