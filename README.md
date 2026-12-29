# AI Pathfinding Visualizer

**Watch BFS, DFS and A\* search the same maze step by step, and compare how much work each one does.**

[![Live demo](https://img.shields.io/badge/Live_demo-open-000000?logo=vercel&logoColor=white)](https://ai-pathfinding.vercel.app)
![React](https://img.shields.io/badge/React-18-087EA4?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

![A* exploring the maze and drawing the final path](demo.gif)

**[Try it online](https://ai-pathfinding.vercel.app)**, with nothing to install. The interface is in French.

## Highlights

- **Three algorithms:** breadth-first search, depth-first search, and A\* with a choice of Manhattan, Euclidean or Chebyshev heuristic.
- **Weighted terrain:** roads, grass, mud and water have different costs, so the shortest path is not always the cheapest.
- **Live metrics:** nodes explored, path length and cost, execution time, penetrance and branching factor.
- **Three grid sizes:** 15×15, 25×25 and 40×40.

## Results

The same 25×25 maze with weighted terrain. Purple cells were explored, and the yellow line is the path found.

| BFS | DFS | A\* |
|:---:|:---:|:---:|
| ![BFS result](docs/images/bfs.png) | ![DFS result](docs/images/dfs.png) | ![A* result](docs/images/astar.png) |
| 448 nodes explored | 416 nodes explored | **196 nodes explored** |
| 45 steps, cost 52 | 81 steps, cost 90 | 45 steps, **cost 44** |

A\* explores less than half as many cells as BFS, and it is the only one that finds the cheapest path.

| | BFS | DFS | A\* |
|---|:---:|:---:|:---:|
| Shortest path when every cell costs the same | ✅ | ❌ | ✅ |
| Cheapest path on weighted terrain | ❌ | ❌ | ✅ |

## Run it

Requires Node.js 20 or later.

```bash
git clone https://github.com/DivineSpeed/ai-pathfinding.git
cd ai-pathfinding
npm install
npm run dev                  # http://localhost:5173
```

## Project structure

```
src/
├── algorithms/    bfs.js, dfs.js, aStar.js
├── components/    grid, controls and metrics
└── utils/         maze and terrain definitions
```

## License

[MIT](LICENSE)
