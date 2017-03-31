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

## Example 1: Using only COMMS Library
```
list(APPEND CMAKE_PREFIX_PATH "/path/to/comms_champion/install/dir")
find_package(CommsChampion NO_MODULE)
if (NOT CC_COMMS_FOUND)
    message(FATAL_ERROR "COMMS Library hasn't been found!")
endif ()
include_directories(${CC_INCLUDE_DIRS})
```

## Example 2: Developing CommsChampion Plugin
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
