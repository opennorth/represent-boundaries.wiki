## Release process

* Check that `~/.pypirc` is configured
* Check that tests pass on [Travis](https://travis-ci.org/opennorth/represent-boundaries)
* Run `django-admin.py makemessages -l en` and `django-admin.py compilemessages` from the `boundaries` directory
* Update `CHANGELOG.md`
* Update version number in `setup.py` and in `loadshapefiles.py`
* Commit the changes
* Test the package: `python setup.py develop sdist`
* Release the package: `python setup.py sdist upload`
* Tag the release: `git tag x.x.x`
* Push the changes: `git push`
* Push the tags: `git push --tags`
* Check [PyPi](https://pypi.python.org/pypi/represent-boundaries)

Test the local package (optional):

```
mktmpenv
cd dist
tar xzvf represent-boundaries-*.tar.gz
cd my_project-*/
python setup.py install
deactivate
```

Test the remote package (optional):

```
mktmpenv
pip install represent-boundaries
deactivate
```