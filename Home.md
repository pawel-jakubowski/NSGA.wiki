# Project desctiption
## Goals
The main aim of the project was to develop a tool for multi-objective optimization of nonlinear optimization problems. In order to find a set of decision variables which satisfy constraints and objective functions a NSGA-II algorithm has been introduced with use of C++ programming language.

The application allows user to:
* Input two goal functions with up to 5 variables as string
* Set up to 5 constraints
* Set generation number, population size

The solution of an algorithm is a Pareto-optimal front which contains optimal solutions of a multi-objective optimization problem.

## Implementation details
### Language
Algorithm and graphical user interface (GUI) was written in C++ language. We decide to benefit from modern C++11 language subset which allow us to write better code faster. That decision however required from us to choose modules and libraries which also support C++11 features (or at least do not create any conflicts). Also our compiler had to support those features and we decide to use GCC compiler version 4.9 or higher.
### Libraries
#### Parsing expressions
For parsing functions and inequalities needed by our program we decide to use mature and powerful exprtk library. Exprtk is distributed under Common Public Licence at website http://www.partow.net/programming/exprtk/ 
#### Graphical User Interface
We used QT version 4.8 as our GUI library. It was easy to use and is distributed with graphical tool to designing interface.
#### Plotting solutions
For plotting we choose MathGL library version 2.2 or higher. It is powerful library which is relatively easy to use and definitely easy to maintain and modify code which depend on that library.
#### Testing library
Our application was developed with use of Unit Tests, which basically test all functions of our program. For that purpose we used UnitTest++ library version 1.4 or higher.
#### Development environment
We develop our application with use of QtCreator IDE (Integrated Development Environment) and it serve us as main application in whole development process. We chose it because it supports natively designing GUI for Qt library.

We develop and compile our program on machines which are running under Ubuntu 64 bit Operating System (versions 12.04, 14.04 and 15.04 was tested)
#### Version Control System
We chose GIT as our Version Control System - it provide detailed history of changes inside our code and allow us to restore previous state of our work. It significantly increase our productivity. We also use github internet service to store up-to-date copy of our code.
#### Continuous Integration
Github service allowed us to use TravisCI service for Continuous Integration. Travis checks every change in code and compile our code on remote machine to ensure that last change does not break anything. It allows us to early bug fixing. For our code it compiles only our Unit Tests because they define how our algorithm behaves. History of compilations is available under https://travis-ci.org/pawel-jakubowski/NSGA

