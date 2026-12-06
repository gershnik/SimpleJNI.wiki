Java and C++ differ in how they represent the notion of size. 

Java generally uses **signed** quantities for it: `jint` (32-bit) or `jlong` (64-bit). 

Standard C++ uses **unsigned** `size_t` (32-bit on 32-bit OSes, 64-bit on 64-bit ones). 

For normal sizes that your code is likely to deal with most of the time, the difference is academic. Both sides can represent such sizes easily. The problem arises in two cases or a combination of them:

1. When Java uses a negative size value to represent something. An error perhaps or "not found" or some such.
2. When you need to deal with data having a size that exceeds the maximum positive value of the signed Java type but still fits into the C++ one. 

If you simply pass `jint` or `jlong` where `size_t` is needed and vice versa, both issues can create unpleasant bugs that are often not easily found in normal unit testing or debugging. If you are lucky, the invalid value will immediately result in an exception on the other side and will be fast to diagnose and fix. If you aren't, the invalid value will chug along in the code for a long while creating a buffer overflow much later in unrelated code.

The good thing about this situation is that C++ compilers will generally warn when you have such implicit conversions. The bad thing is that the first instinct of most C++ programmers is to shut the warning up by adding an explicit cast. This makes the code compile and pass the tests but does nothing to address the underlying issue.

SimpleJNI cannot solve the root cause of the issue, but it enables you to at least **fail fast** - crash immediately right where the problem occurs. To this end, it provides three functions:

```cpp
jsize size_to_java(size_t size);
jlong size_to_java_long(size_t size);
// T can be any signed integral type
size_t java_size_to_cpp(T size);
```

These should be used instead of a cast to "silence compiler warnings".
For example:

```cpp
std::vector<jint> values = ...;
//Instead of jsize(values.size())
auto array = java_array_create<jint>(env, size_to_java(values.size()));

std::vector<uint8_t> bytes = ...;
//Instead of jlong(bytes.size())
java_direct_buffer<uint8_t> buffer(bytes.data(), size_to_java_long(bytes.size()));

jint indexToStart = ...; //for example, an argument of a native method
std::string str = ...;
//Instead of size_t(indexToStart)
std::string tail = str.substr(java_size_to_cpp(indexToStart));
```

Unlike a cast, these conversion functions call `std::terminate` if the input value cannot be properly converted to the output type. 
Crashing isn't ideal but it is better than introducing a buffer overflow or corrupting the user's data.

