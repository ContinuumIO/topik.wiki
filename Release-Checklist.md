- [ ] Update HISTORY.rst
- [ ] Commit the changes: 
```
git add HISTORY.rst
git commit -m "Changelog for upcoming release 0.1.1."
```
- [ ] Tag build on Github as release(or on git commandline, push to Github)
- [ ] Update release notes for that release on Github
- [ ] Update version number (can also be minor or major)
```
versioneer install
```
- [ ] Install the package again for local development, but with the new version number:
```
pip install -e .
```
- [ ] Run the tests:
```
nosetests --with-doctest --cover-package=topik
```
- [ ] Release on PyPI by uploading both sdist and wheel:
```
python setup.py sdist upload
python setup.py bdist_wheel upload
```
- [ ] Test that it pip installs:
```
mktmpenv
pip install my_project
python -c "import topik; topik.__version__
deactivate
```
- [ ] Make conda package and upload to Memex Anaconda.org channel
```
conda build conda.recipe
```
- [ ] Test that it conda installs:
```
conda create -n topik_test python=2.7
activate topik_test
conda install -c memex topik
python -c "import topik; topik.__version__
deactivate
```
- [ ] Check the PyPI listing page to make sure that the README, release notes, and roadmap display properly. If not, copy and paste the RestructuredText into http://rst.ninjs.org/ to find out what broke the formatting.