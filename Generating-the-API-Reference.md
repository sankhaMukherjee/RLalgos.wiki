[Sphinx](http://www.sphinx-doc.org/en/master/index.html) is used for generating documentation for the project. In particular the [Autodoc](http://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html) extension allows the generation of API documentation directly from doc strings present within the different files. 

For generating the API, type `make doc` in the [`src`](../blob/master/src) folder. This will generate HTML documentation within the [`docs`](../blob/master/docs) folder.

You are highly encouraged to generate proper doc strings for all your code. Please remember to add documentation of new modules and libraries in the `__init__.py` functions within each folder.

The full API reference is present [here](https://sankhamukherjee.github.io/RLalgos/index.html).