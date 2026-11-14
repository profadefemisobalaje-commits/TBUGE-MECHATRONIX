# Graphs: Routes, Dependencies and Neighbours

An automated guided vehicle routed itself between ninety stations. The first version worked; the vehicle always arrived. Then the plant added a charging station at the far corner, and the vehicle began taking a route with fourteen stops where a route with six existed. It arrived, but it arrived late, and it blocked a shared corridor for most of the trip.

The routing code found the path with the fewest stops. The plant cared about travel time, and the shortcut corridor had a queue. Fewest stops is the right answer to a different question.

## The Vocabulary, Briefly

A graph is a set of nodes and a set of edges between them. Edges may be directed (a one-way corridor) or undirected, and weighted (travel time, cost, distance) or unweighted.

Almost every routing, scheduling and dependency problem is a graph problem in disguise:

- Stations and corridors — a graph of the plant.
- Tasks and precedence — a graph of what must happen before what.
- Modules and imports — a graph of dependencies.
- States and transitions — the graph a controller walks through a sequence.

## Two Ways to Store One

**Adjacency list:** each node holds a list of its neighbours. Memory is proportional to edges, and iterating a node's neighbours is fast.

**Adjacency matrix:** an n by n array of weights. Memory is proportional to n^2, but "is there an edge" is a single lookup.

For ninety stations with about four hundred corridors, the list holds four hundred entries where the matrix holds 8,100 cells — most of them empty. The list wins.

For a dense graph, say a hundred nodes with half of all possible edges present, the matrix holds 10,000 cells and the list holds 5,000 entries plus pointers, and the matrix's constant factor wins.

| Graph | Nodes | Edges | Matrix cells | List entries |
|---|---|---|---|---|
| Plant corridors | 90 | 400 | 8,100 | 400 |
| Road network | 5,000 | 12,000 | 25 million | 12,000 |
| Dependency graph | 300 | 900 | 90,000 | 900 |

The rule: sparse graphs (edges near the number of nodes) want lists; dense graphs (edges near the square) want matrices. Most real graphs are sparse, which is why lists are the default.

## Breadth-First: Fewest Edges

Breadth-first search expands outward from the start in rings. Mark the start as distance zero, put it in a queue; for each node taken from the queue, mark unvisited neighbours with distance one more and enqueue them.

The result is the shortest path counted in edges from the start to every reachable node, and it costs time proportional to nodes plus edges.

That is exactly the "fewest stops" answer the vehicle used. It is correct, and it was the wrong question.

## Dijkstra: Least Cost

When edges have weights, the answer is the cheapest total, and the algorithm is breadth-first search with a priority queue instead of a queue.

Keep a best-known cost for each node, initially infinity except the start at zero. Repeatedly take the unvisited node with the smallest cost, and relax its edges: if the cost through it is smaller than the recorded cost, update.

Worked on five nodes. Edges: A–B 4, A–C 1, C–B 2, B–D 5, C–D 8, D–E 3.

> Start: A = 0, others infinity.
> Take A (0). B = 4, C = 1.
> Take C (1). B = min(4, 1 + 2) = 3; D = 1 + 8 = 9.
> Take B (3). D = min(9, 3 + 5) = 8.
> Take D (8). E = 8 + 3 = 11.
> Take E (11). Done.

Shortest cost from A to E is 11, by A–C–B–D–E — five nodes, not the four the unweighted search would have found by A–B–D–E, whose cost is 12.

That is the whole story of the opening: the route with fewer stops cost more.

Cost: with a binary heap the algorithm takes time proportional to (edges + nodes) log nodes. For 50,000 edges and a few thousand nodes that is a few hundred thousand operations — under a millisecond, which is why routing is not usually the slow part of a navigation system.

## When Dijkstra Fails

Two conditions break it.

