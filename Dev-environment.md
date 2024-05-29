To make a local dev environment after checking out the source

````
# Ensure you are on the sqlite3mc branch
git switch sqlite3mc

# do this once
python3 -m venv .venv

# do this once if you use vscode / language server
make langserver

# this updates the current shell to pick up tools from the .venv directory
. .venv/bin/activate

# this updates the development packages
make dev-depends

# to build
python3 setup.py build_ext --inplace --force --enable-all-extensions

@ to customize build
env CC=clang CFLAGS="-Og -DTHIS=THAT" LDFLAGS="-flto" sqlite3_io_methods
To make a local dev environment after checking out the source

````
# Ensure you are on the sqlite3mc branch
git switch sqlite3mc

# do this once
python3 -m venv .venv

# do this once if you use vscode / language server
make langserver

# this updates the current shell to pick up tools from the .venv directory
. .venv/bin/activate

# this updates the development packages
make dev-depends

# to build
python3 setup.py build_ext --inplace --force --enable-all-extensions

@ to customize build
env CC=clang CFLAGS="-Og -DTHIS=THAT" LDFLAGS="-flto" python3 setup.py build_ext --inplace --force --enable-all-extensions

# to run all tests
python3 -m apsw.tests

# to run just our tests
python3 -m apsw.mctests

# To run gdb, invoke like this and set a breakpoint before starting the program
$ gdb --args python3 issue.py
(gdb) b mcIoFetch
Function "mcIoFetch" not defined.
Make breakpoint pending on future shared library load? (y or [n]) y
(gdb) run
````
