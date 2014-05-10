If you you receive the following error while attempting to install virtualenv with the command: ```$ pip install virtualenv```, try the solution below.

**Error**

```
Wheel installs require setuptools >= 0.8 for dist-info support.
pip's wheel support requires setuptools >= 0.8 for dist-info support.
```

**Solution**

```
sudo pip install setuptools --no-use-wheel --upgrade
```

**Additional information about the error:**

- [Stack Overflow on setuptools / wheel](http://stackoverflow.com/a/20906394)
- [http://wheel.readthedocs.org/en/latest/#wheel](wheel docs)