**Negative weights.** If an edge can reduce total cost, a node marked "settled" may later be reachable more cheaply, and the guarantee collapses. The fix is the Bellman-Ford algorithm, which is slower but tolerates negatives. In physical routing, weights are times or distances and are never negative, so the issue appears mainly in cost models with credits.

**Unknown edges.** If travel times change while the vehicle is moving, the graph is a snapshot and the path may be stale. The practical answer is replanning: run the search again when the vehicle reaches each node, and use the previous path only as a hint.

**A heuristic you trust.** When there is a straight-line distance available and it never overestimates true cost, adding it to the priority makes the search explore toward the goal instead of in all directions. That is A*, and it is the standard method in vehicle routing for exactly this reason.

## Dependencies, Which Are Also Graphs

A different question with the same structure: what order can these tasks be done in?

Draw an edge from each task to the one that must follow it. A valid ordering is a topological sort, produced by repeatedly taking a node with no unmet dependencies. If at some point no such node exists, the graph has a cycle — two tasks that each wait for the other — and the correct response is to report it, not to guess.

This is the tool for commissioning sequences, for build systems, and for PLC start-up interlocks. The cycle case is the important one: a dependency cycle in a start-up sequence is a machine that can never start, and it is much cheaper to detect in a graph than on the floor.

| Question | Algorithm | Cost |
|---|---|---|
| Fewest edges from A | Breadth-first | Nodes + edges |
| Cheapest path, no negatives | Dijkstra | (Nodes + edges) log nodes |
| Cheapest path, negatives | Bellman-Ford | Nodes × edges |
| Valid ordering | Topological sort | Nodes + edges |
| Is anything unreachable | Traversal from start | Nodes + edges |

## The Graph You Already Have

A sequence controller — the thing that moves a machine through start-up, run, pause, fault and recovery — is a graph. Its states are nodes, its permitted transitions are edges, and its design questions are graph questions.

Twelve states with forty transitions is typical. Written as a table of permitted moves, it is forty lines and easy to check. Written as a nest of conditions inside a cycle, it is a program whose behaviour nobody can predict, because the nesting encodes the transitions implicitly and the compiler cannot check them.

Once the controller is a graph, four questions become answerable:

**Is every state reachable?** A traversal from the initial state finds the states that cannot be entered, which are either dead code or a missing transition.

**Can the machine get stuck?** A state with no outgoing edge is a stop, and that is occasionally correct — an end state — and usually a fault.

**Is there a cycle that should not exist?** A loop of transitions that returns to a state without doing work is a machine that will spin. Traversal finds it.

**What is the shortest recovery path?** From fault to run, breadth-first over the transition graph gives the fewest steps, which is often what the operator wants to see on a screen.

| Question | Graph operation | Cost |
|---|---|---|
| Every state reachable | Traversal from start | States + transitions |
| Machine can get stuck | Out-degree check per state | States |
| Unwanted loop | Cycle detection | States + transitions |
| Shortest recovery | Breadth-first | States + transitions |

At twelve states the costs are trivial — a few dozen operations, less than a microsecond. The value is not the speed. It is that the graph is data, and data can be reviewed, drawn on a screen, and tested exhaustively by walking every transition, which a nest of conditions cannot.

This is the last appearance of a theme that has run through the book. The structure chosen for a problem decides what can be asked of it: a graph can be checked for reachability and stuck states, a table cannot, and a nest of conditions can only be tested by trying the situations that someone thought of.

## Problems

1. Draw the five-node graph above as an adjacency list and as an adjacency matrix, and count the cells each uses.
2. Run breadth-first search from A and give the number of edges to each node. Compare with the Dijkstra costs.
3. Explain, with the route costs, why fewer stops can mean more time.
4. A dependency graph of twelve start-up tasks contains a cycle of three. Describe what a topological sort reports and what the machine would do if the cycle were not detected.
5. A road network has 5,000 nodes and 12,000 edges. Which representation, and how much memory does each need at four bytes per entry?
6. Give one condition under which A* would explore as many nodes as Dijkstra, and explain why.
