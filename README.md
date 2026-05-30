## Srijans Toml Project

The python toml based configuration management, build is modern way of managing your python applications. 
This is used for building packages, projects that is consumed by other people. 

Important sections include 
1. **[build-system]** which defines the build and backend-build to use. The backend-build is the tooling used to build the project.
2. **[project.script]** used for creating exe script to run the project. 
3. **[project.dependencies]** You no longer need requirements.txt file when you use a toml based configuration. You can specify it in this section. You can also make dev and test dependencies using [project.dev-dependencies] etc. In order to install your dependencies the command is slightly different. `pip install -e .` This indicates that you are installing the project dependencies of the application. You can likewise install dev dependencies `pip install -e .[dev]`


