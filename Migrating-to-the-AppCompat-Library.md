## Overview

**AppCompat is part of [AndroidX](https://developer.android.com/jetpack/androidx), which replaced the original support library with packages in the `androidx` namespace.** The final support library release was 28.0.0, and AndroidX 1.0.0 artifacts are binary equivalent to it. As the [AndroidX migration guide](https://developer.android.com/jetpack/androidx/migrate) notes, as of late 2021 most of the library ecosystem already supported AndroidX natively, so most projects already use AndroidX directly; follow that guide only if a project still depends on the pre-AndroidX support library.

The [AppCompat](https://developer.android.com/jetpack/androidx/releases/appcompat) library enables the use of the ActionBar and Material Design specific implementations such as [Toolbar](https://developer.android.com/reference/androidx/appcompat/widget/Toolbar) on devices running Android 6.0 (API level 23) or higher.

**Caution**: The current `androidx.appcompat:appcompat:1.8.0` stable release (August 12, 2026) requires a `minSdkVersion` of 23 (Android 6.0); the 1.8.0 line moved the default `minSdk` up from API 21. Apps that still need to support API 21–22 must stay on the `1.7.x` line (latest `1.7.1`). See the [AppCompat release notes](https://developer.android.com/jetpack/androidx/releases/appcompat) for the canonical version table.

```gradle
android {
    compileSdk 36
}

dependencies {
    // See https://developer.android.com/jetpack/androidx/releases/appcompat
    implementation 'androidx.appcompat:appcompat:1.8.0'
}
```

# References

* <http://www.androidauthority.com/goodbye-menu-button-hello-action-bar-48312/>
* <https://android-developers.googleblog.com/2013/08/actionbarcompat-and-io-2013-app-source.html>
* <https://android-developers.googleblog.com/2014/10/appcompat-v21-material-design-for-pre.html>
* <https://chris.banes.me/2015/04/22/support-libraries-v22-1-0/>