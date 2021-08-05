## Introduction
CMake Addon folder structure follows [Directory Layout and Source Conventions](https://gcc.gnu.org/onlinedocs/libstdc++/manual/source_organization.html). There are directories implemented in extension:
* `<application-name>` application source code
* `build` binaries
* `cmake` CMake Addon extension
* `docs` Doxygen documentation 
* `libs` third-party & common modules

## Project folder structure example
> Folder structure options and naming conventions for software projects 
* Top level directory:
```
<application-name>
├── <application-name>             # application sources
|   ├── include                    # definitions
|   |   └── <application-name>     # definition namespace
|   |       ├── header.h(pp)
|   |       └── ...
|   ├── src                        # source code 
|   |   ├── source.c(pp)
|   |   └── ...
|   ├── tests                      # integration tests
|   |   ├── main.cpp
|   |   └── test_***.cpp           # expected source files with `test_` prefix
|   └── CMakeLists.txt             # expected `create_module` function with `TYPE executable` parameter
├── build
├── cmake                          # included as git submodule
├── docs
├── libs                           # contain all project modules
|   ├── <library-name>             # library that application uses
|   |   ├── include                # library definitions
|   |   |   └── <library-name>     # definition namespace
|   |   |       ├── header.h(pp)
|   |   |       └── ...
|   |   ├── src                    # source code 
|   |   |   ├── source.c(pp)
|   |   |   └── ...
|   |   ├── tests                  # unit tests
|   |   |   ├── main.cpp
|   |   |   └── test_***.cpp       # expected source files with `test_` prefix
|   |   └── CMakeLists.txt         # expected `create_module` function
|   └── ...                        # other modules
├── conanfile.txt                  # expected to use Conan package manager
└── README.md
```