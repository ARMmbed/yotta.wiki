# Update Version

https://github.com/ARMmbed/yotta/blob/master/yotta/version.txt

# Set up a ~/.pypirc

```txt
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
repository=https://upload.pypi.org/legacy/
username=<pypi username>
password=<pypi password>

[pypitest]
repository=https://test.pypi.org/legacy/
username=<pypi username>
password=<pypi password>
```

# Bundle

```bash
> python setup.py sdist
```

# Upload

```bash
> twine upload -r pypitest dist/yotta-0.19.0.tar.gz 
> twine upload -r pypi dist/yotta-0.19.0.tar.gz 
```
