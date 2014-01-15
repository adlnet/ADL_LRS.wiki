If you have difficulty installing virtualenv from fab...try these steps

**Error**

Wheel installs require setuptools >= 0.8 for dist-info support.
pip's wheel support requires setuptools >= 0.8 for dist-info support.

**Solution**

sudo pip install setuptools --no-use-wheel --upgrade