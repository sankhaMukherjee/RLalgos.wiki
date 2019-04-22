## Overview

The function form is what empowers the user in generating various tests, and deploying them quickly. The most important of the functional forms revolves around the idea of `modules`. These are *functionally independent* units of code that should be executed at any one time. Examples of such functional abstractions are:

- downloading data
- cleaning data
- Database ETL for a particular task
- training a particular model
- visualizing the results of a particular model
- plotting comparative results of many models
- generating graphs for reports

Notice that not only are these tasks independent, they are typically something that you would not want to repeat every single time you run a particular program. Some units might take a long time to execute. Hence it is important that one performs them once, and not every time a particular operation is performed. This is especially true when certain operations might take several days to complete. 

## Overall Project Structure

For this reason a `module` system is generated within the code. This will allow the use to generate free-standing modules which may be independently run without interference. The module system comprises of the following parts:

- A module folder
- A python file within the folder that will be dynamically loaded if necessary
- A `main()` function within this folder that will be called after loading the module
- A `config\module.json` config file that will be used to determine which modules should be run. Optionally, the modules to be run can be specified by command line parameters. More on this later. 

Overall, within the project, the module system comprises of the following files/folder structure. Here one can see three modules: `module1`, `anotherModule`, and `yetAnotherModule`. Of course, you would want to provide meaningful names to the different modules.

In this structure

```
├── config
│   ├── modules.json          # configuration specifying which module(s) to run
│   └── modules               # <== Module specific configurations
│       ├── module1.json
│       ├── anotherModule.json
│       └── yetAnotherModule.json
└── src
    ├── Makefile
    ├── <mainProgram>.py      # <== Main program (Here, RLalgos.py)
    └── modules
        ├── module1
        │   ├── __init__.py
        │   └── module1.py
        ├── anotherModule
        │   ├── __init__.py
        │   └── anotherModule.py
        └── yetAnotherModule
            ├── __init__.py
            └── yetAnotherModule.py
```