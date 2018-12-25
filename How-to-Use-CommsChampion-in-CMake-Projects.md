# Using Externally Compiled CommsChampion Project
The [comms_champion](https://github.com/arobenko/comms_champion) project creates and installs **CommsChampionConfig.cmake** configuration file. In order to be able to use it please perform the following steps:

- Update the **CMAKE_PREFIX_PATH** variable to include path to the installation directory of the **CommsChampion** build.
```
list(APPEND CMAKE_PREFIX_PATH "/path/to/comms_champion/install/dir")
```

- Find the **CommsChampion** package.
```
find_package(CommsChampion NO_MODULE)
```

If the **CommsChampionConfig.cmake** configuration file has been successfully found, the following variables will be set:

- **CC_COMMS_FOUND** - If TRUE, the **COMMS** headers only library has been successfully found.
- **CC_COMMS_CHAMPION_FOUND** - If TRUE, the library to develop plugins for [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) has been found.
- **CC_INCLUDE_DIRS** - Common include directories, pass this value to **include_directories()** call.
- **CC_PLUGIN_LIBRARIES** - Path to the library used for plugin development.
- **CC_PLUGIN_LIBRARY_DIRS** - Path where to look for plugin library, pass this value to **link_directories()** call.
- **CC_ROOT_DIR** - The installation directory of the [comms_champion](https://github.com/arobenko/comms_champion) project.
- **CC_PLUGIN_DIR** - Expected directory containing plugins searched by the [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools). New plugins can be installed here.
- **CC_CMAKE_DIR** - Directory containing various CMake scripts installed by [comms_champion](https://github.com/arobenko/comms_champion) project.

Since version v0.29 it is possible to use the following cmake **targets**:
- **cc::comms** - Target for headers only 
[COMMS library](https://github.com/arobenko/comms_champion#comms-library). 
Linking to this target will set the include paths as well as force some
compilation options (such as disabling some warnings on Windows system).
- **cc::comms_champion** - Target for **comms_champion** library used to 
develop plugins. Linking to this target will set the include paths as well as
force linkage to some required Qt5 libraries.


## Example 1: Using only COMMS Library
```
list(APPEND CMAKE_PREFIX_PATH "/path/to/comms_champion/install/dir")
find_package(CommsChampion NO_MODULE)
if (NOT CC_COMMS_FOUND)
    message(FATAL_ERROR "COMMS Library hasn't been found!")
endif ()
include_directories(${CC_INCLUDE_DIRS})
```

## Example 2: Using only COMMS Library, but as target
```
list(APPEND CMAKE_PREFIX_PATH "/path/to/comms_champion/install/dir")
find_package(CommsChampion NO_MODULE)
if (NOT TARGET cc::comms)
    message(FATAL_ERROR "COMMS Library hasn't been found!")
endif ()

add_executable(my_app src1.cpp src2.cpp)
target_link_libraries(my_app cc::comms)
```

## Example 3: Developing CommsChampion Plugin
```
list(APPEND CMAKE_PREFIX_PATH "/path/to/comms_champion/install/dir")
find_package(CommsChampion NO_MODULE)
if (NOT CC_COMMS_CHAMPION_FOUND)
    message(WARNING "CommsChampion plugins library hasn't been found, can't compile plugin!")
    return()
endif ()

include_directories(${CC_INCLUDE_DIRS})
link_directories(${CC_PLUGIN_LIBRARY_DIRS})

add_library(my_plugin ...)
target_link_libraries(my_plugin ${CC_PLUGIN_LIBRARIES})
```

## Example 4: Developing CommsChampion Plugin, but using cc::comms_champion target
```
list(APPEND CMAKE_PREFIX_PATH "/path/to/comms_champion/install/dir")
find_package(CommsChampion NO_MODULE)
if (NOT TARGET cc::comms_champion)
    message(WARNING "CommsChampion plugins library hasn't been found, can't compile plugin!")
    return()
endif ()

add_library(my_plugin ...)
target_link_libraries(my_plugin cc::comms_champion)
```

# Checkout CommsChampion During Build Process
The CMake allows introducing and building external dependencies using
[ExternalProject](https://cmake.org/cmake/help/v3.0/module/ExternalProject.html#module:ExternalProject)
module. However, it is recommended to checkout the 
[CommsChampion](https://github.com/arobenko/comms_champion) sources **before**
call to *ExternalProject_Add()* function. After the checkout, include 
[cmake/DefineExternalProjectTargets.cmake](https://github.com/arobenko/comms_champion/blob/master/cmake/DefineExternalProjectTargets.cmake) 
script to define all the targets to be created during the build. Then
use the defined variables and/or **cc::comms** and **comms::comms_champion** targets
in the build process just like described earlier in this page. 

For example:
```
set (cc_tag "master")
set (cc_main_dir "${CMAKE_BINARY_DIR}/comms_champion")
set (cc_src_dir "${cc_main_dir}/src")
set (cc_bin_dir "${cc_main_dir}/build")
set (cc_install_dir "${cc_main_dir}/build/install")

find_package (Git REQUIRED)
if (EXISTS "${cc_src_dir}/.git")
    execute_process (
        COMMAND ${GIT_EXECUTABLE} fetch --depth 1
        WORKING_DIRECTORY ${cc_src_dir}
    )

    execute_process (
        COMMAND ${GIT_EXECUTABLE} checkout ${cc_tag}
        WORKING_DIRECTORY ${cc_src_dir}
    )
else ()
    execute_process (
        COMMAND ${CMAKE_COMMAND} -E remove_directory "${cc_src_dir}"
    )

    execute_process (
        COMMAND 
            ${GIT_EXECUTABLE} clone -b ${cc_tag} --depth 1 https://github.com/arobenko/comms_champion.git
                ${cc_src_dir}
        RESULT_VARIABLE git_result
    )

    if (NOT "${git_result}" STREQUAL "0")
        message (WARNING "git clone/checkout failed")
    endif ()
endif ()

set (EXT_CC_INSTALL_DIR ${cc_install_dir})
include (${cc_src_dir}/cmake/DefineExternalProjectTargets.cmake)

ExternalProject_Add(
    "${CC_EXTERNAL_TGT}"
    PREFIX "${cc_main_dir}"
    SOURCE_DIR "${cc_src_dir}"
    BINARY_DIR "${cc_bin_dir}"
    INSTALL_DIR "${cc_install_dir}"
    CMAKE_ARGS
        -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE} -DCMAKE_INSTALL_PREFIX=${cc_install_dir}
        -DCC_NO_UNIT_TESTS=ON -DCC_NO_WARN_AS_ERR=ON -DCMAKE_CXX_STANDARD=${CMAKE_CXX_STANDARD}
        -DCMAKE_C_COMPILER=${CMAKE_C_COMPILER} -DCMAKE_CXX_COMPILER=${CMAKE_CXX_COMPILER}
)
```
Please **note** the setting of **EXT_CC_INSTALL_DIR** variable before
inclusion of **DefineExternalProjectTargets.cmake** file.
Please open the definition of 
[cmake/DefineExternalProjectTargets.cmake](https://github.com/arobenko/comms_champion/blob/master/cmake/DefineExternalProjectTargets.cmake) and review the available control variables
listed at the beginning of the file.

