# Possible Roadmap

This is a proposed roadmap for Scikit-build. This will likely depend on funding, etc.

## Short-term goals

* [x] Work on CI testing, moving the CI to GitHub Actions (or Azure, anything but Travis, but GHA is the cleanest/most maintainable).
* [x] Work on CI building, probably using cibuildwheel, and allow downloading wheels for testing.
* [x] Add extended code quality checks, like black, flake8, using pre-commit to run checks.
* [x] Fix outstanding issues, like Apple Silicon support, MSVC 2019 support. Many of these can be addressed by reviewing existing PRs.

## Mid-term goals

* [ ] Update for newer CMake features, like dual-support for FindPython.
* [ ] Drop EOL versions of Python (2.7 and 3.5). This will be on or before Jan 1, 2022.
* [ ] Work on trying to fix caching or documenting deficiencies/workarounds, `pip install -e` does not work, I believe, and regular pip install no longer allows caching.
* [ ] Avoid usage of distutils (deprecated and to be removed in Python 3.12), try to minimize usage of setuptools internals where reasonable to do so.
* [ ] Refactor and split up code for easier future maintenance.
* [ ] Add a cookiecutter to make it easy to setup a new project combining Python and C++, similar to gh:scikit-hep/cookie
* [ ] Work on expanded documentation, updating and writing tutorials
* [ ] Add some static typing, at least externally. (Full static typing is tricky when still supporting Python 2).
* [ ] Use standard PyTest idioms like composable fixtures to make testing simpler and easier - could make it easier to test installs, for example.


## Long-term goals

* [ ] Support setup.cfg configuration as well, just like normal setuptools.
* [ ] Add a PEP 517 backend, which would take configuration from PEP 621 / `[tool.scikit-build]`, and would be run entirely through CMakeLists.txt, no setup.py required. Ensure PEP 660 is supported (new in Pip 21.3).
* [ ] Add extension discovery system, probably based on entrypoints, allowing projects (pybind11 to start) to broadcast that they have a CMake package configuration file. Could create ecosystem of PyPI/Conda projects that provide CMake interfaces!
* [ ] Investigate the possibility of a Poetry plugin or other integration (such as with trampolim).
