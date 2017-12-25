### PSAK Framework
PSAK is simple to intergrate with, provided a intermediate
understanding of software develpment and Python 3.

PSAK Package  | Description
------------- | -------------
psak_core | holds the psak project
modules | holds each psak exploit module package
psak_exceptions | holds psak exception classes
setup.py | psak installation file 

### Adding modules to psak
* All code must closely follow the Google Python style at 
guide https://google.github.io/styleguide/pyguide.html
* Always add a __init__.py file to python packages or they will not be added to the 
project installation package list
* Specify a class for your exploit. This allows for a more dynamic system and adheres to
the psak framework
* Place your module package in psak_project.modules
* Do not add ```if __name__ == '__main__':
    main()``` to your module. That is solely for the main module located in psak_core.driver.psak
