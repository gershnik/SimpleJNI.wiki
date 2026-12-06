Unless you are doing something very simple with your JNI code, you will need to call Java methods and access Java fields from C++. SimpleJNI wraps raw JNI's `jmethodID` and `jfieldID` and the horrible API that uses them, in clean, type-safe wrappers. These are called method and field objects. There are slightly different types for instance methods, static methods and constructors. Similarly, there are different types for instance and static fields. You declare them using variadic templates as follows:

```cpp
java_method<ReturnType, TypeOfThis, /**param types if any**/>
java_static_method<ReturnType, TypeOfClass, /**param types if any**/>
java_constructor<ReturnType, /**param types if any**/>
java_field<FieldType, TypeOfThis>
java_static_field<FieldType, TypeOfClass>
```
where `TypeOfThis`/`TypeOfClass` are the types of the class exposing the method or field. For a Java constructor, `ReturnType` is `TypeOfThis`, so it needs to be specified only once.

Java constructors in SimpleJNI combine the functionality of JNI's NewObject and constructor invocation. These are always used together and there is no reason to introduce potential errors by requiring two distinct calls. 


For example, consider the methods and fields of the following Java class: 
```java
class Something
{
    Something(String arg1, long arg2);
    boolean someMethod(String arg1, long arg2);
    static boolean someStaticMethod(String arg1, long arg2);

    long m_longField;
    static long s_longField;
}
```
These can be accessed in the following way:
```cpp
JNIEnv * env = ...;
//An instance of the class object for the Something class. See note 1 below
java_class<jSomething> cls = ...;

//Declare and initialize method and field objects. See notes 2 and 3
java_constructor<jSomething, jstring, jlong> ctor(env, cls);
java_method<jboolean, jSomething, jstring, jlong> someMethod(env, cls, "someMethod"); 
java_static_method<jboolean, jSomething, jstring, jlong> someStaticMethod(env, cls, "someStaticMethod");
java_field<jlong, jSomething> longField(env, cls, "m_longField");
java_static_field<jlong, jSomething> staticLongField(env, cls, "s_longField");

jstring str = ...;

//Now let's call methods and access fields. See note 4

auto obj = ctor(env, cls, str, 42); //See note 5
jboolean res = someMethod(env, obj, str, 7);
res = someStaticMethod(env, cls, str, 7);
//non-virtual call. Need to specify the class here
res = someMethod.call_non_virtual(env, obj, cls, str, 7); 

jlong val = longField.get(env, obj);
longField.set(env, obj, val + 1);

val = staticLongField.get(env, cls);
staticLongField.set(env, cls, val + 1);

```
Notes:

1. `java_class<jSomething>` represents a Java class object. It is required for initialization of any method or field object. See [[Representing Java Classes]] for more details.
2. If you have made a mistake in the method type declaration (say, it really returns a `jint` rather than `jboolean`) or mistyped the method name, the constructor of the method/field object will fail with an exception at runtime.
3. For all methods and fields except Java constructors, the last argument in their constructor calls above is the simple Java name of the method/field. You don't need to know anything about `(Ljava/lang/String;J)Z` or whatever the magic incantation is in this case. There is no need to pass any name to the `java_constructor`'s constructor. The name of the Java constructor method is predefined and fixed, so you don't need to know it or care.
4. If you make a mistake and try to pass the wrong arguments to method calls, they simply won't compile. Your IDE will also likely be able to auto-complete the calls for you.
5. The return type of any SimpleJNI method that returns Java objects (like the constructor above) is a smart reference. See [[Smart References]] for more details.
6. If a call results in a Java exception, SimpleJNI clears it and throws it as a C++ `java_exception`. You don't need to call `ExceptionCheck` yourself after each call. See [[Error Handling]] for details, including what to do with exceptions in your native methods.

#### Create method and field objects once

Constructing a method or field object looks up the method or field by name and signature, which is relatively expensive. Calling it afterwards is cheap. The example above creates everything in one place for brevity, but in real code you should create these objects once and reuse them. The recommended way is to make them members of your class objects and initialize them at load time, as described in [[Representing Java Classes]].

#### Passing arguments

Object parameters, including the target object for instance methods and fields, accept raw pointers like `jstring` as well as any smart reference to a compatible type, such as `local_java_ref<jstring>` or `global_java_ref<jstring>`. There is no need to call `c_ptr()`. You can also pass a derived type where a base type is expected, for example a `jstring` where the method takes a `jobject`. See [[Smart References]] for more details on conversions.

#### Overloaded methods

Java allows several methods with the same name and different parameters. Since the signature of a method object comes from its template arguments, you simply declare one object per overload you need:

```cpp
java_method<void, jSomething, jstring> printString(env, cls, "print");
java_method<void, jSomething, jlong>   printLong(env, cls, "print");
```

The same applies to overloaded constructors.

#### Inherited methods and fields

JNI looks up instance methods and fields in superclasses as well. So you can access a member that `Something` inherits from its base class through `java_class<jSomething>` and declare it with `jSomething` as `TypeOfThis`. Alternatively, declare it once on the base class using the base class's `java_class`. Since references to derived types convert to references to base types, the same object will then work for all subclasses.

#### Types allowed in method/field declarations

You can only use "JNI compatible" types in declarations of methods and fields. Those are primitive types like `jint` or `jlong`, object types like `jobject` or the `jSomething` you declared, or `jXXXArray` types. Now, things like `jint` are actually typedefs, and, on your particular platform, `jint` might be the same as `int`. You might get away with just typing `int` and things will work just fine. However, this will easily break with other types. For example, `jlong` is very likely not the same as `long` and `jboolean` almost certainly not the same as `bool` (see [[Booleans]]). Plus, one day you might want to port your code to another platform, and you will discover that even `jint` is not the same as `int` there.  
It is best to get into the habit of always using j-prefixed types in all JNI declarations, whether of Java entities you access or native Java methods you implement. 

#### Generating declarations

Writing method and field declarations by hand for every Java class you use is tedious and error-prone. SimpleJNI's [[JniGen Code Generator]] can generate them for you from annotations on your Java classes. See [[Integrating JniGen]] for how to set it up.

