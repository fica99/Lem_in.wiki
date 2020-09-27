# Validation

## Errors management

There are two structures of the error message.

```
./lem-in: [message]
```

Or

```
./lem-in: [message]: [argument or line from the map input]
```

There can be from 1 to n error messages:
1. Main error statement
2. 2 - n: Main error explanation
3. n + 1: 'ERROR'

All the errors are output to the STDERR_FILENO stream

## Reading from standard input

Lem-in accepts two variants:

* Reading from the redirected to standard input file by "< [file_name]"
```
> ./lem-in < subject.map
3
##start
0 1 0
##end
1 5 0
2 9 0
3 13 0
0-2
2-3
3-1
```

* Reading from the standard input printed by user until terminal gets EOF (ctrl-D)
```
> ./lem-in
3
##start
0 1 0
##end
1 5 0
2 9 0
3 13 0
0-2
2-3
3-1
ctrl-D
```
In both variants there will be lem-in answer to standard output:
```
L1-2
L1-3 L2-2
L1-1 L2-3 L3-2
L2-1 L3-3
L3-1
```

The program reads to one buffer, the buffer size is defined in validator.h file.

* If program can not read from the standard input, there is an error.
* If program does not get any values, there is an error.

## Validation process

Not NULL buffer goes through 2 filters and if there is an invalid expression for this filter found, program stops further work:
1. Errors possible: empty line in the middle of the map, after two "##" in the beginning of the line there are not "start" or "end" values, no line starts with 'L', the first line includes one number (only digits found), the first line starts with '-' or '+' or digit, no line starts with space(s), no line except of comment line (starts with one '#') finishes with space(s)
2. Errors possible:
 * Ant number block: there are not enough ants - 0 or negative number, or there are too many ants - more that INT_MAX;
 * Rooms block: invalid room name (name consists of any printable characters except of space or 'L' or '#' in the beginning of the name and '-' in the middle of the name, name length is less or equal 256 characters), invalid coordinates (should be positive and less than INT_MAX), room name and coordinates can be separated by any space number;
 * Links block: invalid link (room names are separated only by one '-'), there are only links stated in the block, no further rooms with coordinates
 * Overall: redefinition of information (same room names - different coordinates, same coordinates for different room names, links that have been already stated), not enough information for the start.

While second filtering all the values are saved in local parameters and if the filter is valid - saved in the structure for the further work.

After save to the structure all the values are double-checked if there is enough information for the algorithm start.

## Graph representation

### `graph.h`

Structure for node:
```
typedef struct		s_node
{
	char		*name;
	int		x;
	int		y;
	t_edge		*edges_in;
	t_edge		*edges_out;
}			t_node;
```
where:
* `name` - name of room
* `x` and `y` are coordinates
* `edges_in` is list of edges that ends in this node 
* `edges_out` is list of edges that starts from this node 

t_edge representation is:
```
typedef	struct		s_edge
{
	size_t		from;
	size_t		to;
	int		weight;
	struct s_edge	*next;
}			t_edge;
```

Structure for graph representation:
```
typedef struct		s_graph
{
	size_t		nb_nodes;
	t_node		**nodes;
	size_t		graph_start;
	size_t		graph_end;
}			t_graph;
```
where:
* `nb_nodes` - number of nodes in graph
* `nodes` - array of pointers to nodes. Index of the room in the array corresponds to index `from` and `to`.
* `graph_start` - index from array of pointers of starting room
* `graph_end` - index from array of pointers of ending room