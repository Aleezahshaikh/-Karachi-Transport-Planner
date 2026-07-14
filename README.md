# CS-5101 — Karachi's Smartest Transport Planner

## Files

|File|Description|
|-|-|
|`Karachi\_Transport.py`|Complete codebase — all three layers|
|`karachi\_graph\_data.json`|Full graph: 21 nodes, 40 edges, GPS coordinates, travel times|
|`README.md`|This file — design decisions, algorithm explanations, how to run|



## How to Run

**Requirements:** Python 3.7+. No external libraries needed — only standard library.

```bash
python3 Karachi\_Transport.py
```
or you can run the code directly in colab.

This runs all layers automatically in sequence and prints all results to the terminal.



## What Gets Printed

1. **Layer 1** — BFS, DFS, UCS results on 5 test pairs
2. **Consistency Check** — h1 and h2 verified on 5 edges
3. **Layer 2** — Greedy, A\*, IDA\* results on the same 5 test pairs
4. **Layer 3** — Hill Climbing, Random-Restart HC, Simulated Annealing results



## Graph Design

* **21 nodes**: Real Karachi locations with GPS coordinates verified on OpenStreetMap
* **40 edges**: Bidirectional, weighted by travel time in minutes
* **3 deliberate bottlenecks:** Orangi (Gujjar Nullah isolation), Keamari (single truck road), Korangi-DHA crossing (sparse bridge options)

**Travel time formula:**

```
time = Haversine\\\_km × 1.35 (road curvature factor) ÷ 20 km/h × congestion × 60
```

* 1.35 accounts for the fact that roads curve and are longer than straight-line distance
* 20 km/h is Karachi's verified average urban bus speed
* Congestion multiplier: 1.0–1.2 normal roads, 1.3–1.4 heavy corridors, 1.6–1.8 bottleneck crossings



## Layer 1 — BFS, DFS, UCS

All three share the same interface:

```python
result = bfs(graph, start, goal)
result = dfs(graph, start, goal)
result = ucs(graph, start, goal)
# result.path, result.cost, result.nodes\\\_expanded, result.max\\\_frontier
```

|Algorithm|Method|Optimal?|Notes|
|-|-|-|-|
|BFS|FIFO queue|Only for uniform edges|Finds fewest hops, ignores travel time|
|DFS|LIFO stack|No|Cycle detection via global visited set|
|UCS|Min-heap by g(n)|Yes|Equivalent to Dijkstra's algorithm|

**Why 5 specific test pairs:**

1. Short direct route: all algorithms agree, simple baseline
2. Long cross-city: BFS and UCS diverge (more hops can mean less time)
3. Bottleneck route: DFS gets trapped in wrong direction
4. NIPA → Saddar: demonstrates BFS vs UCS path difference clearly
5. North Karachi: Defence Ph5 — DFS worst-case detour

## Layer 2: Heuristics and Heuristic Search

### h1: Geographic Heuristic

```python
h1(n) = Haversine(n, goal) / 20 km/h × 60
```

**Admissible:** straight-line distance is always ≤ road distance (roads curve).
No congestion factor is applied, so h1 never overestimates actual travel time.

**Consistent (triangle inequality):** h1(n) ≤ cost(n,n') + h1(n') holds because
geodesic distances satisfy the triangle inequality — the straight line from n to goal
is always shorter than going via n'.

### h2: Karachi Informed Heuristic

Builds on h1 with two additions:

**1. North-South penalty (×1.20):**
When the journey is predominantly north-south (lat\_diff > lon\_diff), a 20% penalty
is applied. N-S travel in Karachi crosses the Lyari River, Gujjar Nullah, and the
industrial belt — buses average \~17 km/h N-S versus \~21 km/h E-W.

**2. Bottleneck zone penalties:**
For known problematic crossings, a minimum extra delay fraction is added:

* Keamari ↔ Saddar: +35% (congested truck road)
* Korangi ↔ DHA: +40% (very few bridge crossings)
* Korangi ↔ Clifton: +35%
* Keamari ↔ Clifton: +30%
* Orangi ↔ Saddar: +25% (nullah crossing)
* Lyari ↔ DHA: +30%
* SITE ↔ Korangi: +20%

**Admissible:** all penalties represent *minimum* observed delays.
Actual delays are always at least as large, so h2 never overestimates.

**h2 dominates h1:** h2(n) ≥ h1(n) for all n. A tighter lower bound means
A\* expands fewer nodes with h2 than with h1.

### Why IDA\* over RBFS or SMA\*

The graph is sparse (average degree \~3.8) and shallow (max \~9 hops).
IDA\*'s O(depth) memory is perfectly adequate — it only stores the current path.

RBFS was not chosen because it tracks backed-up f-values at each node, adding
bookkeeping overhead that provides no benefit on a small graph.

