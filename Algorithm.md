# Algorithm

I use algorithm Suurbale.

Problem: find the shortest node-disjoints paths between A and B. [Disjoint Path Finding](http://www.macfreek.nl/memory/Disjoint_Path_Finding). 
[Suurbale Algorithm](https://en.wikipedia.org/wiki/Suurballe%27s_algorithm)

For finding one shortest path I use Bellman–Ford algorithm.

## Bellman–Ford algorithm

[Bellman-Ford algorithm](https://habr.com/ru/company/otus/blog/484382/)

Below are detailed steps.

Input data: Graph and initial vertex src.

Output: The shortest distance to all vertices from src. If a negative weight cycle is encountered, the shortest distances are not calculated, a message is displayed about the presence of such a cycle.

1. At this step, the distances from the original vertex to all other vertices are initialized as infinite, and the distance to src itself is assumed to be 0. An array dist [] of size | V | with all values ​​equal to infinity, except for the element dist [src], where src is the original vertex.

2. The second step calculates the shortest distances. The following steps must be performed | V | -1 times, where | V | - the number of vertices in this graph.
Do the following for each u-v edge:
If dist [v]> dist [u] + edge weight uv, then update dist [v]
dist [v] = dist [u] + edge weight uv

3. At this step, it is reported whether the graph contains a negative weight cycle. For each u-v edge, do the following:

If dist [v]> dist [u] + weight of the edge uv, then the graph contains a cycle of negative weight.

The idea behind step 3 is that step 2 guarantees the shortest distance if the graph does not contain a negative weight cycle. If we iterate over all the edges again and get a shorter path for any of the vertices, this will signal the presence of a negative weight cycle.

## Algorithm Suurbale

Suurballe's algorithm performs the following steps:

1. Find the shortest path tree T rooted at node s by running Dijkstra's algorithm (figure C). This tree contains for every vertex u, a shortest path from s to u. Let P1 be the shortest cost path from s to t (figure B). The edges in T are called tree edges and the remaining edges (the edges missing from figure C) are called non-tree edges.
2. Modify the cost of each edge in the graph by replacing the cost w(u,v) of every edge (u,v) by w′(u,v) = w(u,v) − d(s,v) + d(s,u). According to the resulting modified cost function, all tree edges have a cost of 0, and non-tree edges have a non-negative cost. For example:
If u=B, v=E, then w′(u,v) = w(B,E) − d(A,E) + d(A,B) = 2 − 3 + 1 = 0
If u=E, v=B, then w′(u,v) = w(E,B) − d(A,B) + d(A,E) = 2 − 1 + 3 = 4
3. Create a residual graph Gt formed from G by removing the edges of G on path P1 that are directed into s and then reverse the direction of the zero length edges along path P1 (figure D).
4. Find the shortest path P2 in the residual graph Gt by running Dijkstra's algorithm (figure E).
5. Discard the reversed edges of P2 from both paths. The remaining edges of P1 and P2 form a subgraph with two outgoing edges at s, two incoming edges at t, and one incoming and one outgoing edge at each remaining vertex. Therefore, this subgraph consists of two edge-disjoint paths from s to t and possibly some additional (zero-length) cycles. Return the two disjoint paths from the subgraph.