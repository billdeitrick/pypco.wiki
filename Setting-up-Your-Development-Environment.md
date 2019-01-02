Contributions to PyPCO are very welcome! While it's not possible to guarantee how quickly they'll be pulled into the master branch, efforts will be made as time permits. To help you get started, here are some basic instructions for getting your development environment up and running.

# Basic Environment Setup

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
6. Chances are, you'll be using some IDE or development-oriented text editor for your work on PyPCO. If applicable, be sure you've instructed your editor to use the python binary in the virtualenv you created above. This will ensure all dependencies can be found, and that you'll be able to take advantage of your editor's code completion, linting, and debugging features. At this point, you've done the bare minimum needed to start hacking away at PyPCO. Please see the below recommendations for utilizing existing unit tests and adding your own for new code.

## Environment Variables for Unit Tests and Builds

PyPCO's unit tests will look for a few different environment variables run tests against the PCO API and set up logging.

### Connecting to PCO

PyPCO utilizes the vcrpy and vcr_unittest libraries to automatically mock HTTP requests to the PCO API. This means that, unless you're adding functionality that requires new test calls out to the PCO API, you may not need to actually send requests to the PCO API to test your code. However, there is a good chance that you will need to do so. Set the following environment variables with your PCO App ID and PCO Secret, and the PyPCO test will automatically find and use your API credentials. Usually, the easiest way to set these up is a dotfile in the project root; the project's gitignore will ignore any .env files in the project root.

PCO_APP_ID

PCO_SECRET

You will still be able to run existing unit tests if you don't set these environment variables. PyPCO's tests will fail gracefully in the event they're not found.

One note regarding security: if you add new unit tests making calls to PCO, any data you retrieve will become public when you commit your code (because it is cached by vcrpy/vcr_unittest). Your API credentials (the Authorization header) are filtered out, but all other data is saved in a pyvcr "cassette". Don't build your unit tests against private data, and preferably develop your tests against a PCO account that doesn't contain any production data.

### Logging

PyPCO strives to maintain robust logging utilizing the standard Python logging library. This means that you can easily configure PyPCO to log to any facilities supported by the logging library. The PyPCO unit tests are configured to output debug logs to the path at the environment variable "PYPCO_LOG_DIR". A simple solution is to configure these logs to be written to a "logs" folder in the root of your pypco clone directory; PyPCO's gitignore is set to ignore this "logs" directory.

### Tox

By default, Tox will run builds for all supported Python versions plus another build to submit results to Codecov. There's usually no reason to run the Codecov build when testing on the local machine (uploads to Codecove will fail anyway). So, set an environment variable "TOXENV={py36,37}". This will only run the builds for Python 3.6 and 3.7 without submitting to Codecove. Of course, it may be desirable to add more Python versions here should pypco support more Python versions in the future. 
