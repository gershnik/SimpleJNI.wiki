SimpleJNI provides support for C++ friendly uniform access to Java arrays of both primitive types and Java objects. Recall from [[Declaring Java Types]] that you need to declare Java object array types via:
```cpp
DEFINE_ARRAY_JAVA_TYPE(jSomething);
```
This is required in order for the following to work.

You can create a new Java array as follows:
```cpp
JNIEnv * env = ...;
//Primitive type. Create int[25]
local_java_ref<jintArray> intArray = java_array_create<jint>(env, 25);

//Object type. Create Something[25] initialized to null
const auto & classOfSomething = java_classes::get<ClassOfSomething>();
local_java_ref<jSomethingArray> somethingArray = java_array_create(env, classOfSomething, 25, nullptr);
```

You can also create a primitive array initialized from C++ data. The element type must be given explicitly, and the source elements must be convertible to it:
```cpp
std::vector<jint> values = {1, 2, 3};

//From a pair of random access iterators
local_java_ref<jintArray> intArray = java_array_create<jint>(env, values.begin(), values.end());

//In C++20, with ranges available, you can also pass a range directly
local_java_ref<jintArray> intArray = java_array_create<jint>(env, values);
```

You access elements of Java arrays using the `java_array_access` class that presents an STL-compatible interface. For primitive types:

```cpp
java_array_access elements(env, intArray.c_ptr());

jsize size = elements.size();
jint x = elements[3];
elements[3] = 7;

for(jint val: elements)
{
    std::cout << val << ' '; 
}

for(jint & val: elements)
{
    val = 42;
}
//Must call commit() to save changes and make them visible to Java. 
//The argument being false indicates that we are not done yet and can still make more changes.
elements.commit(false);

for(jint & val: elements)
{
    val = 24;
}
//Must call commit() to save changes and close the access object. 
//Don't use it after that.
elements.commit(); 

```

The `commit()` method must be called if you made any changes to the array's elements. If you don't call it, all your changes will be discarded when the `java_array_access` object is destroyed. See the documentation for JNI's `Release<PrimitiveType>ArrayElements` and its various flags for more details.
The argument `done` maps to JNI's flags as follows:
* true (default): 0. Copy back the content and close the `java_array_access` object
* false: JNI_COMMIT. Copy back the content but do not close the `java_array_access` object

If `commit()` is not called, the destructor will release the elements with the `JNI_ABORT` flag.

For object types, you also use a `java_array_access<T>` object, but elements are accessed one by one and there is no `commit()` method.

```cpp
java_array_access elements(env, somethingArray.c_ptr());

jsize size = elements.size();
local_java_ref<jSomething> x = elements[3];
elements[3] = ...;

//Usually you don't want to use 'auto' here! 
//The elements sequence returns proxies
for(local_java_ref<jSomething> obj: elements)
{
    //use obj
}

//Use 'auto' if you also want to assign in the loop
for(auto proxy: elements)
{
    //assign
    proxy = ...;
    //read
    local_java_ref<jSomething> obj = proxy;
}

```

### Copying parts of primitive arrays
Just like with `GetStringChars` for strings (see [[Strings]]), `java_array_access` might give you direct access to the array's memory or a copy of it, and you have no control over which. It also gives you the whole array even if you only need a few elements. When you need only part of an array, or want the data in a buffer of your own, copy it explicitly instead:
```cpp
local_java_ref<jintArray> intArray = ...;
jint buffer[10];

//Copy 10 elements starting at index 5 from the Java array into the buffer
java_array_get_region(env, intArray, 5, 10, buffer);
//Copy 10 elements from the buffer into the Java array starting at index 5
java_array_set_region(env, intArray, 5, 10, buffer);

//In C++20, with ranges available, you can use any contiguous range
//The number of elements copied is the size of the range
std::vector<jint> vec(10);
java_array_get_region(env, intArray, 5, vec);
java_array_set_region(env, intArray, 5, vec);
```
Unlike `java_array_access`, these functions do not require any `commit()` call. The Java array is updated immediately.
