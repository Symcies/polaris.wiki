Now that you have a taste of creating your own POLARIS objects ([Building Your First Agent](https://github.com/anl-tracc/polaris/wiki/Building Your First Agent)), you probably want to add a project of your own. This guide will cover how you can utilize CMake to add libraries and executables on multiple platforms.

1. Add your project to the list of include directories

```CMake
include_directories(libs)
include_directories(libs/io)
include_directories(libs/core)
include_directories(libs/repository) 
include_directories(libs/traffic_simulator)
include_directories(libs/scenario_manager)
include_directories(libs/population_synthesis)
include_directories(apps)
include_directories(tests)
```