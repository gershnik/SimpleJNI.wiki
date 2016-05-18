Unless you are doing something very simple with your JNI code you will need to call Java methods and access Java fields from C++. SmJNI wraps raw JNI's jmethodID and jfieldID and the horrible API that uses them in clean type-safe wrappers. These are called method and field objects. There are slightly different types for instance methods, static methods and constructors. Similarly there are different type for instance and static fields. All of these are described below

#### Instance methods
You declare instance methods like this
```
java_method<ReturnType, ThisType, {param types if any}>
```
where ThisType is the type of the object exposing the method. For example the following Java method
```java
class Something
{
    boolean someMethod(String arg1, long arg2);
}
```
Will be represented by the following C++ object
```cpp
java_method<jboolean, jSomething, jstring, jlong> someMethod;
```
The `someMethod` object needs to be initialized at some point. See [[Representing Java Classes]] for details on how to do this cleanly but if desired it can be done anywhere
```cpp
JNIEnv * env = ...;
java_class<jSomething> cls = ...;
java_method<jboolean, jSomething, jstring, jlong> someMethod(env, cls, "someMethod");
```
The last argument in the constructor call above is the simple Java name of the method. You don't need to know anything about (Ljava.lang.String;J)B or whatever the magic incantation is in this case :) 
If you have made a mistake in the method type declaration (say it really returns an `int` rather than `boolean`) or mistyped method name the constructor call will fail with an exception at runtime.

Once initialized the method object can be called 
```cpp
JNIEnv * env = ...;
jSomething obj = ...;
jstring str = ...;
jboolean res = someMethod(env, obj, str, 7);
```
If you make a mistake and try to pass wrong arguments or wrong number of arguments the call simply won't compile. Your IDE will also likely be able to auto-complete the call for you.

---
**Sidebar:** types allowed in method/field declarations

You can only use "JNI compatible" types in declarations of methods and fields. Those are primitive types like `jint` or `jlong`, object types like `jobject` or `jSomething` you declared or jxXXArray types. Now, things like `jint` are actually typedefs which on your particular platform might be the same as `int`. You might get away with just typing `int` and things will work just fine. However, this will easily break with other types. For example `jlong` will very likely be not the same as `long` and `jboolean` almost certainly not the same as `bool`. Plus one day you might want to port your code to another platform and you will discover that there even `jint` is not the same as `int`.  
It is best to get into a habit of always using j-prefixed types in all JNI declarations, whether of Java entities you access or native Java methods you implement. 

---

#### Static methods
Static methods are very similar to instance methods except they don't have `ThisType` for obvious reasons. You declare them like this
```
java_static_method<ReturnType, {param types if any}>
```
For example:
```java
class Something
{
    static boolean someStaticMethod(String arg1, long arg2);
}
```
```cpp
JNIEnv * env = ...;
java_class<jSomething> cls = ...;
java_static_method<jboolean, jstring, jlong> someStaticMethod(env, cls, "someStaticMethod");
jstring str = ...;
jboolean res = someStaticMethod(env, str, 7);
```
Note that once initialized you no longer need to pass class object every time you invoke the static method. 

#### Constructors
Java constructors are somewhat different again. Their `ThisType` is the same as their `ReturnType`. You declare them like this
```
java_constructor<ReturnType, {param types if any}>
```
For example:
```java
class Something
{
    Something(String arg1, long arg2);
}
```
```cpp
JNIEnv * env = ...;
java_class<jSomething> cls = ...;
java_constructor<jSomething, jstring, jlong> ctor(env, cls);
jstring str = ...;
auto obj = ctor(env, str, 7);
```

Note that there is no need to pass any name to the `java_constructor`'s constructor. The name of the Java constructor method is pre-defined and fixed so you don't need to know it or care. Also note that just like with static methods there is no need to pass class object to constructor invocation.

 
