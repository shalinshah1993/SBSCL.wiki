## Library introduction

The Systems Biology Simulation Core Library provides an efficient and exhaustive Java™ implementation of methods to interpret the content of models encoded in the Systems Biology Markup Language [SBML](http://sbml.org) and its numerical solution. This library is based on the [JSBML](http://sbml.org/Software/JSBML) project and can be used on every operating system, for which a Java Virtual Machine is available.

## Difference between forked repo and orginal repo
The original simulation library was developed by Dr. Dräger and others which is maintained [on his github account](https://github.com/draeger-lab/SBSCL). This repository was forked from the original version before summer 2018 as part of [Shalin's GSoC project](https://summerofcode.withgoogle.com/projects/#4691862107979776). During the course of summer, all the features and bug-fixes were added to this forked repositiory.

## A short summary of GSoC summer work:

### Proposed work finished:
- Added support for repeatedTasks, post-processing repeatedTasks
- Added support for simulation graph plots
- Added support for simulating hierarchical SBML models
- Replaced prioprietary IBM cplex dependency with open-source library SCPsolver
- Support for reading OMEX files

### Additional work finised:
- Reorganized simulation-core code as per maven standards
- Added JUnit tests to check features in the current build
- Added support for Travis continuous integration for build check
- Auto download test files such as SBMLTestSuite using Travis at compile time
- Added simplified support for OneStep and SteadyState simulations
- Added support for finding the nearest match simulation algorithm
- Added support for plotting sedml outputs
- Created a project website using maven
- Updated javadoc and license files using maven
- Several other bug-fixes and updated README

## Future 
All the work mentioned above has been extensively discussed and merged with Dr. Dräger's GitHub repository using a [pull-request](https://github.com/draeger-lab/SBSCL/pull/2). Additionally, all the issues created on this forked repository have been transfer to the original repository using [Issue mover for GitHub](https://github-issue-mover.appspot.com/)

`In future, Shalin will continue to contribute to SBSCL, however, this and all other work will happen on Draeger's GitHub repository. This repository will only serve as a demonstration of Shalin's summer work for GSoC'18.`

## Important links
- [Shalin's GSoC proposal abstract](https://summerofcode.withgoogle.com/projects/#4691862107979776)
- [Shalin's weekly GSoC blog](https://ssdoesgsoc.wordpress.com/)
- [Shalin's forked GitHub repository](https://github.com/shalinshah1993/SBSCL)
- [Pull-request with a list of all the commits](https://github.com/draeger-lab/SBSCL/pull/2)
- [Shalin's offical website](http://people.duke.edu/~sns37/)

