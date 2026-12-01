# Setting up Firebase

[Firebase](https://firebase.google.com/) is Google's app development platform. It bundles a set of backend services and SDKs — a realtime NoSQL database, authentication, cloud messaging, crash reporting, analytics, and more — so you can build data-driven apps without running your own server.

Firebase products you are likely to reach for first:

1. [Realtime Database](https://firebase.google.com/docs/database) and [Cloud Firestore](https://firebase.google.com/docs/firestore) — cloud-hosted NoSQL databases that sync data to clients in realtime
2. [Authentication](https://firebase.google.com/docs/auth) — email/password, phone, and federated sign-in (Google, etc.)
3. [[Cloud Messaging|Google-Cloud-Messaging]] — push notifications via FCM
4. [[Crashlytics|Crash-Reporting-with-Crashlytics]] — crash reporting
5. [Analytics](https://firebase.google.com/docs/analytics) — usage and event reporting
6. [Cloud Storage](https://firebase.google.com/docs/storage) — user-generated file storage
7. [Remote Config](https://firebase.google.com/docs/remote-config) — server-side feature flags and configuration

## Prerequisites

Per the [official setup guide](https://firebase.google.com/docs/android/setup), your app needs to:

  * Target API level 24 (Nougat) or higher, running on Android 7.0 or higher
  * Use Jetpack (AndroidX), with `compileSdkVersion` 28 or later
  * Use the Android Gradle plugin (`com.android.tools.build:gradle`) v7.3.0 or later
  * Be built with a recent version of [Android Studio](https://developer.android.com/studio)

## Registration

To get started, sign into the [Firebase console][firebase-console] with a Google account.

## Setup

### 1. Create a Firebase project

In the [Firebase console][firebase-console], click **Add project** (or **Create a project**) and follow the prompts. A Firebase project is the top-level container — one project can hold your Android, iOS, and web apps.

### 2. Register your Android app

Inside the project dashboard, click the **Android** icon to register your app. You need at least your app's package name (the `applicationId` in your module-level Gradle file). If you plan to use Google Sign-In with Firebase Authentication, also add your debug signing key's SHA-1 fingerprint.

To print your debug key's SHA-1 fingerprint, run the following on Linux or macOS (see [Authenticating Your Client](https://developers.google.com/android/guides/client-auth) for details):

```shell
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

On Windows:

```shell
keytool -list -v -keystore %USERPROFILE%\.android\debug.keystore -alias androiddebugkey -storepass android -keypass android
```

### 3. Add the configuration file

Registering the app lets you download a `google-services.json` file. Move this file into your app's **module (app-level) root directory** — usually `<project>/app/`.

### 4. Configure Gradle

Firebase ships its Android libraries through the [Google Maven repository](https://maven.google.com/), versioned together via the **Firebase Android BoM** (Bill of Materials). With the BoM on the classpath you declare individual Firebase libraries *without* version numbers and the BoM picks compatible versions for you.

In your **root-level** `build.gradle.kts`, add the `google-services` Gradle plugin:

```kotlin
plugins {
  // ...
  id("com.google.gms.google-services") version "4.6.0" apply false
}
```

In your **module-level** `app/build.gradle.kts`, apply the plugin and import the BoM:

```kotlin
plugins {
  id("com.android.application")
  // Reads google-services.json and wires up your Firebase config
  id("com.google.gms.google-services")
}

dependencies {
  // Import the Firebase BoM — individual Firebase libraries below omit versions
  implementation(platform("com.google.firebase:firebase-bom:35.2.0"))

  // Analytics (recommended baseline)
  implementation("com.google.firebase:firebase-analytics")

  // Realtime Database, for the data-driven examples below
  implementation("com.google.firebase:firebase-database")
}
```

If your project still uses the Groovy DSL (`build.gradle`), the equivalents are `id 'com.google.gms.google-services' version '4.6.0' apply false` in the root file and `implementation platform('com.google.firebase:firebase-bom:35.2.0')` in the module file.

The plugin version (`4.6.0`) and BoM version (`35.2.0`) above match the [official setup guide](https://firebase.google.com/docs/android/setup) as of December 2026. BoM 35.0.0 raised the `minSdkVersion` of libraries including Analytics and Realtime Database to API level 24, per the [Android release notes](https://firebase.google.com/support/release-notes/android). Check the setup guide and the release notes for the latest versions.

Sync your Gradle files and you're ready to use Firebase.

## Writing and reading data with the Realtime Database

The [Realtime Database getting-started guide](https://firebase.google.com/docs/database/android/start) walks through the full flow; the short version follows. Grab a `DatabaseReference` for the path you want:

```kotlin
val database = Firebase.database
val myRef = database.getReference("message")
```

If your database instance is not in the default `us-central1` region, pass its URL explicitly, e.g. `Firebase.database("https://DATABASE_NAME.REGION.firebasedatabase.app")`.

Write a value with `setValue()`:

```kotlin
myRef.setValue("Hello, World!")
```

Read it back — and get called again whenever it changes — with a `ValueEventListener`:

```kotlin
myRef.addValueEventListener(object : ValueEventListener {
    override fun onDataChange(dataSnapshot: DataSnapshot) {
        // Called once with the initial value and again whenever the data changes
        val value = dataSnapshot.getValue(String::class.java)
        Log.d("MyApp", "Value is: $value")
    }

    override fun onCancelled(error: DatabaseError) {
        Log.w("MyApp", "Failed to read value.", error.toException())
    }
})
```

New Realtime Database instances default to locked-down [security rules](https://firebase.google.com/docs/database/security), so configure rules (or use the emulator suite) before expecting reads and writes to succeed.

## Attribution

This guide was originally drafted by [Segun Famisa](https://github.com/segunfamisa).

## References and further reading

  1. [Add Firebase to your Android project](https://firebase.google.com/docs/android/setup)
  2. [Get started with Realtime Database on Android](https://firebase.google.com/docs/database/android/start)
  3. [Firebase Android SDK release notes](https://firebase.google.com/support/release-notes/android)

[firebase-console]: https://console.firebase.google.com/
