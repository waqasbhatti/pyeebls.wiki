# Building manylinux1 wheels

This write-up is mostly so I don't forget again how to make Linux `manylinux1` wheels for pyeebls. Building MacOS and Windows wheels is still annoyingly complicated, so I'll need to figure out how I did that the last time.

```bash
$ docker pull quay.io/pypa/manylinux1_x86_64
$ cd /path/to/pyeebls-repo
$ mkdir wheelhouse
$ cd wheelhouse
$ docker run -it -v $(pwd):/io <manylinux1 image hash> /bin/bash
```

Once inside the container, install the dependencies:

```bash
$ yum install python-devel numpy atlas-devel gcc gcc-gfortan

# all of the Pythons live in /opt/python/
# create a virtualenv with the one you want - in this case Py37
$ /opt/python/cp37-cp37m/bin/python3 -m venv /work
$ git clone https://github.com/waqasbhatti/pyeebls 
$ source /work/bin/activate
$ pip install pip setuptools auditwheel -U 
$ pip install numpy
```

Build the `manylinux1` wheel for the Python you want:

```bash
$ cd pyeebls/
$ pip wheel -w /io .
$ auditwheel repair -w /io /io/pyeebls-0.1.6-cp37-cp37m-linux_x86_64.whl
```

Check if it works by making a new virtualenv and installing the pyeebls wheel directly from the wheel using pip. Another good test is to docker pull an Alpine Linux container and mount the wheelhouse directory there, and then do a pip install from the wheel there. If everything works as expected, it should install correctly with no compiling needed and import fine.