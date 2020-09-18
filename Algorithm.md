# Algorithm

I use ****algorithm Suurbale****. [Suurbale Algorithm](https://en.wikipedia.org/wiki/Suurballe%27s_algorithm)

****Problem****: find the shortest node-disjoints paths between A and B. [Disjoint Path Finding](http://www.macfreek.nl/memory/Disjoint_Path_Finding). 

## Bellman–Ford algorithm

For finding one shortest path I use ****Bellman–Ford algorithm****.

[Bellman-Ford algorithm](https://habr.com/ru/company/otus/blog/484382/)

[Bellman-Ford algorithm realization](https://e-maxx.ru/algo/ford_bellman)

Below are detailed steps:

****Input data****: Graph and initial vertex `src`.

****Output****: The shortest distance to all vertices from `src` and "ancestors" for all vertices.

1. At this step, the distances from the original vertex to all other vertices are initialized as infinite, and the distance to `src` itself is assumed to be 0. An array `dist[]` of size `nb_nodes` with all values ​​equal to infinity, except for the element `dist[src]`, where `src` is the original vertex.

2. The second step calculates the shortest distances. The following steps must be performed `nb_nodes - 1` times or while any value in `dist[]` changes, where `nb_nodes` - the number of vertices in this graph.
Do the following for each `u-v` edge:
If `dist[v] > dist [u] + edge weight uv`, the `dist [v] = dist [u] + edge weight uv`

The idea behind guarantees the shortest distance.

Let us now consider how the Ford-Bellman algorithm can be modified so that it not only finds the lengths of the shortest paths, but also makes it possible to restore the shortest paths themselves.

To do this, let's create another array `p[]` of size `nb_nodes`, in which for each vertex we will store its "ancestor", ie. the penultimate vertex in the shortest path leading to it. Indeed, the shortest path to some vertex `a` is the shortest path to some vertex `p[a]`, to which the vertex `a` was assigned at the end.

Note that the Ford-Bellman algorithm works according to the same logic: it, assuming that the shortest distance to one vertex has already been calculated, tries to improve the shortest distance to another vertex. Therefore, at the moment of improvement, we just need to remember in `p[]` from which vertex this improvement occurred.

Bellman-Ford C++ realization:
```
struct edge {
	int a, b, cost;
};
 
int n, m, v;
vector<edge> e;
const int INF = 1000000000;

void solve() {
        vector<int> d (n, INF);
	d[v] = 0;
	vector<int> p (n, -1);
	for (;;) {
		bool any = false;
		for (int j=0; j<m; ++j)
			if (d[e[j].a] < INF)
				if (d[e[j].b] > d[e[j].a] + e[j].cost) {
					d[e[j].b] = d[e[j].a] + e[j].cost;
					p[e[j].b] = e[j].a;
					any = true;
				}
		if (!any)  break;
	}
}
```