### Intro to Gradle

> **Note:** The Gradle and Android Gradle Plugin (AGP) versions in the examples below (Gradle 4.2, AGP 3.x) are years out of date. For current versions, check the official [Android Gradle Plugin release notes](https://developer.android.com/build/releases/gradle-plugin) — recent AGP releases require JDK 17 and Gradle 8.x or 9.x. Newer Android Studio projects also default to the **Kotlin DSL** (`build.gradle.kts`) and the `plugins { }` block rather than the Groovy `apply plugin:` syntax shown here.

Gradle is a powerful new dependency management system for Java.   It provides the ability to provide more custom build logic than predecessors such as [Maven](http://maven.apache.org) or [Ant](http://ant.apache.org).

Android Studio uses an [Android Gradle plugin](https://developer.android.com/tools/building/plugin-for-gradle.html) that handles most of the integration with Gradle.   This plugin allows you to build different versions of your app (i.e. paid and unpaid, custom builds for different Android devices) while still leveraging the same code base.   It also enables signing your APK and code obfuscation support too, as well as [many other features](https://developer.android.com/tools/building/plugin-for-gradle.html).

### Importing existing Android Studio projects

When importing existing Android Studio projects, you should make sure to select the `build.gradle` in the top-level directory.  If you choose this option, you should see the `Use default gradle wrapper` option exposed and will be able to import the project properly.  If you select on a folder or even the `app/build.gradle` file, you are likely to import a blank project and will need to redo the import.

![](https://i.imgur.com/joPKoTk.gif)

If you are interested in what is the Gradle wrapper and why it's helpful to have, read the section below.

### Intro to the Gradle wrapper

When you setup a project in Android Studio, it automatically generates several files for you that help to allow people to build your code without needing to install Gradle ahead of time, which is useful especially when needing to do continuous integration testing.

By checking in the gradlew and gradlew.bat files into your source code repository, other people on Unix and Windows platforms do not need to go through the process of manually downloading Gradle or installing Android Studio.

The `gradle-wrapper.properties` file, which is created when you first create an Android Studio project, determines what version of Gradle to use:

```
#Wed Apr 10 15:27:10 PDT 2013
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-4.2-all.zip
```

#### Upgrading Gradle

If you wish to upgrade Gradle versions, you need to update the `distributionUrl` accordingly in `gradle-wrapper.properties`:

```
#Wed Apr 10 15:27:10 PDT 2013
distributionUrl=https\://services.gradle.org/distributions/gradle-4.2-all.zip
```

You can check [this link](https://services.gradle.org/distributions) to find the latest version. Alternatively, let the wrapper update itself by running `./gradlew :wrapper --gradle-version latest` (or a specific version number in place of `latest`). That run updates only `gradle-wrapper.properties`; run the command a second time to also refresh `gradle-wrapper.jar`. See the [Gradle Wrapper documentation](https://docs.gradle.org/current/userguide/gradle_wrapper.html) for details.  Note that the Gradle releases are independent of the Android Gradle plugin, which is defined in your `build.gradle` config.

Gradle will use this configuration to see if the version has already been installed.  If not, it will be downloaded and stored in a separate directory.  (For Unix machines, the various Gradle downloads will live in ~/.gradle/wrapper.)

In addition, you will need to setup the Android Gradle plugin by setting your `build.gradle` to have a dependency:

```gradle
buildscript {
    repositories {
        google()  // required for Android Gradle plugins > 3.0.0
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.1.0'
    }
}
```

If an older project still uses the `android-apt` plugin, migrate it to the built-in `annotationProcessor` configuration. That support comes from the Android Gradle plugin, not Gradle itself: the plugin added the `annotationProcessor` dependency scope in [version 2.2.0](https://developer.android.com/build/releases/past-releases/agp-2-2-0-release-notes), after which the android-apt author [wrote that there was not much reason to keep using `android-apt`](https://www.littlerobots.nl/blog/Whats-next-for-android-apt/). [Android Gradle plugin 3.0.0 and higher no longer supports `android-apt`](https://developer.android.com/build/annotation-processors).  Basically, the migration involves:

* Remove the android-apt plugin from your build scripts
* Change all apt, androidTestApt and testApt dependencies to `annotationProcessor`, `androidTestAnnotationProcessor`, and `testAnnotationProcessor` respectively.

Google maintains the Android Gradle plugin, and the [Android Gradle plugin release notes](https://developer.android.com/build/releases/gradle-plugin) list the latest version. Both Gradle and the Android Gradle plugin are constantly evolving, so check the compatibility table in those release notes to see the minimum Gradle (and JDK) version each plugin release requires.  

Also, keep in mind that the Android Gradle plugin finds your SDK by what is defined in the local.properties file.  You should already find this local.properties file in your project directory:

```
sdk.dir=/Applications/Android Studio.app/sdk
```

If you don't want to set local.properties, you can also define the `ANDROID_HOME` environment variable which points to your Android SDK. `ANDROID_HOME` is the current recommended variable; the older `ANDROID_SDK_ROOT` is [deprecated](https://developer.android.com/tools/variables).

```bash
# Unix / macOS
export ANDROID_HOME=~/Library/Android/sdk
```

```bat
:: Windows
set ANDROID_HOME=C:\android-sdks
```

### Analyzing Dependencies with Gradle Wrapper

Once your Gradle wrapper is set up, you can run the Android Gradle plugin's `androidDependencies` task to list the dependencies Gradle resolves for each module, including the transitive dependencies your libraries pull in. As described in the official [View module dependencies](https://developer.android.com/build/dependency-resolution-errors#view-dependency-tree) guide, the report groups the dependencies by build variant, test source set, and classpath. The guide's sample report starts like this:

```
$ ./gradlew androidDependencies

debugRuntimeClasspath - Dependencies for runtime/packaging
+--- :mylibrary (variant: debug)
+--- com.google.android.material:material:1.0.0@aar
+--- androidx.appcompat:appcompat:1.0.2@aar
+--- androidx.constraintlayout:constraintlayout:1.1.3@aar
...

debugAndroidTest
debugAndroidTestCompileClasspath - Dependencies for compilation
+--- androidx.test.ext:junit:1.1.0@aar
+--- androidx.test.espresso:espresso-core:3.1.1@aar
...
```

In Android Studio you can also run the task from the **Gradle** tool window, under **Tasks > android > androidDependencies**.

## Testing Gradle

Finally, you can check your working installation by running:

```
./gradlew -v
```

If you are using Windows, you will be using gradlew.bat instead.

```
./gradlew.bat -v
```

## Using Gradle

To build the APK, run this command in the root directory of your project:

```
./gradlew assemble
```

If a build occurs and you see the output:

```
BUILD SUCCESSFUL

Total time: 5.738 secs
```

Then Gradle is successfully set up for your project. If you get an error, try googling the error. Usually, the issue is that you need to [install the build tools](http://stackoverflow.com/questions/16619773/failed-to-import-new-gradle-project-failed-to-find-build-tools-revision-17-0-0).

To build the APK and also run your local unit tests, run this command in the root directory:

```
./gradlew build
```

The `build` task depends on both `assemble` and `check`, and `check` runs your local unit tests along with any other verification tasks that plugins attach to it. It does **not** run instrumented tests. If you have instrumented (integration) tests you want to run, make sure you have an open emulator or connected device and run:

```
./gradlew connectedAndroidTest
```

The `connectedCheck` task runs those instrumented tests plus any other device checks added by plugins. See [Test from the command line](https://developer.android.com/studio/test/command-line) for more options.

If you want to delete old APKs before you re-run either `./gradlew assemble` (build without tests) or `./gradlew build` (build with local tests), run:

```
./gradlew clean
```

## Declaring Dependencies

To add dependencies to your project, you need to modify the module-level `build.gradle` file (for example `app/build.gradle`) and add lines to its `dependencies` block. The `dependencies` block sits at the top level of the file, next to the `android { }` block rather than inside it. For example, AndroidX and Google Play services dependencies look like:

```gradle
android {
  ...
}

dependencies {
    // AndroidX (Jetpack) libraries
    implementation 'androidx.appcompat:appcompat:1.8.0'

    // Google Play services (each API is a separate artifact)
    implementation 'com.google.android.gms:play-services-maps:20.1.0'
}
```

Both libraries are resolved from Google's Maven repository, which new projects already declare with `google()` in the `settings.gradle` file. Avoid dynamic version numbers such as `1.+`, which the [Add build dependencies](https://developer.android.com/build/dependencies) guide warns "can cause unexpected version updates, difficulty resolving version differences, and poor performance". New Android Studio projects manage these versions in a [version catalog](https://developer.android.com/build/dependencies) (`gradle/libs.versions.toml`) instead of hard-coding them in each build file.

You can also add dependencies hosted on [Maven Central](https://central.sonatype.com/) or [Google's Maven repository](https://maven.google.com/). The recommended way to look up the latest coordinates of a library is the Maven Central search UI or Android Studio's built-in dependency picker (`File > Project Structure > Dependencies`). The legacy `gradleplease.appspot.com` tool referenced in older versions of this guide has been taken offline.

### How to setup the Gradle wrapper

If you are planning to setup your own project without Android Studio (i.e. via Eclipse), the current recommendation is to setup the [Gradle wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html).  The reason is that other people trying to use your project do not need to install Gradle themselves once you've generated the files needed to bootstrap the process.  

To generate this initial set of files (Android Studio will automatically handle this work for you), you need to add these lines to your build.gradle file: 

```gradle
wrapper {
    gradleVersion = '2.2.1'
}
```

> Note: The `task wrapper(type: Wrapper)` form is deprecated. Configure the built-in `wrapper` task instead (e.g. `wrapper { ... }` in Groovy or `tasks.wrapper { ... }` in the Kotlin DSL). See the [Gradle Wrapper documentation](https://docs.gradle.org/current/userguide/gradle_wrapper.html).

Then run:

```
gradle wrapper 
```

The files below will be generated.  Similarly, Android Studio will create the same directory structure when the "wrapper" option is used :

```
  gradlew
  gradlew.bat
  gradle/wrapper/
    gradle-wrapper.jar
    gradle-wrapper.properties
```

## How to add local dependencies

Normally most dependencies can be retrieved remotely from a Maven or Gradle repository hosted at [Maven Central](https://search.maven.org/) or [Google's Maven repository](https://maven.google.com/). (JFrog's Bintray was discontinued in 2021, and JCenter has since been kept only as a read-only repository — new releases should be resolved from `mavenCentral()` and `google()`. See the [Gradle JCenter shutdown post](https://blog.gradle.org/jcenter-shutdown).) If you wish to include a local dependency, you can copy the source to the project's root directory.  For instance, suppose you wanted to fork a copy of the [material intro](https://github.com/HeinrichReimer/material-intro) repository.  You could copy this source into your main project as follows:

```
Project
  |--build.gradle
  |--settings.gradle
  |--material-intro
  |    |--build.gradle
```

You need to modify the `settings.gradle` file to specify which projects are available.  Note that the new directory is prefixed with a ":" operator:

```gradle
include ':app', ':material-intro'
```

Next, go to your `app/build.gradle` and make sure that `implementation project(':material-intro')` is included:

```gradle
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation project(':material-intro') // add this line
 }
```

For more information, see the documentation about [multi-project builds](https://docs.gradle.org/current/userguide/userguide_single.html#intro_multi_project_builds).

## Speeding up Gradle Builds

The official [Optimize your build speed](https://developer.android.com/build/optimize-your-build) guide lists configuration changes that help most projects. Start by keeping Android Studio and the Android Gradle plugin up to date, then [profile your build](https://developer.android.com/build/profile-your-build) to find bottlenecks specific to your project. Several of the guide's recommendations go in the project's `gradle.properties` file:

```properties
# Heap and metaspace limits for the Gradle daemon. If you set org.gradle.jvmargs,
# set both limits: your values replace the defaults (-Xmx512m -XX:MaxMetaspaceSize=384m)
org.gradle.jvmargs=-Xmx4g -XX:MaxMetaspaceSize=1g -Dfile.encoding=UTF-8 -XX:+HeapDumpOnOutOfMemoryError

# Build independent modules in parallel
org.gradle.parallel=true

# Reuse the task graph between builds (check that your plugins are compatible first)
org.gradle.configuration-cache=true
```

After each heap-size change, measure your build again: the guide warns that "Increasing by too much can have the paradoxical effect of worsening build performance." The same guide also recommends [migrating from kapt to KSP](https://developer.android.com/build/migrate-to-ksp) for annotation processors that support it. You no longer need `org.gradle.daemon=true`, because Gradle has enabled the daemon by default since Gradle 3.0. Gradle's own [performance guide](https://docs.gradle.org/current/userguide/performance.html) covers further options such as the build cache (`org.gradle.caching=true`).

A few additional resources are included below:

* [How to decrease your gradle build time](https://medium.com/@kevalpatel2106/how-to-decrease-your-gradle-build-time-by-65-310b572b0c43)
* [How I save 5h/week on Gradle builds](https://medium.com/@cesarmcferreira/speeding-up-gradle-builds-619c442113cb)
* [Speeding up Gradle builds](http://kevinpelgrims.com/blog/2015/06/11/speeding-up-your-gradle-builds/)
* [Speed Up Gradle Build In Android Studio](https://medium.com/@101/speed-up-gradle-build-in-android-studio-80a5f74ac9ed)

## Customizing Android Builds

Gradle provides enormous flexibility in enabling you to customize your builds for paid/unpaid versions, debug/production releases, and use different signing keys.  Take a look at [this guide](http://toastdroid.com/2014/03/28/customizing-your-build-with-gradle/) for more information.

## Resources

Check out the following links for more details:

 * [Automating Android Builds with Gradle](http://paulemtz.blogspot.com/2013/04/automating-android-builds-with-gradle.html)
 * [Building with Gradle](http://www.vogella.com/articles/AndroidBuild/article.html)
 * [Configure your build](https://developer.android.com/build) (official Android build guide)
 * [Gradle Example Project](https://github.com/pestrada/android-tdd-playground)
 * [Building Android Projects with Gradle](https://spring.io/guides/gs/gradle-android/) This resource covers creating a Gradle wrapper for use with Android Studio.
 * [Gradle wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html) More background information of the Gradle wrapper.