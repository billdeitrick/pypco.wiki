1. Ensure version information has been updated in pypco/__init__.py, setup.py, and docs/source/conf.py
1. Ensure the changelog is up to date for the release. Everything in the [Unreleased] section should now be under the heading for the current release.
1. Push changes up to GitHub, and wait for the results of the Travis build. Move ahead once Travis build has completed successfully.
1. Build files to be uploaded using `python setup.py sdist bdist_wheel`
1. For good measure, test extracting and installing the tarball in a virtualenv. Ensure the `pypco` package extracts successfully and the version is correct (import the package and then call `pypco.__version__`).
1. Create Github release.
1. Push the package up to test PyPi using `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`. Enter creds if prompted.
1. Using a virtualenv, install the package from test PyPi and ensure it imports correctly: `pip install -i https://test.pypi.org/simple/ pypco`. Ensure the version is correct by importing the package and then calling `pypco.__version__`.
1. Push the package up to production PyPi with `twine upload dist/*`. Enter creds if prompted.
1. Using another virtualenv, test that the package can be installed from production PyPi using `pip install pypco`. Ensure the version is correct by importing the package and then calling `pypco.__version__`.
