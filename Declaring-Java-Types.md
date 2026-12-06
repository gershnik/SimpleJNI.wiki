Raw JNI provides very little in the way of type safety. There are `jobject`, `jstring` and a few other predefined types, but most of the time you are on your own. Pretty much everything is `jobject`, and if you mix up OneJavaType with AnotherJavaType because of that - prepare to deal with a runtime crash.

SimpleJNI rectifies this by requiring you to declare all Java types being used, either in JNI methods you implement or in Java methods/fields you access. Fortunately, this is a very simple process. 
You declare a non-array Java type like this:

```cpp
DEFINE_JAVA_TYPE(jSomething,       "com.mystuff.Something");
```
The first argument is the name of the C++ pointer type to declare that will represent the Java class. The second is the fully qualified name of the Java class. How to name the C++ type is up to you. In this guide we will follow the `jJavaSimpleName` convention. Note that `jSomething` is a *pointer* type, just like `jobject` is. 
The declaration above must be put in the *global namespace*, and the C++ type it describes is declared in the global namespace. In the future we might expose a way to declare it in a namespace of your choosing. 

### Nested classes
The fully qualified name of a nested Java class is simply `com.mystuff.Something$Nested`. That is, use the $ sign to separate nested types from their owners.

### Arrays
Arrays are first-class objects in Java, so to use arrays you also need to declare a C++ representation. Don't forget to declare the element type first if you haven't done so!
```cpp
DEFINE_JAVA_TYPE(jSomething,       "com.mystuff.Something");
DEFINE_ARRAY_JAVA_TYPE(jSomething); //Declares jSomethingArray 
```
The second line in the code above declares a jSomething**Array** type. The `Array` suffix mimics JNI's built-in `jintArray` etc. and currently cannot be changed.

### Conversions
Java knows that a `HashMap` instance can be cast to `Map`, but if we simply declare
```cpp
DEFINE_JAVA_TYPE(jHashMap,    "java.util.HashMap");
DEFINE_JAVA_TYPE(jMap,        "java.util.Map"); 
```
the C++ side has no idea that a `jHashMap` can be converted to `jMap`. All such types automatically convert to `jobject` (the pointed-to type inherits from the pointed-to type of `jobject`). However, due to the way JNI works, it is impossible to use inheritance to do the same for arbitrary types. Instead, you explicitly tell SimpleJNI that two Java types are convertible: 
```cpp
DEFINE_JAVA_CONVERSION(jHashMap, jMap);
```
The order of arguments isn't important. It enables conversion both ways, either explicitly using the `jstatic_cast` function (note the j!) or automatically for smart pointers.
```cpp
jMap jm = ...;
jHashMap jhm = jstatic_cast<jHashMap>(jm);

local_java_ref<jMap> lrm = ...;
local_java_ref<jHashMap> lrhm = lrm; //succeeds with no casts
```
The syntax of `jstatic_cast` is, of course, meant to closely resemble that of `static_cast`. In practice, you will find that most of the time you will work with smart pointers, so manual casts are unnecessary.
