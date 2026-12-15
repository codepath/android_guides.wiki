## What is Kotlin?

[Kotlin](https://kotlinlang.org) is a language by [JetBrains](https://www.jetbrains.com), the company behind [IntelliJ IDEA](https://www.jetbrains.com/idea), which Android Studio is based on, and other developer tools. Kotlin is purposely built for large scale software projects to improve upon Java with a focus on readability, correctness, and developer productivity.

The language was created in response to limitations in Java which were hindering development of JetBrains' software products and after an evaluation of all other JVM languages proved unsuitable. Since the goal of Kotlin was for use in improving their products, it focuses very strongly on interop with Java code and the Java standard library.

## Why Kotlin?

- 100% interoperable with Java - Kotlin and Java can co-exist in one project. You can continue to use existing libraries in Java.
- Concise - Drastically reduce the amount of boilerplate code you need to write.
- Safe - Avoid entire classes of errors such as null pointer exceptions.
- It's functional - Kotlin uses many concepts from functional programming, such as lambda expressions.

Take a look at [this cheatsheet and quick reference](https://koenig-media.raywenderlich.com/uploads/2018/08/RW_Kotlin_Cheatsheet_1_0.pdf).

## Syntax Crash Course

### Variables

Defining local variables

Assign-once (read-only) local variable:

```kotlin
val a: Int = 1
val b = 1   // `Int` type is inferred
val c: Int  // Type required when no initializer is provided
c = 1       // definite assignment
```
```java
int a = 1;
int b = 1;
int c;
c = 1;
```

Mutable variable:

```kotlin
var x = 5 // `Int` type is inferred
x += 1
```

### Functions

Function having two Int parameters with Int return type:

```kotlin
fun sum(a: Int, b: Int) :Int {
	return a + b
}
```

Function with an expression body and inferred return type:
```kotlin
fun sum(a: Int, b: Int) = a + b
```
Function returning no meaningful value:
```kotlin
fun printSum(a: Int, b: Int): Unit {
  print(a + b)
}
```

Unit return type can be omitted:

```kotlin
fun printSum(a: Int, b: Int) {
  print(a + b)
}
```

### Using collections

Iterating over a collection:

```kotlin
for (name in names)
  println(name)
```

Checking if a collection contains an object using in operator:

```kotlin
if (text in names) // names.contains(text) is called
  print("Yes")
```

Using lambda expressions to filter and map collections:

```kotlin
names
    .filter { it.startsWith("A") }
    .sortedBy { it }
    .map { it.uppercase() }
    .forEach { print(it) }
```

### Null Safety

```kotlin
val x: String? = "Hi"
x.length // Won't compile
val y: String = null // Won't compile
```
Dealing with null

```kotlin
// using the safe call operator ?.
x?.length // This returns x.length if x is not null, and null otherwise

// Elvis Operator ?:
val len = x?.length ?: -1 // This will return -1 if x is null
```


## Configure your development environment

Recent versions of Android Studio now provide Kotlin as the default language when creating new projects.  Just make sure to leave the default programming language as Kotlin!

<img src="https://imgur.com/Wc9sxmY.png">

Your module-level `app/build.gradle.kts` file will look similar to this example (adapted from the sample app-module build script in the official [Configure your build](https://developer.android.com/build) guide):

```kotlin
plugins {
    id("com.android.application")
}

android {
    namespace = "com.example.hellokotlin"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.example.hellokotlin"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"
    }
    buildTypes {
        getByName("release") {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}

dependencies {
    implementation("androidx.appcompat:appcompat:1.8.0")
    testImplementation("junit:junit:4.13.2")
}
```

Notes:

* Android Gradle plugin (AGP) 9.0 and higher compile Kotlin with **built-in Kotlin** support, so you no longer apply the `org.jetbrains.kotlin.android` (`kotlin-android`) plugin. After upgrading to AGP 9.0, a build that still applies it can fail with an error saying the plugin "is no longer required for Kotlin support since AGP 9.0". Built-in Kotlin also adds the Kotlin standard library dependency automatically. See [Migrate to built-in Kotlin](https://developer.android.com/build/migrate-to-built-in-kotlin) if you are upgrading an older project.
* Repositories (`google()`, `mavenCentral()`) are declared once in `settings.gradle.kts` rather than in each module's build file.
* Starting August 31, 2026, Google Play requires new apps and app updates to target Android 16 (API level 36) or higher (Wear OS, Android Automotive OS, Android TV and Android XR apps have lower minimums). See the [target API level requirements](https://developer.android.com/google/play/requirements/target-sdk).

## Writing your first Kotlin Code

You can start by converting your existing Java File to Kotlin file. Open your Java File -> Click on `Code` menu item -> select `Convert Java File to Kotlin File`. Your converted file would look like this:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }

}
```

Android Studio now treats Kotlin as the default language: since Google I/O 2019, Android development has been officially [Kotlin-first](https://developer.android.com/kotlin/first), and new projects and activity templates generate Kotlin code unless you explicitly choose Java. There is no longer a separate "Kotlin Activity" template — use the regular `File` -> `New` -> `Activity` templates.

## Attribution

This guide was originally put together by [Kirk Saviour (@savekirk)](https://github.com/savekirk) as referenced [on this thread](https://github.com/codepath/android_guides/issues/169#issuecomment-222051554).

## References

- <https://medium.com/@calren24/kotlin-in-action-chapter-2-kotlin-basics-430a905ef4d8>
- <https://medium.com/@calren24/kotlin-in-action-chapter-1-what-and-why-9d2899560755>
- https://antonioleiva.com/kotlin-for-android-introduction/
- https://antonioleiva.com/kotlin-android-create-project/
- https://kotlinlang.org
- https://kotlinlang.org/docs/reference/
- https://www.youtube.com/watch?v=A2LukgT2mKc
- https://docs.google.com/document/d/1ReS3ep-hjxWA8kZi0YqDbEhCqTt29hG8P44aA9W0DM8/preview?hl=ru&forcehl=1
- <https://blog.simon-wirtz.de/kotlin-features-miss-java/>
- [Kotlin Idioms](http://kotlinlang.org/docs/reference/idioms.html)
