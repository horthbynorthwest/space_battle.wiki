# Virtual environments

### Why do I need one?

Virtual environments are used to help python use the correct version of python that's required for a projects dependencies. Since Python cannot differentiate between versions in its site-packages directory, virtual environments were created as a solution.

A virtual environment is a self-contained directory tree that contains a Python installation for a particular version of Python and a number of additional packages.

Common installation tools such as setuptools and pip work as expected with virtual environments. When a virtual environment is active, they install Python packages into the virtual environment without needing to be told to do so explicitly.

### Creating a virtual environment

This is done by using:

```python
python3 -m venv <name of your virtual environment>
```
This will create a folder which will contain a lot of other folders including files to activate/deactivate your venv

To activate type

```python
source venv/bin/activate
```
To deactivate simply type ``deactivate``
