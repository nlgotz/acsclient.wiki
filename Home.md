Welcome to the acsclient wiki!


# Package Maintenance
## Uploading to Pypi
1. Update setup.py version line
2. Git pull to make sure everything is up to date
3. Run `python setup.py sdist`
4. Run `twine upload dist/*`