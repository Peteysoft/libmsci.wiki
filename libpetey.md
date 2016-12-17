Some highlights:

`supernewton`

One-dimensional root-finding algorithm. Combines the fast convergence of a Newton's method with the stability of root bracketing. Function must supply derivatives.

`kselect`

Selects _k_-least members of a list. Four different methods:
* heap: _n_+_k_ log _k_ time; stores _k_ elements
* tree: _n_ log _k_ theoretical, _n_ + _k_ log _k_ time actual; stores k elements plus book-keeping
* quicksort variant: _n_ time; stores all _n_ elements of the list
* selection: _n_ _k_ time; stores _k_ elements

`time_class`

Handy class type for storing dates and times.

`parse_command_opts`

Parses optional command arguments using fewer commands that `getopt`. Does not support long option names or option aggregation, however.

`solve_lode`

Matrix (as opposed to stepped numerical) solution of stationary systems of linear ordinary differential equations.

`date_calc`

Interactive calculator for dates and times.

`rk_dumb`

Non-adaptive Runge-Kutta fourth-order integration.