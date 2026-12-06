SimpleJNI supports passing data between Java and C++ via `java.nio` direct buffers. 

It declares a `jByteBuffer` type to represent `java.nio.ByteBuffer`. When given a direct `jByteBuffer` (one created with `ByteBuffer.allocateDirect`) in a native method, you can access its contents as an STL-compatible array of type T via the `java_direct_buffer<T>` template. 

The template parameter T can be as simple as `uint8_t` to access individual bytes or be some other type, depending on what kind of data you store in the buffer. 
Here is an example of accessing individual bytes:

```cpp
void JNICALL someNativeMethod(JNIEnv * env, jByteBuffer buffer)
{
    java_direct_buffer<uint8_t> cpp_buffer(env, buffer);

    jlong size = cpp_buffer.size();
    uint8_t x = cpp_buffer[3];
    cpp_buffer[3] = 7;

    for(uint8_t val: cpp_buffer)
    {
        std::cout << val << ' '; 
    }

    uint8_t * data = cpp_buffer.data();
}
```
The interface of `java_direct_buffer` closely mimics `std::span` and it can be used in exactly the same way.

> [!NOTE]
> `java_direct_buffer` always covers the whole capacity of the buffer and ignores its `position()` and `limit()`. If `T` is larger than a byte, the size is the capacity divided by `sizeof(T)`, rounded down. In this case the Java side must also write the data in the native byte order (the default for `ByteBuffer` is big-endian, call `order(ByteOrder.nativeOrder())` to change it) and the buffer memory must be suitably aligned for `T`.

You can also create direct buffers on the C++ side from any contiguous piece of memory. Keep in mind that once you have given the buffer to Java you must ensure that memory remains valid as long as Java can access it. Unfortunately, Java and JNI provide no built-in way to know when the direct buffer is finalized, so if you allocate dynamic memory to share with Java you will need to coordinate its lifetime tracking with the Java side on your own. Alternatively, if the buffer size is known in advance and not huge, you can simply use a static buffer.

To create a `java_direct_buffer` that refers to a C++ memory area, you simply construct it with a pointer and a size:

```cpp
static uint8_t bytes[] = { 1, 2 }; 
java_direct_buffer<uint8_t> cpp_buffer(bytes, size_to_java_long(std::size(bytes)));
```
For an explanation of the `size_to_java_long` call, see [[Sizes]].

You can access such a buffer as above, populating it or modifying its content.

To create a `jByteBuffer` object from it, invoke the `to_java` method. 

```cpp
JNIEnv * env = ...;
local_java_ref<jByteBuffer> buffer = cpp_buffer.to_java(env);
```
The resultant `jByteBuffer` can then be passed to Java.
