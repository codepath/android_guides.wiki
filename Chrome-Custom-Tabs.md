## Overview

[Chrome custom tabs](https://developer.chrome.com/docs/android/custom-tabs) give apps more control over their web experience, and make transitions between native and web content more seamless without having to resort to a [[WebView|Working with the WebView]].

Chrome custom tabs allow an app to customize how Chrome looks and feels. An app can change things like:

* Toolbar color
* Enter and exit animations
* Add custom actions to the Chrome toolbar and overflow menu

Chrome custom tabs also allow the developer to pre-start Chrome and pre-fetch content for faster loading.

See the [official integration guide](https://developer.chrome.com/docs/android/custom-tabs/integration-guide) for more ways to use Chrome Custom Tabs.

## Setup

You will need to have the Chrome app installed on your phone.  If you are using an emulator, you must setup [[Google Play Services|Genymotion-2.0-Emulators-with-Google-Play-support#setup-google-play-services]] and install the Chrome app though the Play store.

Add the AndroidX Browser library for Chrome Custom Tabs as a dependency to your gradle build file:

```groovy
implementation 'androidx.browser:browser:1.10.0'
```

The library requires API 23 (Marshmallow) and above. If you are supporting a lower API level, pin an older release (the 1.9.x line still supported API 21) or add `<uses-sdk tools:overrideLibrary="androidx.browser"/>` to your manifest to force its use and check the API version at runtime before launching a Chrome Custom Tab.

## Usage

The most basic example to launch a Chrome tab is through a custom intent as shown below: 

```java
// Use a CustomTabsIntent.Builder to configure CustomTabsIntent.
String url = "https://www.codepath.com/";
CustomTabsIntent.Builder builder = new CustomTabsIntent.Builder();
// set toolbar color and/or setting custom actions before invoking build()
// Once ready, call CustomTabsIntent.Builder.build() to create a CustomTabsIntent
CustomTabsIntent customTabsIntent = builder.build();
// and launch the desired Url with CustomTabsIntent.launchUrl()
customTabsIntent.launchUrl(this, Uri.parse(url));
```

If you do not have Chrome installed, the intent will launch the default browser installed on the device.  The `CustomTabsIntent` simply launches an [[implicit intent|Common-Implicit-Intents]] (`android.intent.action.VIEW`) and passes an extra data in the intent (i.e. `android.support.customtabs.extra.SESSION` and `android.support.customtabs.extra.TOOLBAR_COLOR`) that gets ignored if the default browser cannot process this information.

## Configuring other options

Configuring additional options requires using the builder class.  If you wish to add custom icons or actions to the menu, you will need to create pending intents to do so.

### Setting Toolbar color

`setToolbarColor(int)` (along with `setSecondaryToolbarColor`, `setNavigationBarColor`, and `setNavigationBarDividerColor`) was [deprecated in `androidx.browser:browser:1.3.0`](https://developer.android.com/jetpack/androidx/releases/browser#1.3.0-alpha06) (released December 2, 2020). On current versions, build a `CustomTabColorSchemeParams` and pass it via `setDefaultColorSchemeParams()` — you can also vary the colors per system color scheme with `setColorSchemeParams(int scheme, CustomTabColorSchemeParams params)`:

```java
CustomTabColorSchemeParams params = new CustomTabColorSchemeParams.Builder()
        .setToolbarColor(ContextCompat.getColor(this, R.color.colorAccent))
        .build();

CustomTabsIntent.Builder builder = new CustomTabsIntent.Builder()
        .setDefaultColorSchemeParams(params);
```

`ContextCompat.getColor()` (from `androidx.core:core`) remains the preferred way to resolve a color resource: `Resources.getColor(int)` was [deprecated in API 23](https://developer.android.com/reference/android/content/res/Resources#getColor(int)) in favor of the theme-aware overload, and `ContextCompat.getColor()` handles both pre- and post-23 devices.

### Adding a share action

<img src="https://i.imgur.com/e3rNTqM.png"/>

By default (`SHARE_STATE_DEFAULT`), whether a share option appears is left up to the browser.  To explicitly request one, set the share state on the builder.  The older `addDefaultShareMenuItem()` (and its successor `setDefaultShareMenuItemEnabled(boolean)`) were [deprecated in the `androidx.browser` 1.3.0 release line](https://developer.android.com/jetpack/androidx/releases/browser#1.3.0-alpha01) in favor of `setShareState(int)`:

```java
CustomTabsIntent.Builder builder = new CustomTabsIntent.Builder();
// explicitly show a share option in the tab
builder.setShareState(CustomTabsIntent.SHARE_STATE_ON);
```

### Adding custom icons

<img src="https://i.imgur.com/8Rh0qw4.png"/>

If you want to add a specific icon (such as the share icon) to the toolbar, you should first add the icon using `New` -> `Image Asset` (currently, Chrome Tabs do not support [[vector drawables|Drawables#vector-drawables]] so you should be using PNG files as your icons):

<img src="https://i.imgur.com/dPw0tBM.png" width="600"/>

Note the file that is saved.  We will need to create a bitmap for use later:

```java
Bitmap bitmap = BitmapFactory.decodeResource(getResources(), R.drawable.ic_action_name);
```

Next, create the intent:

```java
Intent intent = new Intent(Intent.ACTION_SEND);
intent.setType("text/plain");
intent.putExtra(Intent.EXTRA_TEXT, "https://www.codepath.com");
```

Next, you need to create a pending intent (see this [YouTube clip](https://www.youtube.com/watch?v=URcVZybzMUI#t=925) for more info), which is used to wake up your app when the user clicks on the icon.  This pending intent needs to be passed to the Chrome Tabs intent builder. Apps whose `targetSdkVersion` is 31 or higher, when running on Android 12 (API 31) or higher, must specify one of [`FLAG_IMMUTABLE` or `FLAG_MUTABLE`](https://developer.android.com/about/versions/12/behavior-changes-12#pending-intent-mutability) — the share intent is fully populated up front so `FLAG_IMMUTABLE` is the correct choice:

```java
int requestCode = 100;

PendingIntent pendingIntent = PendingIntent.getActivity(this,
                                                        requestCode,
                                                        intent,
                                                        PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);
```

Finally, we need to pass the bitmap, text, and pending intent created:

```java
CustomTabsIntent.Builder builder = new CustomTabsIntent.Builder();

// Map the bitmap, text, and pending intent to this icon
// Set tint to be true so it matches the toolbar color
builder.setActionButton(bitmap, "Share Link", pendingIntent, true);

CustomTabsIntent customTabsIntent = builder.build();
```

### Enable pre-starting and pre-fetching

Chrome custom tabs also allow the developer to pre-start the browser and pre-fetch content for faster loading. The modern flow uses `androidx.browser`'s `CustomTabsClient`, `CustomTabsServiceConnection`, and `CustomTabsSession` directly — no third-party helper files required. Per Chrome's [warm-up and pre-fetch guide](https://developer.chrome.com/docs/android/custom-tabs/guide-warmup-prefetch), the steps are:

1. Bind to the Custom Tabs service with `CustomTabsClient.bindCustomTabsService(context, packageName, connection)`.
2. In `CustomTabsServiceConnection.onCustomTabsServiceConnected(...)`, call `client.warmup(0)` to spin Chrome up in the background (saves ~700ms per the official guide).
3. Create a session with `client.newSession(callback)` and call `session.mayLaunchUrl(url, null, null)` to speculatively pre-fetch URLs the user is likely to visit.
4. Pass that session into `new CustomTabsIntent.Builder(session)` when you finally launch.

A complete, copy-pasteable sample lives in the official guide above; a runnable demo app is in [`GoogleChrome/android-browser-helper`](https://github.com/GoogleChrome/android-browser-helper/tree/main/demos) (the actively maintained replacement for the old `custom-tabs-client` repo, which was archived in January 2023).

To fall back to the default browser when no Custom Tabs–capable browser is installed, ask `CustomTabsClient.getPackageName(context, null)` for the preferred Custom Tabs provider — it returns `null` if none is available. When a provider is found, pin the intent to that package via `customTabsIntent.intent.setPackage(...)` so the tab is actually rendered by that browser instead of being silently re-routed to whatever the system default `ACTION_VIEW` handler happens to be:

```java
Uri uri = Uri.parse("https://www.codepath.com/");
String packageName = CustomTabsClient.getPackageName(this, null);
if (packageName != null) {
    CustomTabsIntent customTabsIntent = new CustomTabsIntent.Builder().build();
    customTabsIntent.intent.setPackage(packageName);
    customTabsIntent.launchUrl(this, uri);
} else {
    startActivity(new Intent(Intent.ACTION_VIEW, uri));
}
```

If your app targets Android API level 30 or higher, Chrome's [warm-up and pre-fetch guide](https://developer.chrome.com/docs/android/custom-tabs/guide-warmup-prefetch) notes that `CustomTabsClient.getPackageName(...)` requires a `<queries>` section in your `AndroidManifest.xml` that matches browsers with Custom Tabs support; without it, the call can return `null` even when such a browser is installed, sending the snippet above down the fallback branch:

```xml
<queries>
    <intent>
        <action android:name="android.support.customtabs.action.CustomTabsService" />
    </intent>
</queries>
```

## Next Steps

The above quick integration example will open your Uri on a Chrome Custom Tab without warming up, pre-fetching or UI customizations.

For warm-up, pre-fetching, and the full `CustomTabsServiceConnection` flow, follow Chrome's [warm-up and pre-fetch guide](https://developer.chrome.com/docs/android/custom-tabs/guide-warmup-prefetch). Runnable end-to-end samples (session handling, ephemeral tabs, navigation callbacks, OAuth flows, custom headers, and UI customization) live in the [`GoogleChrome/android-browser-helper` demos](https://github.com/GoogleChrome/android-browser-helper/tree/main/demos).

For an exhaustive list of UI customization options exposed by `CustomTabsIntent.Builder`, see the [`androidx.browser`](https://developer.android.com/reference/androidx/browser/customtabs/CustomTabsIntent.Builder) reference.

## References

* <https://developer.chrome.com/docs/android/custom-tabs>
* <https://developer.chrome.com/docs/android/custom-tabs/integration-guide>
* <https://developer.chrome.com/docs/android/custom-tabs/guide-warmup-prefetch>
* <https://developer.android.com/jetpack/androidx/releases/browser>
* <https://github.com/GoogleChrome/android-browser-helper>
