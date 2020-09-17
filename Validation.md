# Validation

## Parse map file and validate received data

* No arguments to program.
* Program must read standard input.
* Program will receive the data describing the ant farm from the standard input in the following format:
```
number_of_ants
the_rooms
the_links
```

* There are two parts:
  * The rooms, which are defined by: __name coord_x coord_y__
  * The links, which are defined by: __name1-name2__
  * All of it is broken by comments, which start with #


* The ant farm is defined by the following links:
```
##start
1 23 3
2 16 7
#comment
3 16 3
4 16 5
5 9 3
6 1 5
7 4 8
##end
0 9 5
0-4
0-6
1-3
4-3
5-2
3-5
#another comment
4-2
2-1
7-6
7-2
7-4
6-5
#another comment
```

* The room names won’t necessarily be numbers, and they won’t necessarily be in the right and continuous order (we will find rooms
with names such as zdfg, qwerty, etc...). But most importantly, a room will never start with the character L or the character #. The rooms coordinates will always be integers.

* Lines that start with ## are commands modifying the properties of the line that
comes right after. For example, ****##start**** signals the ant farm’s entrance and ****##end**** its exit. Any unknown command will be ignored.

* Any non compliant or empty lines will automatically stop the ant farm’s reading
as well as the orderly processing of the acquired data. If there isn’t enough data to process normally you must display ERROR and description.

Requirements for map:
1. Map must have a ****valid number of ants****: `1 <= number of ants <= INT_MAX`.
2. Map must have the ****start and the end rooms****.
3. Map must have ****no rooms with the same names****. Each room name must be unique.
4. Map must have ****no rooms with the same coordinates****.
5. Map must have ****one or more links****.
6. Each link must have ****valid names of the start and the end rooms****.

Also these lines are not possible in map file too:
```
dining_room-living_room
// a few other links
dining_room-living_room
```

## Architecture

### `graph.h`

Structure for node:
```
typedef struct     s_node
{
       char        *name;
       int         x;
       int         y;
       t_node_type type;
       int         nb_in;
       int         nb_out;
       t_bool      is_marked;
}                  t_node;   
```
where:
* `name` - name of room
* `x` and `y` are coordinates
* `nb_in` and `nb_out` - the number of incoming and outgoing connections, respectively
* `is_marked` representation is:
```
typedef enum
{
        false = 0,
	true = 1,
}	t_bool;
```
* `type` representation is:
```
typedef enum
{
	start,
	middle,
        end
}	t_node_type;
```

Structure for ants farm representation:
```
typedef struct		s_graph
{
    size_t              nb_ants;
    size_t              nb_nodes;
    t_node              *nodes;
    size_t              graph_start;
    size_t              graph_end;
    int                 **matrix;
}                       t_graph;
```
where:
* `nb_ants` - number of ants in farm
* `nb_nodes` - number of rooms in farm
* `nodes` - array of structs (not list and not array of pointers). Index of the room in the array corresponds to index in adjacency matrix.
* `graph_start` - index from array of structs of starting room
* `graph_end` - index from array of structs of ending room
* `matrix` - double array of indexes rooms, shape (nb_nodes, nb_nodes)

Example for matrix of shape 8x8
```
[[0, 1, 0, 1, 0, 0, 0, 0] 
[1, 0, 0, 1, 1, 0, 0, 0] 
[0, 0, 0, 1, 0, 0, 1, 0] 
[1, 1, 1, 0, 0, 1, 0, 0] 
[0, 1, 0, 0, 0, 1, 0, 1] 
[0, 0, 0, 1, 1, 0, 1, 1] 
[0, 0, 1, 0, 0, 1, 0, 1]
[0, 0, 0, 0, 1, 1, 1, 0]]
```
This graph looks like:

![Example for matrix of shape 3x3](https://graphonline.ru/tmp/saved/cF/cFbWgPMLnDXQKcYl.png)

Indexes of rooms correspondence to array of matrix.