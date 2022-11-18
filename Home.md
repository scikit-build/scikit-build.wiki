# Roadmap

This is a proposed roadmap for Scikit-build during 2022-2025, during support of NSF cooperative agreement [OAC-2209877](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2209877&HistoricalAwards=false).


## Some smaller work items

* [ ] Use standard PyTest idioms like composable fixtures to make testing simpler and easier - could make it easier to test installs, for example.

## The next generation Scikit-build

We have been developing a pure PEP 517 builder, called scikit-build-core.

The following limitations are present compared to classic scikit-build:

- The minimum supported CMake is 3.15
- The minimum supported Python is 3.7

Some known missing features that will be developed soon:

- [ ] No support for caching between builds
- [ ] No editable mode support
- [ ] The docs are not written
- [ ] Dedicated entrypoints are planned for projects wanting to support discovery
- [ ] No support for other targets besides install
- [ ] Wheels are not fully reproducible yet
- [ ] Windows ARM support missing

Once this is ready, classic scikit-build will move to using scikit-build-core. This will provide _some_ of the benefits for classic scikit-build core users (but not all, users should directly use scikit-build-core in their pyproject.toml's for all benefits). This would solve some long-standing feature requests, like supporting setup.cfg / pyproject.toml.


## Mid-term goals


* [ ] Add a cookiecutter to make it easy to setup a new project combining Python and C++, similar to gh:scikit-hep/cookie
* [ ] Work on expanded documentation, updating and writing tutorials



## Other plans


* [ ] Add extension discovery system, probably based on entrypoints, allowing projects (pybind11 to start) to broadcast that they have a CMake package configuration file. Could create ecosystem of PyPI/Conda projects that provide CMake interfaces!
* [ ] Work on an extensionlib PEP for generalized build plugins.
