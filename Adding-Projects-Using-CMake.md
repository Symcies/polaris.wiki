Now that you have a taste of creating your own POLARIS objects ([Building Your First Agent](https://github.com/anl-tracc/polaris/wiki/Building Your First Agent)), you probably want to add a project of your own. This guide will cover how you can utilize CMake to add libraries and executables on multiple platforms.

1) Open up the main CMakeLists.txt located in the root directory

2) Determine whether your project is an executable or a library. If it is an executable, it will live in the apps folder - if it is a library it will live in the libs folder.

2) Add your project to the list of include directories

```CMake
#Other POLARIS projects
include_directories(libs)
include_directories(libs/io)
include_directories(libs/core)
include_directories(libs/repository) 
include_directories(libs/traffic_simulator)
include_directories(libs/scenario_manager)
include_directories(libs/population_synthesis)
include_directories(apps)
include_directories(tests)
#Adding the my_project library and my_project application
include_directories(libs/my_library)
include_directories(apps/my_application)
```

3) Add your project to the list of sub directories

```CMake
#Other POLARIS projects
add_subdirectory(libs/core) 
add_subdirectory(libs/repository) 
add_subdirectory(libs/io) 
add_subdirectory(libs/spatial) 
add_subdirectory(libs/routing) 
add_subdirectory(libs/traffic_simulator)
add_subdirectory(libs/scenario_manager)
add_subdirectory(libs/population_synthesis)
add_subdirectory(libs/activity_simulator)
#Adding the my_project library and my_project application
include_directories(libs/my_library)
include_directories(apps/my_application)
```

4) 