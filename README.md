# Hospital Maze — A* vs UCS vs Greedy

CS313 group project. A 12×12 grid maze where a patient starts on an empty cell and has to reach
the nearest hospital that still has a free bed. The project models the problem as a search problem
and compares three search strategies on the same map.

## The problem

- The map is a 12×12 grid. Some cells are walls (corridors are the free cells).
- The patient starts on one empty cell.
- Hospitals sit on fixed cells; each one either has a free bed or is full.
- A move goes up, down, left or right into a free cell. Moving into a wall is not allowed.
- Every move costs 1, which stands for one minute.

The goal is the **shortest path to any hospital that has a bed**, not the closest hospital on the
map: a full hospital is not a goal.

## Model

| Element | Value |
| --- | --- |
| State | the current cell `(x, y)` |
| Actions | move up / down / left / right |
| Cost | 1 per move |
| Goal test | the cell is a hospital with a free bed |
| Heuristic | `h = min over open hospitals of (abs(x - xi) + abs(y - yi))` |

The heuristic is the Manhattan distance to the nearest hospital that has a bed. It ignores walls, so
it can only ever underestimate the real distance, which is what keeps A* optimal on this map.

## Algorithms compared

- **Greedy best-first** orders the frontier by `h` only. Fast, but not guaranteed to find the
  shortest path.
- **UCS (uniform-cost search)** orders the frontier by `g`, the cost paid so far. Optimal, but it
  spreads in every direction.
- **A\*** orders the frontier by `g + h`. Optimal with an admissible heuristic, and it explores less
  than UCS because the heuristic pulls it toward the hospitals.

## Results

Measured on 79 different starting cells on the same map:

| Algorithm | Average cells explored | Optimal paths found |
| --- | --- | --- |
| A* | 16.7 | 79 / 79 |
| UCS | 43.0 | 79 / 79 |
| Greedy | 19.1 | 26 / 79 |

One recorded run: a 20-step path in both cases, with UCS exploring 63 cells and A* exploring 53.
Same cost, less work.

## The demo

`hospital_demo.html` is a single self-contained page, no install and no server needed.

1. Open the file in any browser.
2. Pick the start cell: click the map, type coordinates, or press the random button.
3. Choose which hospitals have a free bed (A, B, C) or leave it on automatic.
4. Press apply. The page runs A*, UCS and Greedy from the same start and shows the three search
   trees side by side, plus a table with the path cost, the number of cells explored and whether the
   path is optimal.

## Limitations

- The map is small (12×12) and the move cost is uniform.
- Bed availability is simulated, not live data.
- This is a model built to compare search strategies. It is not a real medical routing system.
- No diagonal moves, no weighted terrain, no dynamic re-planning when the map changes mid-search.

## Next steps

- Test on larger maps and with non-uniform move costs (stairs, crowded corridors).
- Compare against BFS and Dijkstra as reference points.
- Allow the map to change during the search and re-plan.

## Files

- `hospital_demo.html` — the interactive comparison demo.
- `CS313-Hospital-Maze.pptx` — the presentation.
