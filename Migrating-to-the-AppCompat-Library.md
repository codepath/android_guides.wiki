## Overview

**Android Studio v3.4.1 and higher will now start forcing [AndroidX](https://developer.android.com/jetpack/androidx) namespaces.** See [this document](https://developer.android.com/jetpack/androidx/migrate) for migrating libraries and imports.

The [AppCompat](https://developer.android.com/jetpack/androidx/releases/appcompat) library enables the use of the ActionBar and Material Design specific implementations such as [Toolbar](https://developer.android.com/reference/androidx/appcompat/widget/Toolbar) on devices running Android 5.0 (API level 21) or higher.

**Caution**: The current `androidx.appcompat:appcompat:1.7.x` stable release requires a `minSdkVersion` of 21 (Android 5.0). The 1.8.0 alpha line moves the default `minSdk` to API 23 (Android 6.0) — see the [AppCompat release notes](https://developer.android.com/jetpack/androidx/releases/appcompat) for the canonical version table.

```gradle
android {
    compileSdk 36
}

dependencies {
    // See https://developer.android.com/jetpack/androidx/releases/appcompat
    implementation 'androidx.appcompat:appcompat:1.7.1'
}
```

# References

* <http://www.androidauthority.com/goodbye-menu-button-hello-action-bar-48312/>
* <http://android-developers.blogspot.in/2013/08/actionbarcompat-and-io-2013-app-source.html>
* <http://android-developers.blogspot.com/2014/10/appcompat-v21-material-design-for-pre.html>
* <https://chris.banes.me/2015/04/22/support-libraries-v22-1-0/>