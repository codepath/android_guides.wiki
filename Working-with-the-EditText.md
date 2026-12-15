## Overview

The [EditText](http://developer.android.com/reference/android/widget/EditText.html) is the standard text entry widget in Android apps. If the user needs to enter text into an app, this is the primary way for them to do that. 

![EditText](https://i.imgur.com/W3tEdH0.png)

There are many important properties that can be set to customize the behavior of an `EditText`. Several of these are listed below. Check out the [official input-method guide](https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/style) for even more input field details.

> **Note:** This guide covers the View-based `EditText` widget. If your app uses Jetpack Compose, the modern equivalents are the [`TextField` and `OutlinedTextField`](https://developer.android.com/develop/ui/compose/text/user-input) composables.

## Usage

An `EditText` is added to a layout with all default behaviors with the following XML:

```xml
<EditText
    android:id="@+id/et_simple"
    android:layout_height="wrap_content"
    android:layout_width="match_parent">
</EditText>
```

Note that an [EditText](http://developer.android.com/reference/android/widget/EditText.html) is simply a thin extension of the [[TextView|Working-with-the-TextView]] and inherits all of the same properties.

### Retrieving the Value

Getting the value of the text entered into an EditText is as follows:

```java
EditText simpleEditText = findViewById(R.id.et_simple);
String strValue = simpleEditText.getText().toString();
```

```kotlin
val simpleEditText = findViewById<EditText>(R.id.et_simple)
val strValue = simpleEditText.text.toString()
```

Note that `findViewById` no longer requires a cast — it has been generically typed since API level 26. In production code, prefer [view binding](https://developer.android.com/topic/libraries/view-binding), which replaces `findViewById` lookups entirely with a generated type-safe binding class.

### Customizing the Input Type

By default, any text contents within an EditText control is displayed as plain text. By setting `inputType`, we can facilitate input of different types of information, like phone numbers and passwords:

```xml
<EditText
    ...
    android:inputType="phone">
</EditText>
```

Most common input types include: 

| Type               | Description                    |
| -------------      |:-------------:                 |
| textUri            | Text that will be used as a URI                   |
| textEmailAddress   | Text that will be used as an e-mail address       |
| textPersonName     | Text that is the name of a person                 |
| textPassword       | Text that is a password that should be obscured   |
| textVisiblePassword| Text that is a password that should be visible to the user |
| number             | A numeric only field                              |
| phone              | For entering a phone number                       |
| date               | For entering a date                               |
| time               | For entering a time                               |
| textMultiLine      | Allow multiple lines of text in the field         |

You can set multiple inputType attributes if needed (separated by '|')

```xml
<EditText
  android:inputType="textCapSentences|textMultiLine"
/>
```

You can see a list of [all available input types here](http://developer.android.com/reference/android/widget/TextView.html#attr_android:inputType).

### Further Entry Customization

We might want to limit the entry to a single-line of text (avoid newlines):

```xml
<EditText
  android:maxLines="1"
  android:lines="1"
/>
```

You can limit the characters that can be entered into a field using the digits attribute:

```xml
<EditText
  android:inputType="number"
  android:digits="01"
/>
```

This would restrict the digits entered to just "0" and "1". We might want to limit the total number of characters with:

```xml
<EditText
  android:maxLength="5"
/>
```

Using these properties we can define the expected input behavior for text fields.

### Adjusting Colors

You can adjust the highlight background color of selected text within an `EditText` with the `android:textColorHighlight` property:

```xml
<EditText
    android:textColorHighlight="#7cff88"
/>
```

with a result such as this:

<img src="https://i.imgur.com/cbfm3Fb.png" width="315" />

### Displaying Placeholder Hints

You may want to set the hint for the EditText control to prompt a user for specific input with:

```xml
<EditText
    ...
    android:hint="@string/my_hint">
</EditText>
```

which results in:

![Hints](https://i.imgur.com/b0kKM7g.png)

### Changing the bottom line color

<img src="https://imgur.com/XUWKoju.png"/>

Assuming you are using the AppCompat library, you can override the styles `colorControlNormal`, `colorControlActivated`, and `colorControlHighlight`:

```xml
<style name="Theme.App.Base" parent="Theme.AppCompat.Light.DarkActionBar">
    <item name="colorControlNormal">#d32f2f</item>
    <item name="colorControlActivated">#ff5722</item>
    <item name="colorControlHighlight">#f44336</item>
</style>
```

If you do not see these styles applied within a DialogFragment, there is a [known bug](https://code.google.com/p/android/issues/detail?id=169760#c1) when using the LayoutInflater passed into the [onCreateView()](http://developer.android.com/reference/android/app/Fragment.html#onCreateView(android.view.LayoutInflater, android.view.ViewGroup, android.os.Bundle)) method. 

The issue has already been fixed in the AppCompat v23 library.  See this [[guide|Migrating-to-the-AppCompat-Library#overview]] about how to upgrade. Another temporary workaround is to use the Activity's layout inflater instead of the one passed into the `onCreateView()` method. Pass `false` for `attachToRoot`: with a non-null `container`, the two-argument [`inflate()`](https://developer.android.com/reference/android/view/LayoutInflater) returns the container itself rather than the inflated layout.

```java
  public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        View view = getActivity().getLayoutInflater().inflate(R.layout.dialog_fragment, container, false);
        return view;
  }
```

### Listening for EditText Input

Check out the [[basic event listeners|Basic-Event-Listeners#edittext-common-listeners]] cliffnotes for a look at how to listen for changes to an EditText and perform an action when those changes occur.


### Displaying Floating Label Feedback

Traditionally, the `EditText` hides the `hint` message (explained above) after the user starts typing. In addition, any validation error messages had to be managed manually by the developer. 

<img src="https://i.imgur.com/UM7NmiK.gif" alt="floating" width="400" />

The [[design support library|Design-Support-Library]] (now folded into the [`com.google.android.material`](https://developer.android.com/jetpack/androidx/releases/material) artifact) introduced `TextInputLayout` in 22.2.0 at Google I/O 2015. It is available on any device the library supports — the current Material Components for Android 1.14.0 release [requires `minSdkVersion 23`](https://github.com/material-components/material-components-android/releases/tag/1.14.0), but you do not need to target a recent compile SDK to adopt it. To set up a floating label that also displays hints and error messages, first wrap the `EditText` in a `TextInputLayout`:

```xml
<com.google.android.material.textfield.TextInputLayout
    android:id="@+id/username_text_input_layout"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <EditText
        android:id="@+id/etUsername"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:layout_centerVertical="true"
        android:ems="10"
        android:hint="Username" />

</com.google.android.material.textfield.TextInputLayout>
```

Now the hint will automatically begin to float once the `EditText` takes focus as shown below:

<img src="https://i.imgur.com/S456c0X.gif" alt="floating" width="400" /> 

We can also use the `TextInputLayout` to display error messages using the `setError` and `setErrorEnabled` properties in the activity at runtime:

```java
private void setupFloatingLabelError() {
    final TextInputLayout floatingUsernameLabel = findViewById(R.id.username_text_input_layout);
    floatingUsernameLabel.getEditText().addTextChangedListener(new TextWatcher() {
        @Override
        public void onTextChanged(CharSequence text, int start, int before, int count) {
            if (text.length() > 0 && text.length() <= 4) {
                floatingUsernameLabel.setError(getString(R.string.username_required));
                floatingUsernameLabel.setErrorEnabled(true);
            } else {
                floatingUsernameLabel.setErrorEnabled(false);
            }
        }

        @Override
        public void beforeTextChanged(CharSequence s, int start, int count, int after) {
        }

        @Override
        public void afterTextChanged(Editable s) {
        }
    });
}
```

```kotlin
private fun setupFloatingLabelError() {
    val floatingUsernameLabel = findViewById<TextInputLayout>(R.id.username_text_input_layout)
    floatingUsernameLabel.editText?.addTextChangedListener(object : TextWatcher {
        override fun onTextChanged(text: CharSequence, start: Int, before: Int, count: Int) {
            if (text.isNotEmpty() && text.length <= 4) {
                floatingUsernameLabel.error = getString(R.string.username_required)
                floatingUsernameLabel.isErrorEnabled = true
            } else {
                floatingUsernameLabel.isErrorEnabled = false
            }
        }

        override fun beforeTextChanged(s: CharSequence, start: Int, count: Int, after: Int) {}

        override fun afterTextChanged(s: Editable) {}
    })
}
```

Here we use the `addTextChangedListener` to watch as the value changes to determine when to display the error message or revert to the hint.

### Adding Character Counting

`TextInputLayout` can expose a character counter for an `EditText` defined within it.  The counter will be rendered below the `EditText` and can change colors of both the line and character counter if the maximum number of characters has been exceeded:

<img src="https://imgur.com/eEYwIO3.png"/>

The `TextInputLayout` simply needs to define `app:counterEnabled` and `app:counterMaxLength` in the XML attributes.  These settings can also be defined dynamically through `setCounterEnabled()` and `setCounterMaxLength()`:

```xml
<com.google.android.material.textfield.TextInputLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:counterEnabled="true"
    app:counterMaxLength="10"
    app:counterTextAppearance="@style/counterText"
    app:counterOverflowTextAppearance="@style/counterOverride">
    <EditText
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"
       android:layout_centerHorizontal="true"
       android:layout_centerVertical="true"
       android:ems="10"
       android:hint="Username" />
</com.google.android.material.textfield.TextInputLayout>
```

### Adding Password Visibility Toggles

<img src="https://imgur.com/33oQgLr.png"/>

If you use an `EditText` with an input password type, you can also enable an icon that can show or hide the entire text by setting `app:endIconMode="password_toggle"` on the surrounding `TextInputLayout`. You can change the default eye icon with `app:endIconDrawable` or recolor it with `app:endIconTint`. The older `app:passwordToggleEnabled` / `app:passwordToggleDrawable` / `app:passwordToggleTint` attributes still compile but are deprecated in favor of the unified end-icon API; see the [Material Components TextField docs](https://github.com/material-components/material-components-android/blob/master/docs/components/TextField.md) and the [`TextInputLayout` reference](https://developer.android.com/reference/com/google/android/material/textfield/TextInputLayout) for more details.

```xml
<com.google.android.material.textfield.TextInputLayout
        android:id="@+id/username_text_input_layout"
        app:endIconMode="password_toggle"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <com.google.android.material.textfield.TextInputEditText
            android:id="@+id/etUsername"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_centerHorizontal="true"
            android:layout_centerVertical="true"
            android:ems="10"
            android:inputType="textPassword"
            android:hint="Username" />

    </com.google.android.material.textfield.TextInputLayout>
```

### Styling TextInputLayout

Make sure you have the `app` namespace (`xmlns:app="http://schemas.android.com/apk/res-auto"`) defined in your outer layout.  You can type `appNS` as a shortcut in Android Studio to be declared.

The hint text can be styled by defining `app:hintTextAppearance`, and the error text can be changed with `app:errorTextAppearance`.  The counter text and overflow text can also have their own text styles by defining `app:counterTextAppearance` and `app:counterOverflowTextAppearance`.  We can use `textColor`, `textSize`, and `fontFamily` to help change the color, size, or font (place inside styles.xml):

```xml
<style name="counterText">
  <item name="android:textColor">#aa5353cc</item>
</style>

<style name="counterOverride">
  <item name="android:textColor">#ff0000</item>
</style>
```

### Providing Auto-complete

Check out the [official text fields](http://developer.android.com/guide/topics/ui/controls/text.html#AutoComplete) guide for a step-by-step on how to setup autocomplete for the entry.


## References

* <http://developer.android.com/guide/topics/ui/controls/text.html>
* <http://code.tutsplus.com/tutorials/android-user-interface-design-edittext-controls--mobile-7183>
* <http://www.codeofaninja.com/2012/01/android-edittext-example.html>
* <http://www.tutorialspoint.com/android/android_edittext_control.htm>
* <http://developer.android.com/reference/android/widget/EditText.html>
* <https://android-developers.googleblog.com/2015/10/android-support-library-231.html>
