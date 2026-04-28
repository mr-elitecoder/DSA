# Design & Analysis of Algorithms (DAA)
## Lecture #09: Graphs

### 1. Graph Definition
A graph G = (V, E) consists of:
- V : Set of vertices (nodes)
- E : Set of edges (E ⊆ V × V)

Every edge connects two vertices.

### 2. Types of Graphs

• Directed Graph (Digraph)      → Edges have direction  
• Undirected Graph              → Edges are bidirectional  
• Connected Graph               → Path exists between every pair of vertices  
• Complete Graph                → Edge between every pair of vertices  
• Weighted Graph                → Edges have numeric weights/costs  
• Unweighted Graph              → No weights on edges  
• Multigraph                    → Multiple edges allowed between same pair  
• Pseudograph                   → Allows self-loops  

### 3. Important Graph Terminologies

• Degree          : Number of edges incident on a vertex  
• In-Degree       : Number of incoming edges (directed)  
• Out-Degree      : Number of outgoing edges (directed)  
• Adjacent Nodes  : Nodes directly connected by an edge  
• Path            : Sequence of vertices connected by edges  
• Cycle           : Path that starts and ends at the same vertex  
• Hamiltonian Cycle : Visits every vertex exactly once and returns to start  
• Eulerian Cycle    : Traverses every edge exactly once  
• Reachable Node    : There exists a path from one node to another  
• Subgraph          : Graph formed from subset of vertices and edges  
• Tree              : Connected acyclic graph (unique path between any two nodes)

### 4. Graph Representations

**1. Adjacency Matrix**
- 2D array of size V × V
- A[i][j] = 1 if edge exists (or weight in weighted graph)
- Space Complexity: Θ(V²)
- Best for dense graphs and small number of vertices

**2. Adjacency List**
- Each vertex maintains a list of its neighboring vertices
- Space Complexity: Θ(V + E)
- Efficient for sparse graphs
- Preferred in most practical scenarios

### 5. Graph Traversals

**Depth-First Search (DFS)**
- Uses Stack (recursive or iterative)
- Explores as deep as possible along each branch before backtracking
- Applications: Connected components, Topological sorting, Strongly Connected Components, Bridges, etc.

**Breadth-First Search (BFS)**
- Uses Queue
- Explores all neighbors at the present depth before moving to next level
- Finds shortest path in unweighted graphs

### 6. Spanning Tree (ST)
- A subset of edges that connects all vertices
- Contains exactly V-1 edges
- No cycles
- A graph can have multiple spanning trees

### 7. Minimum Spanning Tree (MST)
A spanning tree with the **minimum total edge weight** in a connected, weighted, undirected graph.

**Algorithms:**

**A. Kruskal’s Algorithm**
- Sort all edges in increasing order of weight
- Add the smallest edge that does not form a cycle
- Uses Disjoint Set Union (Union-Find) with rank

**B. Prim’s Algorithm**
- Starts from any vertex
- Grows the MST by repeatedly adding the cheapest edge connecting a vertex in the tree to a vertex outside it
- Uses priority/selection of minimum key

### 8. Shortest Path Algorithms

**Single Source Shortest Path (SSSP)**

| Algorithm          | Negative Weights | Negative Cycle Detection | Time Complexity      |
|--------------------|------------------|---------------------------|----------------------|
| Dijkstra’s         | No               | No                        | O((V+E) log V)      |
| Bellman-Ford       | Yes              | Yes                       | O(VE)               |
| A*                 | Yes (with heuristic) | -                     | Depends on heuristic |

**Dijkstra’s Algorithm**
- Uses priority queue
- Works only with non-negative edge weights
- Greedy selection of minimum distance node

**Bellman-Ford Algorithm**
- Relaxes all edges |V|-1 times
- Can handle negative weights
- Detects negative cycles in extra iteration

**A* Algorithm**
- Informed search algorithm
- Uses heuristic: f(n) = g(n) + h(n)
  - g(n) = actual cost from source to n
  - h(n) = estimated cost from n to goal
- Requires admissible (never overestimates) and preferably consistent heuristic
- Widely used in games, robotics, and pathfinding

---

**Key Takeaways:**
- Graphs are fundamental for modeling networks and relationships
- Choose proper representation (Matrix vs List) based on density
- DFS vs BFS have different exploration strategies and use cases
- MST algorithms (Kruskal & Prim) are greedy
- Shortest path choice depends on presence of negative weights

Prepared for 4th Semester DAA - Week 12