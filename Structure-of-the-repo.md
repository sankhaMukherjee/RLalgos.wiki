# Overall folder structure

## Overview

The repository is divided into an overall folder structure. It might be a little confusing in the beginning. However, once one has understood the overall structure of how the code is arranged, it will be significantly easier for a user to generate and test programs in a reliable manner. This is created using the [myCutter](https://github.com/sankhaMukherjee/myCutter) cookiecutter. Inspiration was obtained from several other [cookiecutters](https://github.com/audreyr/cookiecutter) within the original project.

The overall folder structure is shown below. Each section will be expounded upon within their own subsections. However, we would like to begin by looking into how the program is structured in general. 

```
├── bin
├── config
│   └── modules
├── docs
├── env
├── installers
├── models
├── notebooks
├── results
├── Makefile
├── src
│   ├── Makefile
│   ├── RLalgos.py
│   ├── lib
│   ├── logs
│   └── modules
└── tests
```

One line descriptions of the programming structure is as follows:

- `bin` contains any shell commands that 
- `config` contains json configuration files to be used by other parts of the program
- `docs` contains API automatically generated using Sphinx
- `env` is the default location of the virtual environment that will be generated for this program
- `installers` contains specific installers that are needed for this program. These will be installed through the `pip` installer within the current virtual environment
- `models` contains saved models for distribution
- `results` contains all results that will be generated
- `src` is the location where all your code is located. It is also the location from where you will fun various tests
   - `Makefile` allows you to specify different ways of running code
   - `RLalgos.py` is the main program that can deploy any module of your choosing
   - `lib` contains libraries used by other parts of the program
   - `logs` contains libraries for logging, and also all log files are rendered here
   - `modules` contains modules which can be run independently on one another. You should put different types if optimization code here
- `tests` contains unit tests for various purposes

## The functional abstraction

The folder structure revolves around a set of functional abstractions. These are discussed next. The function form is what empowers the user in generating various tests, and deploying them quickly. The most important of the functional forms revolves around the idea of `modules`. These are *functionally independent* units of code that should be executed at any one time. Examples of such functional abstractions are:

- downloading data
- cleaning data
- Database ETL for a particular task
- training a particular model
- visualizing the results of a particular model
- plotting comparative results of many models
- generating graphs for reports

Notice that not only are these tasks independent, they are typically something that you would not want to repeat every single time you run a particular program. 

## `config`

Config comprises of 

```
├── bin
├── config
│   └── modules
├── docs
├── env
├── installers
│   ├── gym
│   └── python
├── models
├── notebooks
├── results
├── src
│   ├── lib
│   │   ├── agents
│   │   ├── argParsers
│   │   ├── databaseIO
│   │   ├── envs
│   │   ├── resultGraph
│   │   ├── rl
│   │   ├── testLib
│   │   └── utils
│   ├── logs
│   └── modules
│       ├── displayResults
│       ├── DQNagent
│       ├── module1
│       ├── playAgent
│       ├── testAgents
│       └── tests
└── tests
```