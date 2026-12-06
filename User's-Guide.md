This user's guide is a work in progress. It assumes knowledge of "raw" JNI. If you are unfamiliar with how JNI works at all, consider reading one of the manuals found online first.
This guide is intended to be read in order, at least the first time. Subsequent pages build on the material in previous ones.

## Basics

To use this library, include `<smjni/smjni.h>`. All non-macro library types and functions are in namespace `smjni`.

Unless otherwise specified:

```cpp

#include <smjni/smjni.h>

using namespace smjni;
```

is assumed for all sample code in this guide.

## Topics

**[[Declaring Java Types]]**  
**[[Accessing Methods and Fields]]**  
**[[Representing Java Classes]]**  
**[[Implementing Native Methods]]**  
**[[Smart References]]**  
**[[Error Handling]]**  
**[[Obtaining JNIEnv]]**  
**[[Initialization]]**  
**[[Strings]]**  
**[[Arrays]]**  
**[[Direct Buffers]]**  
**[[Booleans]]**  
**[[Sizes]]**  
