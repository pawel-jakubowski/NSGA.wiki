NSGA-II is the second version of the Non-dominated Sorting Genetic Algorithm based on the work of Prof. Kalyanmoy Deb for solving non-convex and non-smooth single and multiobjective optimization problems. It is a population-based metaheuristic optimization algorithm and it calculate Pareto-optimal front of solutions.

Its main features are:
* Computational complexity equal to O(MN<sup>3</sup>) where M is the number of objectives and N is the population size
* A sorting non-dominated procedure where all the individual are sorted according to the level of non-domination
* It implements elitism which keeps all non-dominated solutions from previous generations, and hence enhancing convergence properties
* It adapts a suitable automatic mechanics based on the crowding distance in order to guarantee diversity and spread of solutions
* Constraints are implemented using a modified definition of dominance without the use of penalty functions

Our stop criterion is number of generations in population - program stops when it reaches set number of generations. NSGA is metaheuristic algorithm and as such it calculate global minimum of our goal functions. Solution is constrained by range from which initial subjects was generated (every initial subject’s x values are randomly generated between given lower bound and upper bound).

As in every genetic algorithm we have to define genetic operators such as:
* Gene coding method
* Crossover
* Mutation
* Selection