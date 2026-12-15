The Android system shows an on-screen keyboard, known as a soft input method, when a text field in your UI receives focus. To provide the best user experience, you can specify characteristics about the type of input you expect (such as whether it's a phone number or email address) and how the input method should behave (such as whether it performs auto-correct for spelling mistakes).

## Displaying the Soft Keyboard

### Device Manager

By default, the emulator routes typing through your computer's hardware keyboard, so the soft keyboard may never appear on screen. If you want to test with the soft keyboard, open the Device Manager (`View => Tool Windows => Device Manager` with a project open, or **More Actions => Virtual Device Manager** from the Welcome screen), click the pencil (edit) icon for your virtual device, click **Show Advanced Settings**, and **uncheck** "Enable Keyboard Input" under the **Keyboard** heading. With hardware keyboard input disabled, the emulator shows the soft keyboard whenever a text field gains focus. Restart the emulator for the change to take effect. See the [managing AVDs guide](https://developer.android.com/studio/run/managing-avds) for the full list of AVD configuration properties.

## Showing Soft Keyboard Programmatically 

The following code will reveal the soft keyboard focused on a specified view:

```java
public void showSoftKeyboard(View view){
    if(view.requestFocus()){
        InputMethodManager imm = (InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
        imm.showSoftInput(view,InputMethodManager.SHOW_IMPLICIT);
    }
}
```

```kotlin
fun showSoftKeyboard(view: View) {
    if (view.requestFocus()) {
        val imm: InputMethodManager =
            getSystemService(Context.INPUT_METHOD_SERVICE) as InputMethodManager
        imm.showSoftInput(view, InputMethodManager.SHOW_IMPLICIT)
    }
}
```

`showSoftInput()` can be ignored if it runs before the window has focus (for example, directly in `onCreate()`). To show the keyboard reliably at that point, the [official keyboard visibility guide](https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/visibility) recommends `WindowInsetsControllerCompat`, whose call "is guaranteed to be scheduled after the window is focused" (here `editText` is the text field that should receive input, called from within the activity):

```java
editText.requestFocus();
WindowCompat.getInsetsController(getWindow(), editText).show(WindowInsetsCompat.Type.ime());
```

```kotlin
editText.requestFocus()
WindowCompat.getInsetsController(window, editText)!!.show(WindowInsetsCompat.Type.ime())
```

## Hiding the Soft Keyboard Programmatically

You can force Android to hide the virtual keyboard using the [InputMethodManager](https://developer.android.com/reference/android/view/inputmethod/InputMethodManager), calling [hideSoftInputFromWindow](https://developer.android.com/reference/android/view/inputmethod/InputMethodManager#hideSoftInputFromWindow%28android.os.IBinder,%20int%29), passing in the token of the window containing your edit field.

```java
public void hideSoftKeyboard(View view){
  InputMethodManager imm =(InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
  imm.hideSoftInputFromWindow(view.getWindowToken(), 0);
}
```

```kotlin
fun hideSoftKeyboard(view: View) {
    val imm =
        getSystemService(Context.INPUT_METHOD_SERVICE) as InputMethodManager
    imm.hideSoftInputFromWindow(view.windowToken, 0)
}
```

`hideSoftInputFromWindow()` hides the soft keyboard regardless of how it was requested. Use it judiciously: in most situations the system hides the keyboard automatically when the user finishes with the text field, and the [keyboard visibility guide](https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/visibility) warns that "closing the soft keyboard unexpectedly impairs the user experience."

## Adding a "Done" Key

In the keyboard, you can hide the "Next" key and add "Done" instead by adding the following to the `imeOptions` for the EditText view:

```xml
<EditText
  android:imeOptions="actionDone">
</EditText>
```

or programmatically:

```java
myEditText.setImeOptions(EditorInfo.IME_ACTION_DONE);
```

```kotlin
myEditText.setImeOptions(EditorInfo.IME_ACTION_DONE)
```

See the [EditText documentation](https://developer.android.com/reference/android/widget/TextView#attr_android%3aimeActionLabel) for a more detailed look at `imeOptions`.

## Configuring the Soft Keyboard Mode

The soft keyboard can be configured for each activity within the `AndroidManifest.xml` file using the [android:windowSoftInputMode](https://developer.android.com/guide/topics/manifest/activity-element#wsoft) attribute to adjust both default visibility and also how the keyboard affects the UI when displayed. 

### Showing the Keyboard when Activity Starts

Although Android gives focus to the first text field in your layout when the activity starts, it does not show the soft keyboard. To show the keyboard when your activity starts, add the [android:windowSoftInputMode](https://developer.android.com/guide/topics/manifest/activity-element#wsoft) attribute to the `<activity>` element with the `"stateVisible"` value within the Android manifest. Check out [this guide](https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/visibility#ShowOnStart) for more details. Within the `AndroidManifest.xml` file:

```xml
<activity
    android:name="com.example.myactivity"
    android:windowSoftInputMode="stateVisible" />
```

The options for the mode include two aspects: visibility of the keyboard and adjustment of the UI. Visibility options include `stateUnchanged`, `stateHidden`, `stateVisible` and [several others listed here](https://developer.android.com/guide/topics/manifest/activity-element#wsoft).

### Changing UI Reaction

The virtual keyboard reduces the amount of space available for your app's UI. We can also use this same `android:windowSoftInputMode` property within the `<activity>` node to change the way that the soft keyboard displays the view elements when appearing within the `AndroidManifest.xml` file:

```xml
<!-- Configures the UI to be resized to make room for the keyboard -->
<activity
    android:name="com.example.myactivity"
    android:windowSoftInputMode="adjustResize" />
```

The options for the mode include two aspects: visibility and adjustment. Adjustment options include `adjustResize`, `adjustPan`, and `adjustUnspecified` and are [listed in full here](https://developer.android.com/guide/topics/manifest/activity-element#wsoft). Both visibility and adjustment can be combined with:

```xml
<!-- Configures the keyboard to be visible right away and for UI to be resized when shown -->
<activity
    android:name="com.example.myactivity"
    android:windowSoftInputMode="stateVisible|adjustResize" />
```

See the guide on [keyboard visibility](https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/visibility) for more details.

#### Edge-to-edge apps and keyboard insets

For apps whose `targetSdkVersion` is 35 or higher, when running on Android 15 (API level 35) or higher, the app is [displayed edge-to-edge](https://developer.android.com/develop/ui/views/layout/edge-to-edge): the window draws behind the system bars, and you must handle window insets so that system UI doesn't obscure your views. The on-screen keyboard is reported to your app as an inset of type `WindowInsetsCompat.Type.ime()`. The [software keyboard guide](https://developer.android.com/develop/ui/views/layout/sw-keyboard) shows how to observe the keyboard's visibility and height with `ViewCompat.setOnApplyWindowInsetsListener`, and recommends setting `android:windowSoftInputMode="adjustResize"` on the activity for the best backward compatibility. You can then use the reported height, for example, to pad the bottom of your content so that it stays above the keyboard:

```java
ViewCompat.setOnApplyWindowInsetsListener(view, (v, insets) -> {
  boolean imeVisible = insets.isVisible(WindowInsetsCompat.Type.ime());
  int imeHeight = insets.getInsets(WindowInsetsCompat.Type.ime()).bottom;
  return insets;
});
```

```kotlin
ViewCompat.setOnApplyWindowInsetsListener(view) { _, insets ->
  val imeVisible = insets.isVisible(WindowInsetsCompat.Type.ime())
  val imeHeight = insets.getInsets(WindowInsetsCompat.Type.ime()).bottom
  insets
}
```

## Troubleshooting

### Toolbar Height Expands on UI Resize

To avoid incorrect `Toolbar` height calculations, you can add `android:fitsSystemWindows="true"` ([learn more](https://medium.com/google-developers/why-would-i-want-to-fitssystemwindows-4e26d9ce1eec)) to the parent layout of the `Toolbar`. In many cases, this should resolve the issue.  

## References

 * <https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/style>
 * <https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/navigation>
 * <https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/commands>
 * <https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/visibility>
