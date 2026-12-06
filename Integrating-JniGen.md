On the most basic level, to use JniGen you need to:
1. Configure its annotation processor to run. This can happen either during Java or Kotlin compilation or separately, but it must happen before C++ compilation
2. Use its annotations in your Java code
3. Include the generated headers in your C++ code

## Maven packages

* **Repository**: Maven Central
* **Group Id**: `io.github.gershnik`
* **Version**:  corresponds to [Releases](https://github.com/gershnik/SimpleJNI/releases) on GitHub
* **Annotations Artifact Id**: `smjni-jnigen-annotations`
* **Java/KAPT Annotation processor Artifact Id**: `smjni-jnigen-processor`
* **KSP Annotation processor Artifact Id**: `smjni-jnigen-kprocessor`

## Configuring the annotation processor 

The instructions below are for Gradle. If you use something else to build your Java code, you will need to figure out the equivalent steps.

### Android: pure Java codebase 

<details>

<summary>Code (Groovy)</summary>

 \
For a complete example, see [build.gradle](https://github.com/gershnik/SimpleJNI/blob/master/samples/android/java/app/build.gradle) in `samples/android/java`


```groovy

repositories {
    google()
    mavenCentral()
}

dependencies {
    //JNI annotations
    compileOnly("io.github.gershnik:smjni-jnigen-annotations:3.16")
    //JNI code generator
    annotationProcessor("io.github.gershnik:smjni-jnigen-processor:3.16")
}

//JniGen settings
def jniGenProps = new Object() {
    //Where to put the generated files
    //Make sure there is nothing else in that folder (it shouldn't even exist). 
    //This will allow removal of stale files
    def generatedPath = file("src/main/cpp/generated").absolutePath

    //Name of the file listing all other generated files 
    def outputListName = "outputs.txt"

    //Additional classes to expose
    def additionalClasses = ["java.lang.Byte"]
}

android {

    //Pass options for JniGen
    javaCompileOptions {
        annotationProcessorOptions {
            arguments = [
                    "smjni.jnigen.dest.path"       : file(jniGenProps.generatedPath).path,
                    "smjni.jnigen.own.dest.path"   : "true",
                    "smjni.jnigen.output.list.name": jniGenProps.outputListName,
                    "smjni.jnigen.expose.extra"    : jniGenProps.additionalClasses.join(";").toString()
            ]
        }
    }
}

//The following makes Gradle rebuild Java compilation (and so run the annotation processor)
//when any of the generated files are missing

//Use this for AGP < 9
//Use libraryVariants if you are building a library
android.applicationVariants.all { variant ->

    variant.javaCompileProvider.get().outputs.upToDateWhen {

        def jniGenOutputList = file("${jniGenProps.generatedPath}/${jniGenProps.outputListName}")

        if (!jniGenOutputList.exists()) {
            return false
        }

        for(line in jniGenOutputList) {
            if (!file("${jniGenProps.generatedPath}/$line").exists()) {
                return false
            }
        }
        return true
    }
}

//Use this for AGP >= 9
androidComponents {
    onVariants(selector().all()) { variant ->
        def variantName = variant.name[0].toUpperCase() + variant.name[1..-1]
        tasks.matching { it.name == "compile${variantName}JavaWithJavac" }.configureEach {
            outputs.upToDateWhen {

                def jniGenOutputList = file("${jniGenProps.generatedPath}/${jniGenProps.outputListName}")

                if (!jniGenOutputList.exists()) {
                    return false
                }

                for (line in jniGenOutputList) {
                    if (!file("${jniGenProps.generatedPath}/$line").exists()) {
                        return false
                    }
                }
                return true
            }
        }
    }
}


//Clean generated headers on project clean
task cleanJNIHeaders(type: Delete) {
    delete file("${jniGenProps.generatedPath}")
}
clean.dependsOn cleanJNIHeaders

//Make Java compilation (and JniGen code generation) run before the CMake build
tasks.whenTaskAdded { theTask ->
    def match = theTask.name =~ ~/^(?:build|configure)CMake(.*)$/
    if (match) {
        def config
        switch(match.group(1)) {
            case "RelWithDebInfo": config = "Release"; break
            default: config = match.group(1); break
        }
        theTask.dependsOn "compile${config}JavaWithJavac"
    }
}

```

</details>

### Android: Kotlin + Java codebase with KAPT annotation processing 

<details>

<summary>Code (Groovy)</summary>

 \
For a complete example, see [build.gradle](https://github.com/gershnik/SimpleJNI/blob/master/samples/android/kotlin-kapt/app/build.gradle) in `samples/android/kotlin-kapt`

```groovy

repositories {
    google()
    mavenCentral()
}

dependencies {
    //JNI annotations
    compileOnly("io.github.gershnik:smjni-jnigen-annotations:3.16")
    //JNI code generator
    kapt("io.github.gershnik:smjni-jnigen-processor:3.16")
}

//JniGen settings
def jniGenProps = new Object() {
    //Where to put the generated files
    //Make sure there is nothing else in that folder (it shouldn't even exist). 
    //This will allow removal of stale files
    def generatedPath = file("src/main/cpp/generated").absolutePath

    //Name of the file listing all other generated files 
    def outputListName = "outputs.txt"

    //Additional classes to expose
    def additionalClasses = ["java.lang.Byte"]
}

//Pass options for JniGen via KAPT
kapt {
    useBuildCache = false
    arguments {
        arg("smjni.jnigen.dest.path", jniGenProps.generatedPath)
        arg("smjni.jnigen.own.dest.path", "true")
        arg("smjni.jnigen.output.list.name", jniGenProps.outputListName)
        arg("smjni.jnigen.expose.extra", jniGenProps.additionalClasses.join(";").toString())
    }
}

//This makes Gradle rebuild Kotlin compilation (and so run the annotation processor)
//when any of the generated files are missing
//Note: use org.jetbrains.kotlin.gradle.tasks.KotlinCompile instead of 
//      org.jetbrains.kotlin.gradle.internal.KaptWithoutKotlincTask for older
//      versions of kotlin-gradle-plugin 
tasks.withType(org.jetbrains.kotlin.gradle.internal.KaptWithoutKotlincTask).configureEach {
    outputs.upToDateWhen {

        def jniGenOutputList = file("${jniGenProps.generatedPath}/${jniGenProps.outputListName}")

        if (!jniGenOutputList.exists()) {
            return false
        }

        for(line in jniGenOutputList) {
            if (!file("${jniGenProps.generatedPath}/$line").exists()) {
                return false
            }
        }
        return true
    }
}

//Clean generated headers on project clean
task cleanJNIHeaders(type: Delete) {
    delete file("${jniGenProps.generatedPath}")
}
clean.dependsOn cleanJNIHeaders

//Make KAPT (and so JniGen code generation) run before the CMake build
tasks.whenTaskAdded { theTask ->
    def match = theTask.name =~ ~/^(?:build|configure)CMake(.*)$/
    if (match) {
        def config
        switch(match.group(1)) {
            case "RelWithDebInfo": config = "Release"; break
            default: config = match.group(1); break
        }
        theTask.dependsOn "kapt${config}Kotlin"
    }
}

```

</details>

### Android: Kotlin + Java codebase with KSP annotation processing 

<details>

<summary>Code (Groovy)</summary>

 \
For a complete example, see [build.gradle](https://github.com/gershnik/SimpleJNI/blob/master/samples/android/kotlin-ksp/app/build.gradle) in `samples/android/kotlin-ksp`

```groovy

repositories {
    google()
    mavenCentral()
}

dependencies {
    //JNI annotations
    compileOnly("io.github.gershnik:smjni-jnigen-annotations:3.16")
    //JNI code generator
    ksp("io.github.gershnik:smjni-jnigen-kprocessor:3.16")
}

//JniGen settings
def jniGenProps = new Object() {
    //Where to put the generated files
    //Make sure there is nothing else in that folder (it shouldn't even exist). 
    //This will allow removal of stale files
    def generatedPath = file("src/main/cpp/generated").absolutePath

    //Name of the file listing all other generated files 
    def outputListName = "outputs.txt"

    //Additional classes to expose
    def additionalClasses = ["java.lang.Byte"]
}

//Pass options for JniGen via KSP
ksp {
    arg("smjni.jnigen.dest.path", jniGenProps.generatedPath)
    arg("smjni.jnigen.own.dest.path", "true")
    arg("smjni.jnigen.output.list.name", jniGenProps.outputListName)
    arg("smjni.jnigen.expose.extra", jniGenProps.additionalClasses.join(";").toString())
}

//This makes Gradle rebuild Kotlin compilation (and so run the annotation processor)
//when any of the generated files are missing
//Note: use 
//      org.jetbrains.kotlin.gradle.tasks.KotlinCompile or
//      com.google.devtools.ksp.gradle.KspTaskJvm instead of 
//      com.google.devtools.ksp.gradle.KspAATask
//      for older versions of KSP
tasks.withType(com.google.devtools.ksp.gradle.KspAATask).configureEach {
    outputs.upToDateWhen {

        def jniGenOutputList = file("${jniGenProps.generatedPath}/${jniGenProps.outputListName}")

        if (!jniGenOutputList.exists()) {
            return false
        }

        for(line in jniGenOutputList) {
            if (!file("${jniGenProps.generatedPath}/$line").exists()) {
                return false
            }
        }
        return true
    }
}

//Clean generated headers on project clean
task cleanJNIHeaders(type: Delete) {
    delete file("${jniGenProps.generatedPath}")
}
clean.dependsOn cleanJNIHeaders

//Make KSP (and so JniGen code generation) run before the CMake build
tasks.whenTaskAdded { theTask ->
    def match = theTask.name =~ ~/^(?:build|configure)CMake(.*)$/
    if (match) {
        def config
        switch(match.group(1)) {
            case "RelWithDebInfo": config = "Release"; break
            default: config = match.group(1); break
        }
        theTask.dependsOn "ksp${config}Kotlin"
    }
}


```
</details>

<details>

<summary>Code (Kotlin)</summary>

 \
For a complete example, see [build.gradle.kts](https://github.com/gershnik/SimpleJNI/blob/master/samples/android/kotlin-ksp-kts/app/build.gradle.kts) in `samples/android/kotlin-ksp-kts`


```kotlin
repositories {
    google()
    mavenCentral()
}

dependencies {
    //JNI annotations
    compileOnly("io.github.gershnik:smjni-jnigen-annotations:3.16")
    //JNI code generator
    ksp("io.github.gershnik:smjni-jnigen-kprocessor:3.16")
}

//JniGen settings
private val jniGenProps = object {
    //Where to put the generated files
    //Make sure there is nothing else in that folder (it shouldn't even exist). 
    //This will allow removal of stale files
    val generatedPath: String = file("src/main/cpp/generated").absolutePath

    //Name of the file listing all other generated files
    val outputListName = "outputs.txt"

    //Additional classes to expose
    val additionalClasses = listOf("java.lang.Byte")
}


//Pass options for JniGen via KSP
ksp {
    arg("smjni.jnigen.dest.path", jniGenProps.generatedPath)
    arg("smjni.jnigen.own.dest.path", "true")
    arg("smjni.jnigen.output.list.name", jniGenProps.outputListName)
    arg("smjni.jnigen.expose.extra", jniGenProps.additionalClasses.joinToString(";"))
}

//This makes Gradle rebuild Kotlin compilation (and so run the annotation processor)
//when any of the generated files are missing
//Note: use 
//      org.jetbrains.kotlin.gradle.tasks.KotlinCompile or
//      com.google.devtools.ksp.gradle.KspTaskJvm instead of 
//      com.google.devtools.ksp.gradle.KspAATask
//      for older versions of KSP
tasks.withType<com.google.devtools.ksp.gradle.KspAATask>().configureEach {
    outputs.upToDateWhen utd@{

        val jniGenOutputList = file("${jniGenProps.generatedPath}/${jniGenProps.outputListName}")

        if (!jniGenOutputList.exists()) {
            return@utd false
        }

        for(line in jniGenOutputList.readLines()) {
            if (!file("${jniGenProps.generatedPath}/$line").exists()) {
                return@utd false
            }
        }

        return@utd true
    }
}


//Clean generated headers on project clean
tasks.register<Delete>("cleanJNIHeaders") {
    delete(file(jniGenProps.generatedPath))
}
tasks.named("clean") {
    dependsOn("cleanJNIHeaders")
}

//Make KSP (and so JniGen code generation) run before the CMake build
tasks.whenTaskAdded {
    val match = Regex("""^(?:build|configure)CMake([^\[]*).*$""").matchEntire(name)
    if (match != null) {
        val config = when(match.groupValues[1]) {
            "RelWithDebInfo" -> "Release"
            else -> match.groupValues[1]
        }
        dependsOn("ksp${config}Kotlin")
    }
}

```

</details>
