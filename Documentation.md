The documentation is built with [sphinx-multiversion](https://holzhaus.github.io/sphinx-multiversion/master/index.html) using the `.rst` files in this [folder](https://github.com/iai-group/DialogueKit/tree/main/docs/source).
You can build the documentation and examine how it is displayed locally before making changes.

_Note_: you need to install the requirements in `requirements/docs_requirements.txt`. 

To build the documentation locally use the following command: 
```bash
sphinx-multiversion docs/source build/html
```
This will create the documentation for each version of the package in the folder `build/html`.
