NSGA-II is the second version of the Non-dominated Sorting Genetic Algorithm based on the work of Prof. Kalyanmoy Deb for solving non-convex and non-smooth single and multiobjective optimization problems. It is a population-based metaheuristic optimization algorithm and it calculate Pareto-optimal front of solutions.

Its main features are:
* Computational complexity equal to O(MN<sup>3</sup>) where M is the number of objectives and N is the population size
* A sorting non-dominated procedure where all the individual are sorted according to the level of non-domination
* It implements elitism which keeps all non-dominated solutions from previous generations, and hence enhancing convergence properties
* It adapts a suitable automatic mechanics based on the crowding distance in order to guarantee diversity and spread of solutions
* Constraints are implemented using a modified definition of dominance without the use of penalty functions

Our stop criterion is number of generations in population - program stops when it reaches set number of generations. NSGA is metaheuristic algorithm and as such it calculate global minimum of our goal functions. Solution is constrained by range from which initial subjects was generated (every initial subject’s x values are randomly generated between given lower bound and upper bound).

#### Gene coding
Main task was to define type of gene coding. We can choose real or binary type. Defining gene as set of real values was easier to implement and to mutate and that is why we chose real gene coding. Binary could be better for crossover operation but it require too much overhead (transformation real x values to binary code and from binary code to real x values)
#### Crossover
Algorithm uses BLX-0.0 crossover introduced by Radcliffe (1991). This crossover method randomly chooses chromosome from one of the parents and passes it to the child. In the current version of the code probability wasn’t implemented, crossover occurs at each iteration. This particular crossover method was chosen due to its simplicity of implementation and use of real value representation in algorithm. 
#### Mutation
Gaussian mutation was implemented in the algorithm. This mutation type was chosen as it can be used with real-coded genetic algorithms together with BLX-0.0 crossover method. Gaussian mutation occurs at each iteration at random rate. A chromosome is mutated if it meets the boundary requirement (it’s value with mutation is checked at each iteration). If the chromosome with mutation exceed the upper bound the mutation is not added.
#### Selection
Proper selection of individuals support convergence of algorithm. We chose tournament selection. The main idea is to create mating pool from best adapted individuals. From that pool we choose few individuals and they define tournament pool (number of individuals which was taken could be parameterized). From tournament pool best individual is taken and same procedure is repeated to get second individual. Both subjects are taken as parents and they create one descendant. Then we return them to mating pool and whole process is repeated till we have N offsprings.