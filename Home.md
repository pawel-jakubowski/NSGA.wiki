# Project Assumptions
## Goals
The main aim of the project was to develop a tool for multi-objective optimization of nonlinear optimization problems. In order to find a set of decision variables which satisfy constraints and objective functions a NSGA-II algorithm has been introduced with use of C++ programming language.

The application allows user to:
* Input two goal functions with up to 5 variables as string
* Set up to 5 constraints
* Set generation number, population size

The solution of an algorithm is a Pareto-optimal front which contains optimal solutions of a multi-objective optimization problem.

## Choosen techologies
* C++11
* Expression parser library - Exprtk
* Plot expressions in MathGL
* GUI implemented in Qt
* QtCreator to maintain project settings
