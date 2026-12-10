## Overview

A "Hello World" project is the smallest possible Android app: a single screen that prints a greeting on launch. This page walks through creating one in Android Studio using Kotlin and [Jetpack Compose](https://developer.android.com/develop/ui/compose) — the Android team's recommended UI toolkit for new apps. It mirrors the structure of the official [Create your first Android app codelab](https://developer.android.com/codelabs/basic-android-kotlin-compose-first-app) so you can continue there for more depth.

If you are reading or maintaining an existing XML-Views codebase, start instead at [[Defining Views and their Attributes|Defining-Views-and-their-Attributes]] — Compose and the Views toolkit are different programming models, and mixing the two in one screen is an advanced topic.

## Prerequisites

Install the latest stable [Android Studio](https://developer.android.com/studio). It bundles the Kotlin plugin, the Compose tooling, and the SDK components you need; no separate downloads are required.

Compose works only with classes written in Kotlin, and the [Jetpack Compose quick start](https://developer.android.com/develop/ui/compose/setup) has you select a **Minimum API level** of API 21 or higher in the new-project wizard. The codelab followed below selects API 24 ("Android 7.0 (Nougat)") as the **Minimum SDK**.

## Creating the project

1. Launch Android Studio and choose **New Project** (or **File → New → New Project** if a project is already open).
2. Under **Phone and Tablet**, select **Empty Activity** — the Compose-based default template. (The separate **Empty Views Activity** template generates the older XML-Views project; do not pick it for this guide.) Click **Next**.
3. Configure the project:
   - **Name**: `Greeting Card` (or any name)
   - **Package name**: e.g. `com.example.greetingcard`
   - **Language**: Kotlin (the only option, because Compose works only with Kotlin classes)
   - **Minimum SDK**: API 24 ("Android 7.0 (Nougat)") or higher
   - **Build configuration language**: Kotlin DSL (default)
4. Click **Finish** and wait for Gradle sync to complete.

When the project finishes building, the template includes a single screen that displays the text "Hello Android!".

## The generated code

Open `app/src/main/java/com/example/greetingcard/MainActivity.kt`. The default template looks like this:

```kotlin
package com.example.greetingcard

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import com.example.greetingcard.ui.theme.GreetingCardTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            GreetingCardTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    Greeting("Android")
                }
            }
        }
    }
}

@Composable
fun Greeting(name: String, modifier: Modifier = Modifier) {
    Text(
        text = "Hello $name!",
        modifier = modifier
    )
}
```

Two pieces are worth understanding:

- `setContent { ... }` is the Compose equivalent of the older `setContentView(R.layout.activity_main)`. It tells the activity to render the supplied composable function as its UI; there is no XML layout file.
- `@Composable fun Greeting(name: String, ...)` is a *composable function* — a function that describes UI by emitting elements (here, a single `Text`). Composables are the basic building blocks of Compose: they take inputs as parameters, can be called from other composables, and are previewed in the IDE without running the app. See the official [Compose tutorial](https://developer.android.com/develop/ui/compose/tutorial) for the full mental model.

The `"Hello Android!"` that appears on the device comes from the `Greeting("Android")` call inside `setContent` — the string `"Android"` is interpolated into `"Hello $name!"` inside the `Text` composable.

## Running the app

Connect a physical device with USB debugging enabled, or start an emulator from **Device Manager**, then click the **Run** ▶ button in the toolbar (shortcut: `Ctrl+R` on macOS, `Shift+F10` on Windows/Linux). Android Studio builds the APK, installs it on the selected device, and launches the activity. The screen shows "Hello Android!" on the default theme background.

## Changing the greeting

Edit the call site in `onCreate` to pass a different name:

```kotlin
Greeting("World")
```

Rerun the app and the screen now displays "Hello World!".

For an interactive preview without restarting the emulator, use the `GreetingPreview()` composable near the bottom of `MainActivity.kt` (not shown in the excerpt above). As in the codelab, update that existing function rather than adding a second function with the same name:

```kotlin
@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    GreetingCardTheme {
        Greeting("World")
    }
}
```

Switch the editor to **Split** or **Design** view (top-right of the file tab) to render the preview alongside the code. The preview updates when you change the composable, so you can iterate on layout and styling without redeploying.

## Next steps

- Continue with the rest of the official [Create your first Android app codelab](https://developer.android.com/codelabs/basic-android-kotlin-compose-first-app) to extend the screen with `Column`, fonts, and colors.
- Work through the full [Android Basics with Compose course](https://developer.android.com/courses/android-basics-compose/course) for state, navigation, lists, and data layers.
- For wiki context on the broader app structure, see [[Architecture-of-Android-Apps]] and [[Activity-Lifecycle]].
- For reference patterns in Compose itself (layouts, theming, state), the [official Compose samples](https://github.com/android/compose-samples) repository on GitHub is the canonical source.

## References

- [Create your first Android app — codelab](https://developer.android.com/codelabs/basic-android-kotlin-compose-first-app) — primary source for the template choice, default `MainActivity.kt` snippet, and "Hello Android!" greeting.
- [Compose tutorial](https://developer.android.com/develop/ui/compose/tutorial) — context on composable functions as Compose's basic building blocks.
- [Jetpack Compose quick start](https://developer.android.com/develop/ui/compose/setup) — new-project wizard settings (minimum API level selection) and the Kotlin-only requirement.
