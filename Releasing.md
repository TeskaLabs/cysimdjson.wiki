# Release procedure

Note: Inspired by https://towardsdatascience.com/how-to-upload-your-python-package-to-pypi-de1b363a1b3

## 1) Version bump in `setup.py`

```
...
version="21.11",
...
```


## 2) Check the version of simdjson

at https://github.com/simdjson/simdjson
and ./cysimdjson/simdjson folder


## 3) Create version tag in git

`21.11` for example

But don't push yet.


## 4) Initial clean up

```
rm -rf dist build
```

## 5) Create source distribution

```
python3 setup.py sdist
```


## 5) Create binary distributions

```
./build-linux-release.sh
```

## 6) Upload to pypi

```
twine upload dist/*
```