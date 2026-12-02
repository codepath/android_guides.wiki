Let's take a look at the most common implicit intents such as making a phone call, launching a web address, sending an email, etc.

> **Note (Android 11+ package visibility):** if your app targets Android 11 (API level 30) or higher, the system [filters which other apps your app can see](https://developer.android.com/training/package-visibility) by default. The `resolveActivity()` checks shown throughout this page can therefore return `null` even when a matching app is installed, unless your manifest declares a [`<queries>` element](https://developer.android.com/guide/topics/manifest/queries-element) listing the intents you send (some intents, such as ones handled by the system, are visible automatically). If one of these checks unexpectedly fails on Android 11+, add the corresponding intent to your `<queries>` declaration.

## Phone Call

Permissions:

```xml
<uses-permission android:name="android.permission.CALL_PHONE" />
```

Intent:

```java
Intent callIntent = new Intent(Intent.ACTION_CALL);
callIntent.setData(Uri.parse("tel:0377778888"));
if (callIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(callIntent);
}
```
```kotlin
val callIntent = Intent(Intent.ACTION_CALL)
callIntent.data = Uri.parse("tel:0377778888")
if (callIntent.resolveActivity(packageManager) != null) {
    startActivity(callIntent)
}
```

`CALL_PHONE` is a runtime permission: per the [`Intent.ACTION_CALL`](https://developer.android.com/reference/android/content/Intent#ACTION_CALL) reference, if your app targets Android 6.0 (API level 23) or higher and declares `CALL_PHONE` but the permission has not been granted, using this action results in a `SecurityException`. [Request the permission at runtime](https://developer.android.com/training/permissions/requesting) before sending the intent. The same reference notes that "most applications should use the" `ACTION_DIAL` action instead, which shows a UI with the number being dialed, "allowing the user to explicitly initiate the call":

```java
Intent dialIntent = new Intent(Intent.ACTION_DIAL, Uri.parse("tel:0377778888"));
if (dialIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(dialIntent);
}
```
```kotlin
val dialIntent = Intent(Intent.ACTION_DIAL, Uri.parse("tel:0377778888"))
if (dialIntent.resolveActivity(packageManager) != null) {
    startActivity(dialIntent)
}
```

> **Caution** It's possible that a user won't have any apps that handle the implicit intent you send to *startActivity()*. If that happens, the call will fail and your app will crash. To verify that an activity will receive the intent, call *resolveActivity()* on your *Intent* object. If the result is non-null, then there is at least one app that can handle the intent and it's safe to call *startActivity()*. If the result is null, you should not use the intent and, if possible, you should disable the feature that issues the intent.

## Send Email (to Phone Email Client)

Compose an email in the phone email client. An `ACTION_SEND` intent with a `text/plain` type is offered to every app that accepts shared text, so the [common intents guide](https://developer.android.com/guide/components/intents-common#Email) recommends `ACTION_SENDTO` with a `mailto:` data URI when you want the intent "handled only by an email app, and not a text messaging or social app":

```java
Intent intent = new Intent(Intent.ACTION_SENDTO);
intent.setData(Uri.parse("mailto:")); // Only email apps handle this.
intent.putExtra(Intent.EXTRA_EMAIL, new String[] { "some@email.address" });
intent.putExtra(Intent.EXTRA_SUBJECT, "subject");
intent.putExtra(Intent.EXTRA_TEXT, "mail body");
if (intent.resolveActivity(getPackageManager()) != null) {
    startActivity(intent);
}
```
```kotlin
val intent = Intent(Intent.ACTION_SENDTO).apply {
    data = Uri.parse("mailto:") // Only email apps handle this.
    putExtra(Intent.EXTRA_EMAIL, arrayOf("some@email.address"))
    putExtra(Intent.EXTRA_SUBJECT, "subject")
    putExtra(Intent.EXTRA_TEXT, "mail body")
}
if (intent.resolveActivity(packageManager) != null) {
    startActivity(intent)
}
```

## Send Email (to Gmail)

Gmail does not examine the extra Intent fields, so in order to use this intent, you need to use the `Intent.ACTION_SENDTO` and pass a `mailto:` URI with the subject and body URL encoded.

```java
String uriText =
    "mailto:youremail@gmail.com" + 
    "?subject=" + Uri.encode("some subject text here") + 
    "&body=" + Uri.encode("some text here");

Uri uri = Uri.parse(uriText);

Intent sendIntent = new Intent(Intent.ACTION_SENDTO);
sendIntent.setData(uri);
if (sendIntent.resolveActivity(getPackageManager()) != null) {
   startActivity(Intent.createChooser(sendIntent, "Send email")); 
}
```
```kotlin
val uriText = "mailto:youremail@gmail.com" +
        "?subject=" + Uri.encode("some subject text here") +
        "&body=" + Uri.encode("some text here")

val uri = Uri.parse(uriText)

val sendIntent = Intent(Intent.ACTION_SENDTO)
sendIntent.data = uri
if (sendIntent.resolveActivity(packageManager) != null) {
    startActivity(Intent.createChooser(sendIntent, "Send email"))
}
```

## Launch Website

Launch a website in the phone browser:

```java
Intent browserIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("https://www.google.com"));
if (browserIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(browserIntent);
}
```
```kotlin
val browserIntent = Intent(Intent.ACTION_VIEW, Uri.parse("https://www.google.com"))
if (browserIntent.resolveActivity(packageManager) != null) {
    startActivity(browserIntent)
}
```

You can also launch a Chrome Custom Tab from your app.  Take a look at [[this guide|Chrome-Custom-Tabs#setup]] for how to launch this implicit intent.

## Open Google Play Store

Open app page on Google Play:

```java
Intent intent = new Intent(Intent.ACTION_VIEW, 
  Uri.parse("market://details?id=" + context.getPackageName()));
if (intent.resolveActivity(getPackageManager()) != null) {
    startActivity(intent);
}
```
```kotlin
val intent = Intent(
    Intent.ACTION_VIEW,
    Uri.parse("market://details?id=" + this.packageName)
)
if (intent.resolveActivity(packageManager) != null) {
    startActivity(intent)
}
```

## Compose SMS

```java
Intent intent = new Intent(Intent.ACTION_SENDTO);
intent.setData(Uri.parse("smsto:" + to));
intent.putExtra("sms_body", message);
if (intent.resolveActivity(getPackageManager()) != null) {
    startActivity(intent);
}
```
```kotlin
val intent = Intent(Intent.ACTION_SENDTO).apply {
    data = Uri.parse("smsto:$to")
    putExtra("sms_body", message)
}
if (intent.resolveActivity(packageManager) != null) {
    startActivity(intent)
}
```

## Google Maps
 
Show location in maps application:

```java
Intent intent = new Intent();
intent.setAction(Intent.ACTION_VIEW);
String data = String.format("geo:%s,%s", latitude, longitude);
if (zoomLevel != null) {
    data = String.format("%s?z=%s", data, zoomLevel);
}
intent.setData(Uri.parse(data));
if (intent.resolveActivity(getPackageManager()) != null) {
    startActivity(intent);
}
```
```kotlin
val intent = Intent()
intent.action = Intent.ACTION_VIEW
var data = String.format("geo:%s,%s", latitude, longitude)
if (zoomLevel != null) {
    data = String.format("%s?z=%s", data, zoomLevel)
}
intent.data = Uri.parse(data)
if (intent.resolveActivity(packageManager) != null) {
    startActivity(intent)
}
```

## Capture Photo

```java
// Wrap the output file in a content:// URI — a raw file:// URI from
// `Uri.fromFile(...)` throws `FileUriExposedException` on Android 7.0+ (API 24+).
// Requires the FileProvider declared in the manifest
// (see [[Sharing-Content-with-Intents#sharing-files-with-a-fileprovider]]).
Uri uri = FileProvider.getUriForFile(this,
        getApplicationContext().getPackageName() + ".fileprovider",
        new File(file));
Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
intent.putExtra(MediaStore.EXTRA_OUTPUT, uri);
if (intent.resolveActivity(getPackageManager()) != null) {
    startActivity(intent);
}
```
```kotlin
// Wrap the output file in a content:// URI — a raw file:// URI from
// `Uri.fromFile(...)` throws `FileUriExposedException` on Android 7.0+ (API 24+).
// Requires the FileProvider declared in the manifest
// (see [[Sharing-Content-with-Intents#sharing-files-with-a-fileprovider]]).
val uri = FileProvider.getUriForFile(
    this,
    "${applicationContext.packageName}.fileprovider",
    File(file)
)
val intent = Intent(MediaStore.ACTION_IMAGE_CAPTURE)
intent.putExtra(MediaStore.EXTRA_OUTPUT, uri)
if (intent.resolveActivity(packageManager) != null) {
    startActivity(intent)
}
```

## Sharing Content

Images or binary data:

```java
// `EXTRA_STREAM` expects a `Uri` value, not a `String`.
// `Uri.fromFile(...)` of a path in your app's private storage will throw
// `FileUriExposedException` on Android 7.0+ (API 24+) and the receiving app
// has no permission to read it anyway, so wrap the file with a `FileProvider`
// (see [[Sharing-Content-with-Intents#sharing-files-with-a-fileprovider]]).
Intent sharingIntent = new Intent(Intent.ACTION_SEND);
sharingIntent.setType("image/jpeg");
Uri uri = FileProvider.getUriForFile(this,
        getApplicationContext().getPackageName() + ".fileprovider",
        new File(getFilesDir(), "foo.jpg"));
sharingIntent.putExtra(Intent.EXTRA_STREAM, uri);
sharingIntent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
if (sharingIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(Intent.createChooser(sharingIntent, "Share image using"));
}
```
```kotlin
val sharingIntent = Intent(Intent.ACTION_SEND).apply {
    type = "image/jpeg"
    val uri = FileProvider.getUriForFile(
        this@MainActivity,
        "${applicationContext.packageName}.fileprovider",
        File(filesDir, "foo.jpg")
    )
    putExtra(Intent.EXTRA_STREAM, uri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
}
if (sharingIntent.resolveActivity(packageManager) != null) {
    startActivity(Intent.createChooser(sharingIntent, "Share image using"))
}
```

or HTML:

```java
Intent sharingIntent = new Intent(Intent.ACTION_SEND);
sharingIntent.setType("text/html");
sharingIntent.putExtra(android.content.Intent.EXTRA_TEXT, HtmlCompat.fromHtml(
    "<p>This is the text shared.</p>", 
    HtmlCompat.FROM_HTML_MODE_LEGACY
));
if (sharingIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(Intent.createChooser(sharingIntent,"Share using"));
}
```
```kotlin
val sharingIntent = Intent(Intent.ACTION_SEND)
sharingIntent.type = "text/html"
sharingIntent.putExtra(Intent.EXTRA_TEXT, HtmlCompat.fromHtml(
    "<p>This is the text shared.</p>",
    HtmlCompat.FROM_HTML_MODE_LEGACY
))
if (sharingIntent.resolveActivity(packageManager) != null) {
    startActivity(Intent.createChooser(sharingIntent, "Share using"))
}
```
