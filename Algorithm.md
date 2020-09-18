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

## Knowing which paths to use

[Section2](https://medium.com/@jamierobertdawson/lem-in-finding-all-the-paths-and-deciding-which-are-worth-it-2503dffb893)

So now that we know how to get paths, how do we make sure that we are using the paths correctly? You’d think that you could just send all the ants one at a time with all the paths you have. But that could cause a serious optimization problem. So we need to check our paths from smallest to largest (which is how we’ve been saving them) and see which paths are worth using.

We only need some basic math!
Let us start over with a different collection of paths and send in 6 ants.
First thing we do is send in __ant1__ to ****Path1****.

So now I need to decide if I send __ant2__ to ****Path1**** or ****Path2****. `All I do is count the number of rooms in a path + the numbers of ants in the path`. `If the number of rooms in Path1 plus the number of ants already in Path1 is greater than the number of rooms/ants in path2, then I send the ant to the next path.`

Struct for path:
```
typedef struct	s_path
{
	size_t  *nodes;
	size_t  nb_ants;
	size_t	nb_nodes;
}		t_path;
```
where:
* `nodes` - array of indexes nodes
* `nb_ants` - number of ants on the path
* `nb_nodes` - number of nodes in path