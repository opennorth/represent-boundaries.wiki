## Release process

* Update `CHANGELOG.md`
* Update version number in `setup.py` and in `loadshapefiles.py`
* Commit the changes

Test the build:

```
python setup.py develop
python setup.py sdist
```

Test the package (optional):

```
mktmpenv
cd dist
tar xzvf represent-boundaries-0.4.0.tar.gz
cd my_project-0.4.0/
python setup.py install
deactivate
```

Release the package:

* `python setup.py sdist upload`

Test the package (optional):

```
mktmpenv
pip install represent-boundaries
deactivate
```

Tag the release:

* `git tag 0.4.0`
* `git push`
* `git push --tags`

Check [PyPi](https://pypi.python.org/pypi/represent-boundaries).