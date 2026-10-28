## Overview

Automated Testing is an important topic that helps us ensure quality when building Android apps. There are many different testing tools and frameworks we can use while developing Android apps. This guide will take a look at some of the more popular approaches available. For someone first starting with testing, we recommend looking at [[Robolectric|Unit-Testing-with-Robolectric]] for unit testing, [Espresso](https://developer.android.com/training/testing/espresso) for UI testing, [Truth](https://truth.dev/) for better validation support, and [Mockito](https://site.mockito.org/) for mocking.

Helpful external testing resources include:

 * [Google Android Testing CodeLab](https://developer.android.com/codelabs/advanced-android-kotlin-training-testing-basics)
 * [Google Testing Sample Code](https://github.com/android/testing-samples)
 * [Espresso Samples](https://github.com/chiuki/espresso-samples)

Review the sections below for further resources and guides.

### Unit Testing

Unit testing is about testing a particular component (i.e. an activity or model object) in isolation of other components. In Android, unit tests do not require a device or emulator. These tests are typically placed in the `app/src/test/java` folder.

 * [[Robolectric|Unit-Testing-with-Robolectric]] - Popular Android unit test framework that allows faster test execution by running tests on the JVM (no device or emulator needed).
 * [JUnit](https://junit.org/) - Popular Java unit test framework. Most of the Android test frameworks are built on top of JUnit.

### Instrumentation Testing

Android Instrumentation is a set of "hooks" into the Android system that allow you to control the lifecycle of Android components (i.e. drive the activity lifecycle yourself instead of having these driven by the system). These tests require an actual device or emulator to run and are typically placed in the `app/src/androidTest/java` folder.
 
 * [[Espresso|UI-Testing-with-Espresso]] - Extensible Android UI Test Framework provided by Google that handles test synchronization very well.
 * [UIAutomator](https://developer.android.com/training/testing/other-components/ui-automator) - Android UI Test Framework provided by Google for testing across multiple apps at the same time.
 * [Instrumented tests](https://developer.android.com/training/testing/instrumented-tests) - Google's official documentation for tests that run on a device or emulator.
 * [[Robotium|UI-Testing-with-Robotium]] - Third party Android UI Test Framework ([comparison with Espresso](https://stackoverflow.com/a/20487527/5154829)). The project is no longer actively maintained — the [repository](https://github.com/RobotiumTech/robotium)'s `master` branch has not changed since September 2016.
 * [Selendroid](https://www.selendroid.io/) - Selenium for Android. The project is no longer actively maintained — the [repository](https://github.com/selendroid/selendroid)'s `master` branch has not changed since November 2018.

### Richer Validation Support

Simple [JUnit assertions](https://junit.org/junit4/javadoc/latest/org/junit/Assert.html) leave a lot to be desired when working on Android. The following libraries and classes help fill this gap. 

 * [Truth](https://truth.dev/) - Fluent assertion library from Google; [AndroidX Test ships Android extensions for it](https://developer.android.com/jetpack/androidx/releases/test) (`androidx.test.ext:truth`).
 * [Assertj-Android](https://square.github.io/assertj-android/) - An extension of [AssertJ](https://joel-costigliola.github.io/assertj/) (fluent assertions for Java) extended for Android (formerly known as FEST Android). The project is deprecated; its README recommends Truth instead.
 * [MoreAsserts](https://developer.android.com/reference/android/test/MoreAsserts) - Legacy `android.test` extension of JUnit assertions for sets, lists, etc. The class is deprecated; its reference documentation recommends [Hamcrest matchers](https://github.com/hamcrest) instead.
 * [ViewAsserts](https://developer.android.com/reference/android/test/ViewAsserts) - Legacy `android.test` helper methods to validate view layout. The class is deprecated; its reference documentation recommends [Espresso view matchers](https://developer.android.com/training/testing/espresso/basics) instead.

### Mocking Frameworks

Mocking out dependencies is a very powerful capability when writing tests. These frameworks provide rich mocking support on Android.

 * [Mockito](https://site.mockito.org/) - Popular mocking framework for Java
 * [EasyMock](https://easymock.org/) - Mocking framework that has record / replay support 

### Tools

A collection of useful tools.

 * [Firebase Test Lab](https://firebase.google.com/docs/test-lab/) (formerly Cloud Test Lab) - Large bank of devices where you can submit your tests and have them run across different devices. The service is deprecated: Firebase states that Test Lab "will be fully shut down on September 30, 2027" and recommends migrating to the Developer Device Platform on Google Cloud.
 * [MonkeyRunner](https://developer.android.com/studio/test/monkeyrunner) - Legacy API toolkit that allows controlling the Android device from Python code. The tool's documentation cautions that "The monkeyrunner API is unmaintained" and recommends the [UI Automator](https://developer.android.com/training/testing/other-components/ui-automator) testing framework instead.
 * [Monkey](https://developer.android.com/studio/test/other-testing-tools/monkey) - Program that runs on the device and performs random clicks, text input, etc.
 * [Spoon](https://square.github.io/spoon/) - Run your tests across multiple devices at the same time and see aggregated reports / screenshots. The project is no longer maintained (its [GitHub repository](https://github.com/square/spoon) is archived).
