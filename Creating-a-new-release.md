Follow [PEP 440](https://www.python.org/dev/peps/pep-0440/#public-version-identifiers).

1. Create a new branch `maint/x.y.z`.
1. Update the examples in `README.md` (use the new version)
1. Build wheel (`python setup.py bdist_wheel`)
1. Test installation of wheel in fresh python3 docker container
    - Fix any issues and redo previous step
1. Merge the branch into master.
1. Tag master branch `neurodocker version x.y.z`
    - Use `git tag -a -m 'neurodocker version x.y.z' x.y.z`
1. Rebuild the wheel with `python setup.py bdist_wheel`
1. Upload wheel to PyPi with `twine upload dist/*`
1. Build new Docker container and upload to DockerHub
1. Remove the `maint/x.y.z` branch. We won't maintain old version, just release new ones.

Adapted from [scikit-learn's wiki](https://github.com/scikit-learn/scikit-learn/wiki/How-to-make-a-release).