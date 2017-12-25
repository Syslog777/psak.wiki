### PSAK Framework
PSAK is simple to intergrate with, provided a intermediate
understanding of software develpment and Python 3.

PSAK Package  | Description
------------- | -------------
psak_project.psak_core | holds the psak project
psak_project.modules | holds each psak exploit module package
psak_project.psak_exceptions | holds psak exception classes
psak_project.setup.py | installs psak 

### Adding modules to psak
* All code must follow the Google Python style  at 
guide https://google.github.io/styleguide/pyguide.html
* Always add a __init__.py file to python packages or they will not be added to the 
project installation package list
* Place your module package in psak_project.modules
* Specify a class
