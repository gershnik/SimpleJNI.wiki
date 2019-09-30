# Building C++ library

Smjni comes with a portable CMake script that *should* work everywhere.

### Android 

Smjni requires to be built with RTTI and exceptions enabled. It should work with GNU STL or LLVM libc++. It might or might not work with STLPort. 
As on every other platfrom C++14 mode is required.

### CMake

Clone this repository somewhere

Add the following to your CMakeLists.txt

```cmake
add_subdirectory("/path/to/smjni" ${CMAKE_CURRENT_BINARY_DIR}/smjni)

#set relevant C++14 flag for your compiler here
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++14")

target_link_libraries(your_target_name smjni ${JAVA_JVM_LIBRARY})
```

### Other build systems

You will need to 

* Build all *.cpp files under src directory and link them with your code
* Add inc directory to your include path

Build requires C++14 and a modern standard library.

# Building JniGen Code Generator

The code generator uses Gradle build system. The easiest way to build it is to open `jnigen` folder in Android Studio or IntelliJ and build from there. 
Alternatively you can use command line
```bash
cd jnigen
./gradlew assemble
```
The `jnigen.jar` and `jnigen-annotations.jar` will be produced in `jnigen/build` folder.

# Building and running tests

Tests build and execution is driven from Java side and uses Gradle. Gradle build invokes CMake as necessary. You should have CMake in your PATH for this to work.
As with code generator you can either open `tests` folder in Android Studio or IntelliJ and build `test` Gradle task there. 
Alternatively you can use command line
```bash
cd tests
./gradlew test
```

