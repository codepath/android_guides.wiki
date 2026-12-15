## Overview

If you want to deliver a web application (or just a web page) as a part of a client application, you can do it using [WebView](https://developer.android.com/reference/android/webkit/WebView.html). The `WebView` class is an extension of Android's `View` class that allows you to display web pages as a part of your activity layout. Since Android 5.0 (Lollipop), WebView has been an updatable system component whose implementation is distributed as a separate APK (the "WebView provider"), so it is updated independently of the Android OS version, according to the Chromium project's [WebView providers documentation](https://chromium.googlesource.com/chromium/src/+/main/android_webview/docs/webview-providers.md).

This document shows you how to get started with WebView and how to do some additional things, such as handle page navigation and bind JavaScript from your web page to client-side code in your Android application. See [the official WebView](https://developer.android.com/guide/webapps/webview.html) docs for a more detailed look.

An alternative for using WebViews is [Chrome Custom Tabs](https://developer.chrome.com/multidevice/android/customtabs), which provides more flexibility in terms of customizing the toolbar, adding animations, or warming up the browser ahead of time.  Chrome Custom Tabs only works if Chrome on Android is installed on the browser.  For more information, see this [[guide|Chrome-Custom-Tabs]].

## Usage

### Load External Pages

To get Internet access, request the INTERNET permission in your manifest file. For example:

```xml
<manifest ... >
    <uses-permission android:name="android.permission.INTERNET" />
    ...
</manifest>
```

To add a `WebView` to your Application, simply include the `<WebView>` element in your activity layout:

```xml
<?xml version="1.0" encoding="utf-8"?>
<WebView  xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/webview"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
/>
```

First, we need to configure the `WebView` to behave with reasonable defaults using [WebSettings](https://developer.android.com/reference/android/webkit/WebSettings.html) and creating a [WebViewClient](https://developer.android.com/reference/android/webkit/WebViewClient.html):

```java
public class MainActivity extends Activity {
   private WebView myWebView;

   @Override		
   protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      setContentView(R.layout.activity_main);
      myWebView = (WebView) findViewById(R.id.webview);
      // Configure related browser settings
      myWebView.getSettings().setLoadsImagesAutomatically(true);
      myWebView.getSettings().setJavaScriptEnabled(true);
      myWebView.setScrollBarStyle(View.SCROLLBARS_INSIDE_OVERLAY);
      // Configure the client to use when opening URLs
      myWebView.setWebViewClient(new WebViewClient());
      // Load the initial URL
      myWebView.loadUrl("https://www.example.com");
   }
}
```

```kotlin
class MainActivity : Activity() {
    private lateinit var myWebView: WebView
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        myWebView = findViewById<WebView>(R.id.webview)

        myWebView.apply {
            // Configure related browser settings
            this.settings.loadsImagesAutomatically = true
            this.settings.javaScriptEnabled = true
            myWebView.scrollBarStyle = View.SCROLLBARS_INSIDE_OVERLAY
            // Configure the client to use when opening URLs
            myWebView.webViewClient = WebViewClient()
            // Load the initial URL
            myWebView.loadUrl("https://www.example.com")
        }
    }
}
```

You can attach javascript functions and use them within the mobile webpages as described [here in the official docs](https://developer.android.com/guide/webapps/webview.html#UsingJavaScript).

#### Handling responsive layouts

By default, the `WebView` does not account for the default scale size if HTML pages include [viewport](https://www.w3schools.com/css/css_rwd_viewport.asp) metadata. If you wish to enable the page to load with responsive layouts, you need to set it explicitly:

```java
// Enable responsive layout
myWebView.getSettings().setUseWideViewPort(true);
// Zoom out if the content width is greater than the width of the viewport
myWebView.getSettings().setLoadWithOverviewMode(true);
```

```kotlin
// Enable responsive layout
myWebView.getSettings().setUseWideViewPort(true)
// Zoom out if the content width is greater than the width of the viewport
myWebView.getSettings().setLoadWithOverviewMode(true)
```

You can also enable the ability to zoom-in controls on the page:

```java
myWebView.getSettings().setSupportZoom(true);
myWebView.getSettings().setBuiltInZoomControls(true); // allow pinch to zoom
myWebView.getSettings().setDisplayZoomControls(false); // disable the default zoom controls on the page
```

```kotlin
myWebView.getSettings().setSupportZoom(true)
myWebView.getSettings().setBuiltInZoomControls(true) // allow pinch to zoom
myWebView.getSettings().setDisplayZoomControls(false) // disable the default zoom controls on the page
```

### Loading Local Pages

In case you want to store a copy of a webpage locally to be loaded into a `WebView`, you can put it in the android `assets` folder. If you do not find one under your `main/` directory, then you can create one. Place the html, css, js, etc in this folder. 

For example, say I wanted to load a page entitled `index.html`. I would create my file under `{ProjectName}/app/src/main/assets/index.html`

then, in your activity or fragment you can use the code

```java
public class MainActivity extends Activity {
   private WebView myWebView;

   @Override		
   protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      setContentView(R.layout.activity_main);
      myWebView = (WebView) findViewById(R.id.webview);
      myWebView.getSettings().setJavaScriptEnabled(true);
      myWebView.setWebViewClient(new WebViewClient());
      String path = Uri.parse("file:///android_asset/index.html").toString();
      myWebView.loadUrl(path);
   }
}
```

```kotlin
class MainActivity : Activity() {
    private lateinit var myWebView: WebView
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        myWebView = findViewById<WebView>(R.id.webview)
        myWebView.settings.javaScriptEnabled = true
        myWebView.webViewClient = WebViewClient()
        val path: String = Uri.parse("file:///android_asset/index.html").toString()
        myWebView.loadUrl(path)
    }
}
```

#### Displaying a progress indicator while a page loads

> **Note:** Earlier versions of this guide showed a modal `ProgressDialog` here, but `ProgressDialog` has been [deprecated since API level 26](https://developer.android.com/reference/android/app/ProgressDialog) — the official recommendation is to use a progress indicator such as [`ProgressBar`](https://developer.android.com/reference/android/widget/ProgressBar) inline in your layout instead of blocking the user with a dialog.

Add a horizontal `ProgressBar` above the `WebView` in your layout:

```xml
<ProgressBar
    android:id="@+id/progressBar"
    style="?android:attr/progressBarStyleHorizontal"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:max="100" />
```

Then drive it from [`WebChromeClient.onProgressChanged`](https://developer.android.com/reference/android/webkit/WebChromeClient#onProgressChanged(android.webkit.WebView,%20int)), which reports the current page-load progress as an integer between 0 and 100:

```java
ProgressBar progressBar = findViewById(R.id.progressBar);
myWebView.setWebChromeClient(new WebChromeClient() {
    @Override
    public void onProgressChanged(WebView view, int newProgress) {
        super.onProgressChanged(view, newProgress);
        progressBar.setProgress(newProgress);
        // Hide the bar once the page has fully loaded
        progressBar.setVisibility(newProgress == 100 ? View.GONE : View.VISIBLE);
    }
});
```

```kotlin
val progressBar = findViewById<ProgressBar>(R.id.progressBar)
myWebView.webChromeClient = object : WebChromeClient() {
    override fun onProgressChanged(view: WebView, newProgress: Int) {
        super.onProgressChanged(view, newProgress)
        progressBar.progress = newProgress
        // Hide the bar once the page has fully loaded
        progressBar.visibility = if (newProgress == 100) View.GONE else View.VISIBLE
    }
}
```

Note that setting a `WebChromeClient` is independent of the `WebViewClient` configured earlier — the two can be used together.

### Sharing cookies between WebViews and networking clients

WebViews currently use their own cookie manager, which means that any network requests you make outside of these web views are usually stored separately.  This can cause problems when trying to retain the same cookies (i.e. for authentication or cross-site script forgery (CSRF) headers).  The simplest approach as proposed in this [Stack Overflow article](https://stackoverflow.com/questions/18057624/two-way-sync-for-cookies-between-httpurlconnection-java-net-cookiemanager-and) is to implement a cookie handler that forwards all requests to the WebView cookie store.  See this [gist](https://gist.github.com/rogerhu/5e2fa5725487d3ce0529) for an example.
 
## References

* <https://developer.android.com/develop/ui/views/layout/webapps/webview>
* <https://developer.android.com/develop/ui/views/layout/webapps/best-practices>
* <https://developer.android.com/reference/android/webkit/WebViewClient>
* <https://developer.android.com/reference/android/webkit/WebChromeClient>