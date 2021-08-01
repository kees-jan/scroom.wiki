CLion currently is my favorite development environment on Linux. Especially the cmake-integration and the resulting intellisense is superb. To get you started:
* Define a toolchain (in File->Settings->Build, Execution, Deployment->Toolchain)
  * Scroom is using C++20 features, so Clang or Gcc version 10 or newer are recommended
* Define a new profile (in File->Settings->Build, Execution, Deployment->CMake)
Now the Run/Debug drop-down box should get populated (top right of the CLion window). In it, click "Edit configurations"
* Select CMake Application->scroom 
  * Set "Target" to "All targets" (otherwise the plugins won't get build)
  * In "Environment variables, type `source /home/kees-jan/src/scroom/cmake-build-debug-clang-10/ENVIRONMENT` (or wherever your scroom workarea happens to be)
* Select CTest Application->All CTest
  * Add `-j4` (or however many cores you have) to "CTest Arguments". That should run the tests in parallel, speeding them up.

## Careful!

You'll notice that the environment variables file we supplied above (<code>source /home/kees-jan/src/scroom/cmake-build-**debug-clang-10**/ENVIRONMENT</code>) contains both the name of the profile (`debug`) and the toolchain (`clang-10`). However, if you change profile or toolchain, the path **won't get updated** automatically. You have to do that by hand, otherwise the wrong plugins will be used. [This issue has been reported to JetBrains](https://youtrack.jetbrains.com/issue/CPP-24617).

## Windows

Please see [[Scroom on Windows]].