You control JniGen output via two annotations: `@ExposeToNative` tells it which classes to process, while `@CalledByNative` controls which class members to expose.

## @ExposeToNative

This annotation should be placed on the classes that you need to make accessible from native code.
When this annotation is placed on the class (let's call it `SomeClass`), the following things will happen:
- A Java type (by default named `jSomeClass`) will be declared via `DEFINE_JAVA_TYPE()`
  - If the class is derived from any other `@ExposeToNative` class, these relations will also be declared via `DEFINE_JAVA_BASE_DERIVED()`
  - If the class is used in an array `SomeClass[]` in any exposed method or field, the array type (by default named `jSomeClassArray`) will be declared via `DEFINE_ARRAY_JAVA_TYPE()`

  To put it simply, the annotation processor will do the 'right thing'. All the necessary object types will be declared for you without you having to worry about it. All these declarations for all types will be put in a single header (by default named `type_mapping.h`). You can customize the header name via annotation processor options.

- If the class has any `native` methods or any members annotated with `@CalledByNative` then the processor will also generate a *class type* derived from `java_runtime::simple_java_class`. 
  - The native methods will be declared as static methods of this class for you to implement. Thus, if you forget to implement them or their signature changes on the Java side, you will get a compile/link time error. 
  - The members annotated with `@CalledByNative` will produce member functions with appropriate signatures as described below.

  Again, the annotation processor will do the 'right thing', generating all the boilerplate code for you. The class declaration will be put into a separate header file (named `SomeClass_class.h` by default).

  **Important note**. For any element annotated with `@CalledByNative` all the types in its declaration (return type and argument types) must be either standard Java types (primitive types, `Object`, `String`, `Throwable`, `Class` and `ByteBuffer`) or themselves annotated with `@ExposeToNative`. Otherwise, you will get an error during processing. What should you do if you have a type from an external library you cannot annotate? See [[Processor Options]] page for info about how to handle this situation. 

- Finally, all the headers for class types generated above will be included from a file named `all_classes.h`. This header will also define a macro `JNIGEN_ALL_GENERATED_CLASSES` which is a comma-separated list of all the generated class names. This macro can be used as the template parameters to `java_class_table` if you use it.

If a class has `native` methods, its generated class type also has a `register_methods(JNIEnv * env)` method that registers your C++ implementations with Java (see [[Implementing Native Methods]]). If you use `java_class_table`, it calls `register_methods` for all its classes automatically when it is initialized. Otherwise, you need to call it yourself, typically in `JNI_OnLoad`. If you don't, calling these methods from Java will fail with `UnsatisfiedLinkError`.

### Customization

The `@ExposeToNative` annotation has arguments that allow customization of the names of types it generates.

The default value is used to define a 'stem' for all the generated names. For example, if you have
```java
@ExposeToNative("Foo")
class SomeClass {
...
}
```
then the instance type will become `jFoo`, the class type `Foo_class` and the class type will be put in the header named `Foo_class.h`. The default stem is simply the Java class name for top-level classes and `Outer_Inner` for inner classes. 

The `typeName` parameter can be used to specifically override the type name ignoring the stem. For example, if you have
```java
@ExposeToNative(typeName="jFoo")
class SomeClass {
...
}
```
then the instance type will become `jFoo` and the class type `SomeClass_class` in the header `SomeClass_class.h`

Similarly, the `className` parameter allows you to override only the class name.
```java
@ExposeToNative(className="Foo")
class SomeClass {
...
}
```
will produce `jSomeClass` and `Foo` in the header `SomeClass_class.h`

Finally, the `header` parameter allows you to override the name of the header file generated for the class type.
```java
@ExposeToNative(header="Foo.h")
class SomeClass {
...
}
```
will produce `jSomeClass` and `SomeClass_class` in the header `Foo.h`

## @CalledByNative

You can put this annotation on constructors, methods (static and instance) and fields (static and instance) of a class annotated with `@ExposeToNative`. When you do so, the annotated element will become a method on the class type with an appropriate signature. 
- For constructors the method name will be `ctor` (this can be changed via processor options). 
- For methods the name will be the name of the Java method. 
- For fields the name will be `get_<field name>` to get the value and (if the field is not final) `set_<field name>` to set it.

All the boilerplate code: declaring `java_method`s etc. will be hidden inside the class declaration.

### Customization

If you ever need to call an instance `@CalledByNative` method non-virtually you can set the `allowNonVirtualCall` annotation parameter to `true`. This will produce an additional templated overload of the method on the C++ side that takes an extra parameter: `java_class<T> &` that makes a non-virtual call.

## Kotlin specifics

Both the KAPT and KSP annotation processors understand Kotlin code. Since JNI deals with what Kotlin compiles to on the JVM, a few Kotlin constructs need some explanation.

### Native methods

Kotlin `external` functions are the equivalent of Java `native` methods and are handled the same way.

### Constructors

To annotate the primary constructor, you need to use the explicit `constructor` keyword:
```kotlin
@ExposeToNative
class SomeClass @CalledByNative constructor(str: String, i: Int) {
...
}
```

### Top-level functions and properties

Kotlin compiles top-level declarations into a class named after the file, such as `FileNameKt` for `FileName.kt`. To expose them, annotate the file itself:
```kotlin
@file:ExposeToNative

@CalledByNative
fun someFunction() {}

external fun someNativeFunction()
```
This produces the `jFileNameKt` type and the `FileNameKt_class` class type. All the functions in it are static.

### Objects and companion objects

In an `object` declaration, members marked with `@JvmStatic` become static. Other members are instance members of the object, and you need to pass the object instance as the `self` argument. In practice, it is usually easier to mark the functions you call from native code with `@JvmStatic`.

In a `companion object`, only functions marked with `@JvmStatic` are exposed. They become static members of the enclosing class. Other companion object functions belong to the nested `Companion` class and are ignored.

### Properties

Putting `@CalledByNative` on a property exposes its backing field, the same way as a Java field: you get `get_<name>` and, for a `var`, `set_<name>`. This works for regular properties as well as `@JvmField`, `lateinit` and `const` ones. Backing fields of companion object properties are static fields of the enclosing class.

To expose the property accessor methods instead, put the annotation on the getter or setter:
```kotlin
var someProperty: String = "abc"
    @CalledByNative get
    @CalledByNative set
```
These produce methods with the JVM names of the accessors: `getSomeProperty` and `setSomeProperty`. You can annotate both the property and its accessors if you want both.

### Extension functions

The receiver of an extension function becomes the first argument of the generated C++ method (after `self` for extension functions declared inside a class).

### Enum entries

You can annotate enum entries with `@CalledByNative` to get static `get_<NAME>` methods that return them. (This also works for Java enum constants.)

### Boxed types

On the JVM, nullable primitives such as `Int?`, and primitives used as type arguments such as `Array<Int>`, are boxed: `java.lang.Integer` and `java.lang.Integer[]`. Similarly, `Nothing` becomes `java.lang.Void`. To use these types, expose the corresponding Java classes via processor options (see [[Processor Options]]).

## Other uses for JniGen annotations

### Preventing code elimination

If you use ProGuard or the built-in Android code minifier, they will usually strip Java methods called *only* from C++ as unused. After all, these tools cannot 'see inside' C++ code. Your code, then, will mysteriously fail at runtime because classes and methods C++ expects to find are not there.
The `@ExposeToNative` and `@CalledByNative` annotations provide an easy way to avoid this. Just tell ProGuard to keep entities annotated with them. Something like:

```proguard

-keep @smjni.jnigen.ExposeToNative class *

-keepclasseswithmembers class * {
   @smjni.jnigen.CalledByNative <methods>;
}

-keepclasseswithmembers class * {
   @smjni.jnigen.CalledByNative <fields>;
}

-keepclasseswithmembers class * {
    native <methods>;
}
```

### Suppressing IDE/Lint warnings

Similarly, IDEs tend to add "this is unused" warnings on things that are only called from native code. You can usually configure these warnings to ignore elements with certain annotations and it is easy to add JniGen annotations to the list.
For IntelliJ-based IDEs, the relevant setting is under Inspections/Java/Declaration Redundancy/Unused declaration.
Under Options click on 'Entry Points', then 'Annotations' and add JniGen annotations to the list.

 