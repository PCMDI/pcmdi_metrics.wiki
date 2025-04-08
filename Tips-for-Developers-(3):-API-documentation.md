# Generate API documentation

To generate the API documentation automatically from inline comments using Python Docstrings, you need to follow below steps. The original instruction was provided by @tomvothecoder and edited by @lee1043. (2023-06)

## Enable sphinx extentions

Enable “[sphinx.etc.autodoc](https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html)”, “[sphinx.ext.autosummary](https://www.sphinx-doc.org/en/master/usage/extensions/autosummary.html)”, and “[sphinx.ext.napoleon](https://www.sphinx-doc.org/en/master/usage/extensions/napoleon.html)” ([source](https://github.com/xCDAT/xcdat/blob/main/docs/conf.py#L38-L40))

* Example: xCDAT uses the [NumPy style docstring](https://numpydoc.readthedocs.io/en/latest/format.html), which is the common format for scientific Python libraries. sphinx.ext.napoleon parses Google/NumPy docstring.
* (Optional) Use the [autoDocstring](https://marketplace.visualstudio.com/items?itemName=njpwerner.autodocstring) plugin in VSCode which makes generating docstrings super easy.

## Configure these extensions (example)

* [Autosummary](https://github.com/xCDAT/xcdat/blob/b46c331652ece58c13d00bb524a63f3aae750382/docs/conf.py#L47-L48)
* [Autodoc](https://github.com/xCDAT/xcdat/blob/b46c331652ece58c13d00bb524a63f3aae750382/docs/conf.py#L57-L63)
* [Napoleon](https://github.com/xCDAT/xcdat/blob/b46c331652ece58c13d00bb524a63f3aae750382/docs/conf.py#L65C1-L70)

## Deploy

Add an [api.rst](https://github.com/xCDAT/xcdat/blob/main/docs/api.rst) page to Sphinx that lists the APIs you want to show in the docs

* Example [api.rst](https://github.com/xCDAT/xcdat/blob/main/docs/api.rst)
* Make sure it is included in the [index.rst](https://github.com/xCDAT/xcdat/blob/main/docs/index.rst?plain=1#L209)

## Resources

Additional [tutorial](https://jackmckew.dev/automatically-generate-documentation-with-sphinx.html) is available for further information.