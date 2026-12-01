## Building the C++ library

SimpleJNI comes with a portable CMake script that *should* work everywhere. It has been tested with:

* Xcode 13 and above
* Android NDK 23.0.7599858 and above
* Visual Studio 16.11.2 and above
* GCC 9.3.0 and above

### Android

SimpleJNI needs to be built with RTTI and exceptions enabled.
As on every other platform, C++17 mode is required.

### CMake

#### Easy method

First, have CMake fetch the SimpleJNI library (replace the `GIT_TAG` value with the version you want to fetch).

```cmake
include(FetchContent)
FetchContent_Declare(SimpleJNI
        GIT_REPOSITORY git@github.com:gershnik/SimpleJNI.git
        GIT_TAG 3.16
)
FetchContent_MakeAvailable(SimpleJNI)
```

Then declare a dependency on SimpleJNI in your library or executable:

```cmake
#The library name is smjni for backward compatibility
target_link_libraries(your_target_name smjni::smjni)
```

#### Manual method

Clone the SimpleJNI repository somewhere.

Add the following to your `CMakeLists.txt`:

```cmake
add_subdirectory("/path/to/SimpleJNI" ${CMAKE_CURRENT_BINARY_DIR}/SimpleJNI)

#The library name is smjni for backward compatibility
target_link_libraries(your_target_name smjni::smjni)
```

### Other build systems

You will need to:

* Build all `*.cpp` files under the `src` directory and link them with your code
* Add the `inc` directory to your include path

Building requires C++17 and a modern standard library.

## Building the JniGen code generator

The code generator uses the Gradle build system. The easiest way to build it is to open the `jnigen` folder in Android Studio or IntelliJ and build from there.
Alternatively, you can use the command line:
```bash
cd jnigen
./gradlew assemble
```
`jnigen.jar` and `jnigen-annotations.jar` will be produced in the `jnigen/build` folder.

## Building and running tests

Build and execution of tests are driven from C++ and use CMake. The CMake build invokes Gradle to build the Java parts as necessary. You should have CMake in your PATH for this to work.
```bash
cd tests
mkdir build
cd build
cmake ..

#This runs native functionality tests.
#Normally the tests run on the desktop unless you have configured CMake with an Android
#toolchain. In the latter case, make sure you have exactly 1 emulator or device running.
cmake --build . --config Debug --target test-native

#This runs JniGen code generator tests.
cmake --build . --config Debug --target test-jnigen
```