SMA\* was not chosen because it is designed for very large graphs where you want
to fill all available memory. Our 21-node in-memory graph does not need that complexity.

IDA\*'s weakness: it re-expands nodes on every iteration. On longer routes (Test 2)
it checked 50,332 nodes vs A\*'s 19. IDA\* is only justified when memory is critically
limited — for this graph, A\* is clearly better.

**Queue Size shows N/A for IDA**\* because IDA\* uses recursive DFS and has no
frontier queue. It only ever holds the current path on the call stack.



## Layer 3: Network Optimisation

### Problem

Select the best K=10 stops from 21 candidates and design routes connecting them.
C(21,10) = 352,716 possible stop combinations — exhaustive search is not feasible.
Local search is used instead.

### Objective Function

```
score = 0.40 × coverage + 0.35 × connectivity + 0.25 × efficiency
```

|Component|Weight|Definition|
|-|-|-|
|Coverage|0.40|Fraction of all 21 nodes reachable within 2 hops of any active stop|
|Connectivity|0.35|Fraction of active-stop pairs mutually reachable via the stop sub-graph|
|Efficiency|0.25|1 − normalised average route time (penalises slow bottleneck routes)|

Coverage weighted highest because zero-access zones (Orangi, Keamari) are Karachi's
biggest transport problem — areas with no bus service at all.

### Neighbourhood Function

Three move types one change per iteration:

* **SWAP:** replace one active stop with an inactive one (biggest impact)
* **ADD\_ROUTE:** add a direct connection between two active stops
* **DROP\_ROUTE:** remove an existing route

Using all three gives richer exploration than SWAP alone, at modest extra cost per step.

### Why Layer 3 Results Vary Between Runs

All three algorithms start from a randomly generated network.
Since no two random starting points are identical, results differ slightly each run.
This is intentional — random initialisation is what allows the algorithms to explore
different parts of the 352,716-combination solution space. The key conclusions
(SA r=0.99 consistently outperforms r=0.90; all algorithms reach score 1.0 on this
21-node graph) hold across all runs.

### Avg Steps Why N/A for Some Algorithms

Avg Steps is only meaningful for Hill Climbing, which has a clear step-by-step
improvement loop that terminates when no better neighbour exists.

Random-Restart HC runs 50 independent HC calls — there is no single meaningful
total step count.

Simulated Annealing runs for a fixed number of iterations (up to max\_iter=3000)
regardless of improvement — step count is not a useful metric for it.

### Cooling Rate Effect (Simulated Annealing)

r is the cooling rate. Every step: T = T × r. When T is high the algorithm explores freely and accepts worse moves. As T drops it becomes more selective and eventually settles.

* **r=0.90 (fast):** temperature drops quickly — the algorithm commits to a solution
early and may get trapped in a local optimum. Higher variance between runs.
* **r=0.95 (balanced):** moderate exploration before converging.
* **r=0.99 (slow):** spends more iterations at high temperature exploring the space
before converging. Consistently finds better solutions. Recommended.

### Why A\* Cannot Be Used for Layer 3

Path-search algorithms like A\* require a step-by-step path from a start state to a
goal state, with additive costs along the way. Network design has no such structure —
there is no natural sequence of steps from "empty network" to "optimal network".
Every configuration is a complete solution that must be scored as a whole.
Local search evaluates complete configurations directly, which is exactly what
network design requires.

\---

## Function Reference

|Function|Layer|Description|
|-|-|-|
|`bfs(graph, start, goal)`|1|Breadth-First Search|
|`dfs(graph, start, goal)`|1|Depth-First Search with cycle detection|
|`ucs(graph, start, goal)`|1|Uniform Cost Search|
|`h1\\\_geographic(graph, node, goal)`|2|Straight-line GPS heuristic|
|`h2\\\_karachi\\\_informed(graph, node, goal)`|2|Karachi-aware heuristic|
|`greedy\\\_bfs(graph, start, goal, heuristic)`|2|Greedy Best-First Search|
|`astar(graph, start, goal, heuristic)`|2|A\* Search|
|`ida\\\_star(graph, start, goal, heuristic)`|2|Iterative Deepening A\*|
|`objective\\\_function(graph, state, all\\\_nodes)`|3|Score a network 0–1|
|`hill\\\_climbing(graph, all\\\_nodes, K, sideways)`|3|Steepest-ascent HC|
|`random\\\_restart\\\_hill\\\_climbing(...)`|3|Random-Restart HC|
|`simulated\\\_annealing(graph, all\\\_nodes, K, cooling\\\_rate)`|3|SA optimiser|

All search algorithms return a `SearchResult` object with `.path`, `.cost`,
`.nodes\\\_expanded`, and `.max\\\_frontier`.

