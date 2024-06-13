SQLite uses 3 numbers like `3.46.1`

APSW adds one more number on the end like `3.46.1.7`.  It restarts at zero when the SQLite version changes.

The version number is picked up from [src/apswversion.h](https://github.com/utelle/apsw-sqlite3mc/blob/sqlite3mc/src/apswversion.h) ending up in the compiled code, and is used by `setup.py` for the package version number as used by pip/pypi.

The first three components must remain the SQLite version number.

The Python tooling will reject version numbers that do not [match this pattern](https://github.com/pypa/setuptools/blob/main/setuptools/_vendor/packaging/version.py#L115).



