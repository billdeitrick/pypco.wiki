Contributions to PyPCO are very welcome! While it's not possible to guarantee how quickly they'll be pulled into the master branch, efforts will be made as time permits. To help you get started, here are some basic instructions for getting your development environment up and running.

1. As per standard GitHub procedure, fork the PyPCO repository and then clone your fork to your local machine.
1. Make sure you have your Python interpreter installed, > 3.6. PyPCO is only tested on Python 3.6 and higher at this time.
1. Make sure you have [pipenv](https://pipenv.readthedocs.io/en/latest/) installed.
1. Use pipenv to install dependencies for PyPCO and create your virtualenv. Your commands should look something like this:
```bash
cd /path/to/clone/dir
pipenv install
```
5. You'll see the path to your new virtualenv printed in the pipenv output. To verify your environment is ready to go, you can run the following. If pypco imports correctly, all dependencies are installed and you are almost ready to start coding.
```bash
pipenv shell
python
>>> import pypco
>>>
```
6. Chances are, you'll be using some IDE or development-oriented text editor for your work on PyPCO. If applicable, be sure you've instructed your editor to use the python binary in the virtualenv you created above. This will ensure all dependencies can be found, and that you'll be able to take advantage of your editors code completion, linting, and debugging features.
6. PyPCO utilizes the Python unittest library for automated testing.

### Finished instructions coming soon!