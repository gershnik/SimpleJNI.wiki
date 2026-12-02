## Building the C++ library

SimpleJNI comes with a portable CMake script that *should* work everywhere. It is actively tested with:

* Xcode 16.4 and above
* Android NDK 21.3.6528147 and above
* Visual Studio 2022 and above
* GCC 11 and above
* Clang 13 and above

It **might** also work with older C++17-compatible toolchains, but these are not actively tested.

### Android

SimpleJNI needs to be built with RTTI and exceptions enabled.
As on every other platform, C++17 mode is required.

### CMake via FetchContent

With modern CMake, the easiest way to use this library is:

```cmake
include(FetchContent)
FetchContent_Declare(SimpleJNI
    GIT_REPOSITORY https://github.com/gershnik/SimpleJNI.git
    GIT_TAG        <desired tag like 3.18>
)
FetchContent_MakeAvailable(SimpleJNI)
...
#The library name is smjni for backward compatibility
target_link_libraries(mytarget
PRIVATE
  smjni::smjni
)
```
> ℹ&#xFE0F; _[What is FetchContent?](https://cmake.org/cmake/help/latest/module/FetchContent.html)_

### CMake from download

Alternatively, you can download `SimpleJNI-X.Y-cpp-only.zip` from the [Releases](https://github.com/gershnik/SimpleJNI/releases) page, unpack it into an empty directory and do this:

```cmake
add_subdirectory(<unpack_path> SimpleJNI)
...
#The library name is smjni for backward compatibility
target_link_libraries(mytarget
PRIVATE
  smjni::smjni
)
```

A clone of this repository can be used the same way.

### Building and installing on your system

You can also build and install this library on your system using CMake.

1. Download `SimpleJNI-X.Y-cpp-only.zip` from the [Releases](https://github.com/gershnik/SimpleJNI/releases) page and unpack it into an empty directory SOME_PATH.
2. On the command line:
```bash
cd SOME_PATH
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release

#install to /usr/local
sudo cmake --install build --config Release
#or for a different prefix
#cmake --install build --config Release --prefix /usr
```

If you use a clone of this repository instead of the release archive, add `-DSMJNI_NO_TESTS=ON` to the first `cmake` command. Otherwise configuration also sets up the tests, which requires a JDK and downloads additional dependencies.

Once the library has been installed, it can be used in the following ways:

#### Basic use

Set the include directory to `<prefix>/include` and link with the `smjni` library from `<prefix>/lib`, where `<prefix>` is the install prefix from above. You will also need the [JNI headers](#jni-headers) on your include path.

#### CMake package

```cmake
find_package(smjni)

target_link_libraries(mytarget
PRIVATE
  smjni::smjni
)
```

#### Via `pkg-config`

Add the output of `pkg-config --cflags smjni` to your compiler flags and the output of `pkg-config --libs smjni` to your linker flags.
You will also need the [JNI headers](#jni-headers) on your include path.

Note that the default installation prefix `/usr/local` might not be in the list of places your
`pkg-config` looks into. If so, you might need to do:
```bash
export PKG_CONFIG_PATH=/usr/local/share/pkgconfig
```
before running `pkg-config`.

### Use directly

If you use a build system other than CMake, you can also add the library sources to your build directly. You will need to:

* Build all `*.cpp` files under the `src` directory and link them with your code
* Add the `inc` directory to your include path
* Add the [JNI headers](#jni-headers) to your include path

Building requires C++17 and a modern standard library.

### JNI headers

When building with the Android NDK, `jni.h` is always available and nothing needs to be done.

On other platforms, the JNI headers come from a JDK. All the CMake methods above locate them automatically using CMake's [FindJNI](https://cmake.org/cmake/help/latest/module/FindJNI.html) module. If it picks the wrong JDK or can't find one, set `JNI_INCLUDE_DIRS` to the directories that contain `jni.h` and `jni_md.h` when configuring your project.

With other methods, add these directories to your include path yourself. They are usually `$JAVA_HOME/include` and its platform-specific subdirectory, such as `$JAVA_HOME/include/linux`, `$JAVA_HOME/include/darwin` or `$JAVA_HOME/include/win32`.

## Building the JniGen code generator

In general, you don't need to build JniGen yourself. Its annotations and annotation processors are published on Maven Central (see [[Integrating JniGen]]), and the prebuilt jars are also available as `SimpleJNI-X.Y-jnigen.zip` on the [Releases](https://github.com/gershnik/SimpleJNI/releases) page. Building it is only necessary if you want to modify it or use unreleased code.

Building JniGen requires JDK 17 or later and internet access, because on the first run Gradle downloads itself and the dependencies.

The code generator uses the Gradle build system. The easiest way to build it is to open the `jnigen` folder in Android Studio or IntelliJ and build from there.
Alternatively, you can use the command line:
```bash
cd jnigen
./gradlew assemble
```
The following will be produced in the `jnigen/build` folder:

* `jnigen-annotations.jar`: the annotations
* `jnigen.jar`: the annotation processor for Java and KAPT
* `kjnigen.jar`: the annotation processor for KSP

## Building and running tests

Build and execution of tests are driven from C++ and use CMake. The CMake build invokes Gradle to build the Java parts as necessary.

To build and run the tests you will need:

* JDK 17 or later. This is required by Gradle and the test build, not by the library itself.
* Internet access. Configuration downloads [doctest](https://github.com/doctest/doctest), and on the first run Gradle downloads itself and the Java dependencies.

Tests are configured from the root of the repository:
```bash
cmake -S . -B build

#This runs native functionality tests.
#Normally the tests run on the desktop unless you have configured CMake with an Android
#toolchain. In the latter case, make sure you have exactly 1 emulator or device running.
cmake --build build --config Debug --target test-native

#This runs JniGen code generator tests.
cmake --build build --config Debug --target test-jnigen
```

The native tests are built and run once for each C++ standard: 17, 20 and 23. If your compiler doesn't support C++23, add `-DTEST_MAX_CXX_STANDARD=20` to the configure command.

To run the native tests on Android, configure with the NDK toolchain instead. For example:
```bash
cmake -S . -B build \
    -DCMAKE_TOOLCHAIN_FILE=$ANDROID_SDK_ROOT/ndk/<ndk version>/build/cmake/android.toolchain.cmake \
    -DANDROID_ABI=x86_64 \
    -DANDROID_PLATFORM=android-30 \
    -DANDROID_STL=c++_static \
    -DTEST_MAX_CXX_STANDARD=20
```
Running the tests on Android additionally requires:

* The NDK installed inside the Android SDK (which is where SDK Manager puts it). The build locates the SDK relative to the NDK.
* The following SDK packages: platform-tools (for `adb`), build-tools (for `d8`) and at least one platform (for `android.jar`). The latest installed build-tools and platform are used.
* Exactly one emulator or device running.
