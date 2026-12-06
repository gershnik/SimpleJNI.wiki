JNI can operate in 2 modes:
* Native code loaded from Java
* Java VM loaded from native code

The first scenario is by far the most common, but SimpleJNI can work in either. In both cases, SimpleJNI needs to be properly initialized. Doing so is easy, but it is important to get it right, especially the error handling part. If you haven't already done so, please read the [[Error Handling]] section that explains how SimpleJNI reports errors in general.

In either scenario, SimpleJNI initialization consists of two parts:
1. Initialize the underlying SimpleJNI machinery 
2. Initialize any SimpleJNI global data, most notably `java_class_table` (see [[Representing Java Classes]])

The two parts differ in how you can react to any exceptions. If there is any exception thrown at stage 1, you cannot use SimpleJNI to handle it. After all, it hasn't been successfully initialized yet. At stage 2, you can use the same error handling facilities as you do elsewhere. SimpleJNI itself is available. 

The stage 1 initialization consists of at least the following calls:
```cpp
JavaVM * vm = ...;

//Initialize jni_provider. 
jni_provider::init(vm);
//Now we can get JNIEnv anywhere
JNIEnv * env = jni_provider::get_jni();
//Initialize core Java support
java_runtime::init(env);
```

The stage 2 initialization usually consists of initializing `java_class_table` as described in [[Representing Java Classes]].

### Native code loaded from Java
When a JNI shared library is loaded, JNI calls the exported `JNI_OnLoad` function, where your code can initialize itself. SimpleJNI is best initialized there too. Note that `JNI_OnLoad` can fail, including failing with a Java exception, which will be reported to Java code attempting to load your library. The general structure of `JNI_OnLoad` should be along these lines:

```cpp

typedef java_class_table<...> java_classes;

JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM *vm, void *reserved)
{
    try
    {
        jni_provider::init(vm);
        JNIEnv * env = jni_provider::get_jni();
        java_runtime::init(env);
        
        try
        {
            //Let's load everything we need
            java_classes::init(env);
            return JNI_VERSION_1_6;
        }
        catch(std::exception & ex)
        {
            //Translate any exception
            //This will use built-in translation. This is fine for simple cases
            //but for more complicated scenarios you might want to write your
            //own translation logic
            java_exception::translate(env, ex);
        }
    }
    catch(std::exception & ex)
    {
    	//If we are here there is no way to communicate with
    	//Java - something really bad happened.
    	//Let's just log and report failure
        __android_log_print(ANDROID_LOG_ERROR, "mystuff", "%s\n", ex.what());
    }
    return 0;
}
```
The example above uses Android's `__android_log_print` for failure logging. Substitute as needed for your environment.

### Java VM loaded from native code

When you load the Java VM from native code yourself, the flow is similar to the one above. Loading it will produce a `JavaVM *` that you can use as above. The only difference is that there is no Java code above to report the exception to, so you are probably better off doing uniform error handling.

```cpp
JavaVM * vm = ...;
try
{
    jni_provider::init(vm);
    JNIEnv * env = jni_provider::get_jni();
    java_runtime::init(env);
        
    //Let's load everything we need
    java_classes::init(env);
}
catch(std::exception & ex)
{
    //alternatively let the exception terminate the process
    fprintf(stderr, "%s\n", ex.what());
    abort();
}
```

### Unloading
In real life you will rarely, if ever, need this section. Once a JNI library is loaded, it almost always stays loaded until the process exits. Android never unloads native libraries. A desktop JVM unloads a library only when the class loader that loaded it is garbage-collected, which never happens for libraries loaded by normal application code. Similarly, few programs that load the Java VM themselves ever destroy it before exiting.

If your library *can* be unloaded, or you destroy the Java VM yourself, you can release the global data SimpleJNI holds. Do it in reverse order of initialization:
```cpp
JNIEXPORT void JNICALL JNI_OnUnload(JavaVM *vm, void *reserved)
{
    java_classes::term();
    java_runtime::term();
}
```
When you load the Java VM from native code, make the same calls before destroying the VM with `DestroyJavaVM`. After these calls you must not use SimpleJNI anymore.

If unloading is a possibility, also make sure that no Java references (`global_java_ref`, `weak_java_ref` or any objects containing them) are kept in global or static variables, or in any other objects whose destructors can run after `JNI_OnUnload`. Such destructors run when the library is removed from memory, after `JNI_OnUnload` has returned, and releasing a Java reference at that point is undefined behavior. Release them explicitly in `JNI_OnUnload` instead.
