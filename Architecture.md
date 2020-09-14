# Архитектура проекта

```
|--lib
|  |
|  |--Bar
|  |  |- Makefile
|  |  |--includes
|  |     |- Bar.h
|  |  |--src
|  |     |- Bar.c
|  |
|  |--Foo
|  |  |- Makefile
|  |  |--includes
|  |     |- Foo.h
|  |  |--src
|  |     |- Foo.c
|  |
|  |- Makefile
|
|- Makefile
|--src
|  |- Makefile
|  |--includes
|  |     |- lem_in.h
|  |     |- farm.h
|  |--src
|  |     |- main.c
|  |
```
The lib directory contains libraries that are included in the project.
For example:
```
#include "Foo.h"
#include "Bar.h"

int main (void)
{
  ...
}

```
Each library has its own Makefile.
The lib directory has its own Makefile, which is needed to work with all libraries at the same time.

At the root of the project is the main Makefile that assembles the entire project.

Each part of the project has the includes and src directories in which headers and source files are stored, respectively.

Validation source files and functions must have prefix `val_`.
Algorithm source files and functions must have prefix `al_`.
Visualizer source files and functions must have prefix `vis_`.