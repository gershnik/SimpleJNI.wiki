All errors in SimpleJNI are reported via exceptions. All exceptions thrown derive from `std::exception`. If an error is the result of a Java exception, it will be "wrapped" in the `java_exception` class. Note that SimpleJNI calls `JNIEnv::ExceptionClear` prior to throwing `java_exception` so you can freely use JNI calls while handling it.
In your implementations of Java native methods, as well as in `JNI_OnLoad`, you **must** handle all C++ exceptions and never let them "escape" into Java. Most Java implementations are not prepared to deal with C++ exceptions, even just letting them "fly through". 

### Using the `java_exception` class
SimpleJNI checks for Java exceptions after every JNI call it makes that can raise one. If you make raw JNI calls yourself, you can do the same with `java_exception::check`. If a Java exception is pending, `check` clears it and throws a `java_exception` that wraps it. Otherwise it does nothing.
```cpp
JNIEnv * env = ...;
env->CallVoidMethod(obj, methodId); //raw JNI call
java_exception::check(env);         //throws java_exception if the call above raised a Java exception
```
To inspect the underlying Java exception, use the `throwable()` method. It returns the raw `jthrowable` held by the `java_exception` object. For example, to handle a specific kind of Java exception in C++:
```cpp
try
{
    ...
}
catch(java_exception & ex)
{
    if (java_classes::get<ClassOfMyJavaException>().is_instance_of(env, ex.throwable()))
    {
        ...handle it...
    }
    else
    {
        throw;
    }
}
```
The `java_exception` object holds a global reference to the Java exception, so it can be safely stored, copied or rethrown on any thread.

### What to do with C++ exceptions at the Java boundary?
Assuming you cannot actually *handle* the exception, as in "deal with the error condition and retry", how *do* you handle C++ exceptions at the Java boundary? One often-used option is to log the error and report failure to Java via an error code of some sort (perhaps a `null` return). This works but is not optimal. Error codes are easy to ignore and logs might not be seen. In addition, this completely bypasses the normal exception handling infrastructure that the Java code undoubtedly already has.
A better idea is to propagate the C++ exception into Java as a Java exception and let Java code deal with it as it sees fit.
This is very easy if the C++ exception is a `java_exception`, that is, it originated as a Java exception already. Just do:
```cpp
JNIEnv * env = ...;
...
catch(java_exception & ex)
{
    ex.raise(env);
}
``` 
Then return a default value to the Java code (0 for integers, 0.0 for floats, `nullptr` for objects). Remember not to issue any JNI calls after the call to `raise`. It signals a Java exception and all subsequent JNI calls will fail.
What to do with other C++ exceptions is up to you. The simplest strategy is to report them as a `Throwable` with the message being the result of the `std::exception::what()` call. This strategy is so common that SimpleJNI includes direct support for it. Just wrap all your native method bodies in the following:
```cpp
some_type SomeNativeMethod(JNIEnv * env, ...other args...)
{
    try
    {
        ... method body ...
    }
    catch(std::exception & ex)
    {
        java_exception::translate(env, ex);
    }
    return some_type(0);
}
```
The `java_exception::translate` call will perform exactly the transformations described above: rethrow a Java exception reported via `java_exception`, and throw a `Throwable` with the message of the C++ exception for anything else.

In a more complicated code base you might want to include more sophisticated exception translation machinery. You can use `void java_exception::raise(JNIEnv * jenv, const auto_java_ref<jthrowable> & ex)` to raise any kind of `jthrowable` you create. 
One way of writing an exception translation function is as follows:
```cpp

void translate_exception(JNIEnv * env, const std::exception & ex);

some_type SomeNativeMethod(JNIEnv * env, ...other args...)
{
    try
    {
        ... method body ...
    }
    catch(std::exception & ex)
    {
        translate_exception(env, ex);
    }
    return some_type(0);
}

void translate_exception(JNIEnv * env, const std::exception & ex)
{
    try
    {
        throw;
    }
    catch(java_exception & ex)
    {
        //Rethrow any Java exception
        ex.raise(env);
    }
    catch(my_exception & ex)
    {
        //Create jMyException from my_exception data 
        local_java_ref<jMyException> exception = ...;
        java_exception::raise(env, exception.c_ptr());
    }
    catch(std::exception & ex)
    {
        //Default case: translate to throwable
        const char * message = ex.what();
        auto java_message = java_string_create(env, message);
        auto exception = java_runtime::throwable().ctor(env, java_message.c_ptr());
        java_exception::raise(env, exception.c_ptr());
    }
}

```

### Customizing SimpleJNI error handling
Errors that do not originate in Java (for example, a JNI call that fails without raising a Java exception, or failing to attach the current thread to the JVM) are reported by throwing `std::runtime_error` with a message that includes the source location. Some errors cannot be reported via exceptions at all, for example those that occur in destructors. SimpleJNI logs these to `stderr` (or to the Android log on Android).

You can replace both behaviors by calling `smjni::set_externals`:
```cpp
void set_externals(void (*thrower)(const char * file_line, const char * format, va_list args),
                   void (*logger)(const std::exception & ex, const char * format, va_list args) noexcept);
```
The `thrower` is called for every non-Java error with the source location and a `printf`-style message. It is expected to throw your own exception type. To keep the guarantee that all SimpleJNI exceptions derive from `std::exception`, make sure your type does too. If `thrower` returns instead of throwing, SimpleJNI throws `std::runtime_error` as usual.
The `logger` is called with the exception that could not be propagated and an optional `printf`-style message. The `format` argument can be `nullptr`.
Passing `nullptr` for either argument restores the default behavior. Call `set_externals` once, before any other SimpleJNI calls, for example at the start of `JNI_OnLoad`.
```cpp
[[noreturn]] void my_thrower(const char * file_line, const char * format, va_list args)
{
    char buf[1024];
    vsnprintf(buf, sizeof(buf), format, args);
    throw my_exception(buf, file_line);
}

JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM *vm, void *reserved)
{
    smjni::set_externals(my_thrower, nullptr);
    ...
}
```
