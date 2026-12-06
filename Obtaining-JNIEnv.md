Every operation in JNI requires a `JNIEnv` object. Most of the time this is not a problem: `JNIEnv *` is passed to any native method and can be propagated from there. On occasion, however, you might not have it handy. Some common situations include writing destructors, which cannot have parameters (you can work around it by storing `JNIEnv *` in the class, but that introduces its own problems since `JNIEnv` is thread-specific), operating on a non-Java thread, and being called from portable code that has no notion of `JNIEnv`. Raw JNI provides various methods to obtain `JNIEnv`, which are somewhat cumbersome to use.
With SimpleJNI you can always get the current `JNIEnv *` by calling:
```cpp
JNIEnv * env = jni_provider::get_jni();
```
It operates as follows:
* If the thread already has a `JNIEnv` attached, it will be returned. 
* Otherwise the thread is attached to Java *as a daemon* and the resulting `JNIEnv *` is returned.  
    
Why attach as a daemon? The expectation is that, if you call this method to obtain `JNIEnv` from a non-Java thread, it is likely a background helper that should not prevent JVM shutdown. 
    
If you *do* want to manually add a non-daemon native thread to Java, you should do so explicitly, not as a side effect of obtaining `JNIEnv`.
    
Note that **the thread will be automatically detached on its exit if it was attached by SimpleJNI**. You do not need to add any special handling of your own to do so. Do not detach such a thread yourself: SimpleJNI will detach it again on exit, which is likely undefined behavior.

If you attach a thread to Java yourself (for example, as a non-daemon thread), `get_jni()` will return its existing `JNIEnv *` and SimpleJNI will not detach it on exit - this remains your responsibility. However, note that the `JNIEnv *` is cached on the first call to `get_jni()` on that thread. Once you detach the thread, do not use SimpleJNI on it anymore, even if you attach it again. The cached `JNIEnv *` is no longer valid. 