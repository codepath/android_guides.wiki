## Overview

OkHttp is a third-party library developed by Square for sending and receiving HTTP-based network requests.  It is built on top of the [Okio](https://lysine.dev/okio/) library, which tries to be more efficient about reading and writing data than
the standard Java I/O libraries by creating a [shared memory pool](https://www.youtube.com/watch?v=WvyScM_S88c&feature=youtu.be).  It is also the underlying library for [[Retrofit|Consuming-APIs-with-Retrofit]] library that provides type safety for consuming REST-based APIs.

The OkHttp library actually provides an [implementation](https://github.com/lysine-dev/okhttp/blob/parent-2.7.5/okhttp-urlconnection/src/main/java/com/squareup/okhttp/internal/huc/HttpURLConnectionImpl.java) of the abstract [HttpURLConnection](https://developer.android.com/reference/java/net/HttpURLConnection)
class, which Android 4.4 and later versions now use.  Therefore, when using the manual approach described in this [[section|Sending-and-Managing-Network-Requests#sending-an-http-request-the-hard-way]] of the guide, the underlying `HttpUrlConnection` class may be leveraging code from the OkHttp library. However, there is a separate API provided by OkHttp that makes it easier to send and receive network requests, which is described in this guide.  

In addition, [OkHttp v2.4](https://lysine.dev/okhttp/changelogs/changelog_2x/#version-240-rc1) also provides a more updated way of managing URLs internally.  Instead of the `java.net.URL`, `java.net.URI`, or `android.net.Uri` classes, it provides a new `HttpUrl` class that makes it easier to get an HTTP port, parse URLs, and canonicalize URL strings.

## Setup

Make sure to enable the use of the Internet permission in your `AndroidManifest.xml` file:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Simply add this line to your `app/build.gradle` file:

```gradle
dependencies {
  implementation 'com.squareup.okhttp3:okhttp:5.3.2'
}
```

**Note**: If you are upgrading from an older version of OkHttp, your imports will also need to be changed from `import com.squareup.okhttp.XXXX` to `import okhttp3.XXXX`.

**Note**: If you are still using [Picasso](https://github.com/square/picasso) and want it to share an `OkHttpClient`, no extra artifact is needed on modern versions. Picasso has shipped a built-in `com.squareup.picasso.OkHttp3Downloader` since [version 2.71828](https://github.com/square/picasso/releases/tag/2.71828) (released 2018-03-07); the latest published release is [2.8](https://github.com/square/picasso/releases/tag/2.8) (2020-08-10). Wrap the client when building the singleton `Picasso` instance:

```java
// Singleton OkHttpClient and Picasso instance
OkHttpClient client = new OkHttpClient();
Picasso picasso = new Picasso.Builder(context)
    .downloader(new com.squareup.picasso.OkHttp3Downloader(client))
    .build();
```

The older standalone [`com.jakewharton.picasso:picasso2-okhttp3-downloader:1.1.0`](https://github.com/JakeWharton/picasso2-okhttp3-downloader) artifact is only required for Picasso 2.5.2 and earlier — its README states "Use only with Picasso 2.5.2 or lower. In Picasso 2.71828 and higher, there's now built-in equivalent `com.squareup.picasso.OkHttp3Downloader`," and the repository has since been archived. Do not add it alongside Picasso 2.71828+.

As of OkHttp 3, it is recommended you declare the `OkHttpClient` as a singleton because OkHttp 3 no longer relies on a global connection pool; see the [3.0 changelog](https://lysine.dev/okhttp/changelogs/changelog_3x/#version-300) for details.

**Note**: Square's Picasso README marks the library as deprecated and recommends [Coil](https://coil-kt.github.io/coil/) for new projects. If you are starting a new image-loading integration, prefer Coil (which speaks OkHttp natively via `coil-network-okhttp`) over wiring Picasso to OkHttp3 yourself.

## Sending and Receiving Network Requests

First, we must instantiate an OkHttpClient and create a `Request` object.  

```java
// should be a singleton
OkHttpClient client = new OkHttpClient();

Request request = new Request.Builder()
                     .url("https://publicobject.com/helloworld.txt")
                     .build();
```



If there are any query parameters that need to be added, the `HttpUrl` class provided by OkHttp can be leveraged to construct the URL:

```java
HttpUrl.Builder urlBuilder = HttpUrl.parse("https://ajax.googleapis.com/ajax/services/search/images").newBuilder();
urlBuilder.addQueryParameter("v", "1.0");
urlBuilder.addQueryParameter("q", "android");
urlBuilder.addQueryParameter("rsz", "8");
String url = urlBuilder.build().toString();

Request request = new Request.Builder()
                     .url(url)
                     .build();
```

If there are any authenticated query parameters, headers can be added to the request too:

```java
Request request = new Request.Builder()
    .header("Authorization", "token abcd")
    .url("https://api.github.com/users/codepath")
    .build();
```

### Synchronous Network Calls

We can create a `Call` object and dispatch the network request synchronously:

```java
Response response = client.newCall(request).execute();
```

Because Android disallows network calls on the main thread, you can only make synchronous calls if you do so on a separate thread or a background service.  Avoid [[AsyncTask|Creating-and-Executing-Async-Tasks]] for this in new code: it was [deprecated in API level 30](https://developer.android.com/reference/android/os/AsyncTask) in favor of the standard `java.util.concurrent` utilities or [Kotlin coroutines](https://developer.android.com/topic/libraries/architecture/coroutines). In most cases the asynchronous `enqueue()` call below is simpler.

### Asynchronous Network Calls

We can also make asynchronous network calls too by creating a `Call` object, using the `enqueue()` method, and
passing an anonymous `Callback` object that implements both `onFailure()` and `onResponse()`.  

```java
// Get a handler that can be used to post to the main thread
client.newCall(request).enqueue(new Callback() {
    @Override
    public void onFailure(Call call, IOException e) {
        e.printStackTrace();
    }

    @Override
    public void onResponse(Call call, final Response response) throws IOException {
        // try-with-resources closes the response body on every path
        try (ResponseBody responseBody = response.body()) {
            if (!response.isSuccessful()) {
                throw new IOException("Unexpected code " + response);
            }
            // Request was successful - process the response body
            final String responseData = responseBody.string();
        }
    }
});
```

#### Updating Views on UIThread

OkHttp normally creates a new worker thread to dispatch the network request and uses the same thread to handle the response.  It is built [primarily as a Java library](http://stackoverflow.com/questions/24246783/okhttp-response-callbacks-on-the-main-thread#comment45410547_24248963) so it does not handle the Android framework limitations that only permit views to be updated on the main UI thread.

For this reason, if you try to **access or update views from outside the main thread** in the `Callback`, you will probably receive an exception: `android.view.ViewRootImpl$CalledFromWrongThreadException: Only the original thread that created a view hierarchy can touch its views`. Read more about the [[relationship between the main thread and views here|Managing-Threads-and-Custom-Services#understanding-the-main-thread]].

If you need to update any views from within a response, you will need to use `runOnUiThread()` or post the result back on the main thread:  

```java
client.newCall(request).enqueue(new Callback() {
    @Override
    public void onFailure(Call call, IOException e) {
        e.printStackTrace();
    }

    @Override
    public void onResponse(Call call, final Response response) throws IOException {
        // ... check for failure using `isSuccessful` before proceeding

        // Read data on the worker thread
        final String responseData = response.body().string();

        // Run view-related code back on the main thread
        MainActivity.this.runOnUiThread(new Runnable() {
            @Override
            public void run() {
                TextView myTextView = (TextView) findViewById(R.id.myTextView);
                myTextView.setText(responseData);
            }
        });
    }
});
```

See [[this guide|Managing-Threads-and-Custom-Services#handler-and-loopers]] for more context. Alternatively, you could use an extension of `Callback` such as [MainThreadCallback](https://gist.github.com/petitviolet/b27b61972a6a18ca7b9e) which wraps up this sort of behavior neatly and places you within the main thread from the response callback by default. 

## Processing Network Responses

Assuming the request is not canceled and there are no connectivity issues, the `onResponse()` method will be fired. It passes a `Response` object that can be used to check the status code, the response body, and any headers that were returned. Calling `isSuccessful()` for instance if the code returned a status code of 2XX (i.e. 200, 201, etc.)

```java
if (!response.isSuccessful()) {
    throw new IOException("Unexpected code " + response);
}
```

The header responses are also provided as a list:

```java
Headers responseHeaders = response.headers();
for (int i = 0; i < responseHeaders.size(); i++) {
  Log.d("DEBUG", responseHeaders.name(i) + ": " + responseHeaders.value(i));
}
```

The headers can also be accessed directly using `response.header()`:

```java
String header = response.header("Date");
```

We can also get the response data by calling `response.body()` and then calling `string()` to read the entire payload.  Note that `response.body()` can only be run once and should be done on a background thread.

```java
Log.d("DEBUG", response.body().string());
```

### Processing JSON data

Suppose we make a call to the GitHub API, which returns JSON-based data:

```java
Request request = new Request.Builder()
             .url("https://api.github.com/users/codepath")
             .build();
```

We can also decode the data by converting it to a `JSONObject` or `JSONArray`, depending on the response data:

```java
client.newCall(request).enqueue(new Callback() {
    @Override
    public void onFailure(Call call, IOException e) {
        e.printStackTrace();
    }

    @Override
    public void onResponse(Call call, final Response response) throws IOException {
        try {
            String responseData = response.body().string();
            JSONObject json = new JSONObject(responseData);
            final String owner = json.getString("name");
            // Use `owner` here; post back to the main thread before touching any views
            Log.d("DEBUG", "Owner: " + owner);
        } catch (JSONException e) {
            // The response body was not the JSON we expected
            Log.e("DEBUG", "Could not parse response", e);
        }
    }
});
```

### Processing JSON data with Gson

Note that the `string()` method on the response body will load the entire data into memory.  To make more efficient use of memory, it is recommended that the response is processed as a stream by using `charStream()` instead.  This approach, however, requires using the [Gson](https://github.com/google/gson) library.  See [[this guide|Leveraging-the-Gson-Library]] for setup instructions.

To use the Gson library, we first must declare a class that maps directly to the JSON response:

```java
static class GitUser {
    String name;
    String url;
    int id;
}
```

We can then use the Gson parser to convert the data directly to a Java model:

```java
// Create new gson object
final Gson gson = new Gson();
// Get a handler that can be used to post to the main thread
client.newCall(request).enqueue(new Callback() {
    @Override
    public void onFailure(Call call, IOException e) {
        e.printStackTrace();
    }

    // Parse response using gson deserializer
    @Override
    public void onResponse(Call call, final Response response) throws IOException {
        // Process the data on the worker thread; close the body when done
        try (ResponseBody responseBody = response.body()) {
            GitUser user = gson.fromJson(responseBody.charStream(), GitUser.class);
            // Access deserialized user object here
        }
    }
});
```

### Sending Authenticated Requests

OkHttp ships two complementary mechanisms for authenticating outbound requests:

* An [`Interceptor`](https://lysine.dev/okhttp/features/interceptors/) is the right hook when every request needs the same credential up front — for example, attaching a Bearer token or API key header.
* An [`Authenticator`](https://lysine.dev/okhttp/recipes/#handling-authentication-kt-java) is the right hook when the server gates the request behind an `HTTP 401` (or `407` for proxies) challenge and you need to supply or refresh credentials lazily. OkHttp automatically retries the original call once the authenticator returns a new `Request`.

To attach a Bearer token (or any static `Authorization` header) to every request, install an interceptor on the builder:

```java
OkHttpClient client = new OkHttpClient.Builder()
    .addInterceptor(chain -> {
        Request authenticated = chain.request().newBuilder()
            .header("Authorization", "Bearer " + accessToken)
            .build();
        return chain.proceed(authenticated);
    })
    .build();
```

If the server may reject the request with `401`, prefer an `Authenticator` so OkHttp can re-issue the call once with the new credential. Return `null` from `authenticate()` to give up — for example, if a retry has already been attempted on the same response chain:

```java
OkHttpClient client = new OkHttpClient.Builder()
    .authenticator((route, response) -> {
        if (response.request().header("Authorization") != null) {
            return null; // already retried; give up
        }
        String credential = Credentials.basic(username, password);
        return response.request().newBuilder()
            .header("Authorization", credential)
            .build();
    })
    .build();
```

For OAuth 2.0, combining the two — an interceptor that attaches the current access token and an authenticator that refreshes the token when the server returns `401` — is the canonical pattern. OAuth 1.0a request signing (the protocol the older [`okhttp-signpost`](https://github.com/pakerfeldt/okhttp-signpost) artifact targeted) is rarely needed today; both `okhttp-signpost` and the upstream [`signpost`](https://github.com/mttkay/signpost) library have not seen a code commit on `master` since September 2018 and August 2020 respectively, so for the unusual case where OAuth 1.0a is still required, sign each request inside a custom interceptor using a maintained signing implementation provided by the API you are calling.

### Caching Network Responses

We can setup network caching by passing in a cache when building the `OkHttpClient`:

```java
int cacheSize = 10 * 1024 * 1024; // 10 MiB
Cache cache = new Cache(new File(getApplication().getCacheDir(),"cacheFileName"), cacheSize);
OkHttpClient client = new OkHttpClient.Builder().cache(cache).build();
```

We can control whether to retrieve a cached response by setting the `cacheControl` property on the request.  For instance, if we wish to only retrieve the request if data is cached, we could construct the `Request` object as follows:

```java
Request request = new Request.Builder()
                .url("https://publicobject.com/helloworld.txt")
                .cacheControl(new CacheControl.Builder().onlyIfCached().build())
                .build();
```

We can also force a network response by using `noCache()` for the request:

```java
  .cacheControl(new CacheControl.Builder().noCache().build())        
```

We can also specify a maximum staleness age for the cached response:

```java
   .cacheControl(new CacheControl.Builder().maxStale(365, TimeUnit.DAYS).build())
```

To retrieve the cached response, we can simply call `cacheResponse()` on the Response object:

```java
Call call = client.newCall(request);
call.enqueue(new Callback() {
  @Override
  public void onFailure(Call call, IOException e) {

  }

  @Override
  public void onResponse(Call call, final Response response) throws IOException
  {
     final Response text = response.cacheResponse();
     // if no cached object, result will be null
     if (text != null) {
        Log.d("here", text.toString());
     }
  }
});
```

## Troubleshooting

OkHttp can be hard to troubleshoot when trying to step through the various layers of abstraction in the libraries.  You can add the `HttpLoggingInterceptor` that can be added when using the `OkHttp3` library, which will print HTTP requests/responses through LogCat.  You can also use Android Studio's [Network Inspector](https://developer.android.com/studio/debug/network-profiler) (**View > Tool Windows > App Inspection**), which supports OkHttp, to inspect network traffic. Older projects may use Facebook's [Stetho](https://meta.github.io/stetho/) project to inspect traffic with Chrome.

### HttpLoggingInterceptor

To use `HttpLoggingInterceptor`, add this dependency to your Gradle configuration:

```gradle
dependencies {
  implementation 'com.squareup.okhttp3:logging-interceptor:5.3.2'
}
```

You will need to add a network interceptor for HttpLoggingInterceptor.  See [this doc](https://github.com/lysine-dev/okhttp/blob/main/okhttp-logging-interceptor/README.md) for the different options that can be used. The `HEADERS` and `BODY` levels can log sensitive data such as `Authorization` or `Cookie` headers, so the README advises logging them only in a controlled way or in a non-production environment.

```java
OkHttpClient.Builder builder = new OkHttpClient.Builder();

HttpLoggingInterceptor httpLoggingInterceptor = new HttpLoggingInterceptor();

// Can be Level.BASIC, Level.HEADERS, or Level.BODY
// See https://github.com/lysine-dev/okhttp/blob/main/okhttp-logging-interceptor/README.md to see the options.
httpLoggingInterceptor.setLevel(HttpLoggingInterceptor.Level.BODY);
builder.networkInterceptors().add(httpLoggingInterceptor);
builder.build();
```

### Stetho

> **Archived library:** The [facebook/stetho](https://github.com/facebook/stetho) repository was archived by its owner on March 31, 2026 and is now read-only. For new work, use Android Studio's [Network Inspector](https://developer.android.com/studio/debug/network-profiler), which shows requests sent through `HttpsURLConnection` and OkHttp. The steps below are kept for projects that still use Stetho.

Use Facebook's [Stetho](https://meta.github.io/stetho/) plugin to monitor network calls with Chrome:

<img src="https://meta.github.io/stetho/static/images/inspector-network.png"/>

Add this line to your Gradle configuration:

```gradle
dependencies { 
    implementation 'com.facebook.stetho:stetho-okhttp3:1.3.0' 
} 
```

When instantiating `OkHttp`, make sure to pass in the `StethoInterceptor`.

```java
OkHttpClient client = new OkHttpClient.Builder()
    .addNetworkInterceptor(new StethoInterceptor())
    .build();
```

Finally, make sure to initialize Stetho in your Application:

```java
public class MyApplication extends Application {
  public void onCreate() {
    super.onCreate();
    Stetho.initializeWithDefaults(this);
  }
}
```

### Using with Websockets

OkHttp v3.5 now includes [support for bidirectional web sockets](https://medium.com/square-corner-blog/web-sockets-now-shipping-in-okhttp-3-5-463a9eec82d1).   The URL that should be used should be prefixed with `ws://` or `wss://` for the secure version.  Although the connection ports are the same as HTTP (port 80 and port 443), the server still needs to be configured to support WebSockets since they are a completely different protocol.

```java
// URL should be ws:// or wss:// (secure)
Request request = new Request.Builder().url(url).build();
WebSocket webSocket = client.newWebSocket(request, new WebSocketListener() {

  @Override
  public void onOpen(WebSocket webSocket, Response response) {
     // connection succeeded
  }

  @Override
  public void onMessage(WebSocket webSocket, String text) {
     // text message received
  }

  @Override
  public void onMessage(WebSocket webSocket, ByteString bytes) {
     // binary message received
  }

  @Override
  public void onClosed(WebSocket webSocket, int code, String reason) {
     // no more messages and the connection should be released
  }

  @Override
  public void onFailure(WebSocket webSocket, Throwable t, Response response) {
     // unexpected error 
  }
});
```

To send a message, simply use the `send()` function:

```java
webSocket.send("hello");
```

Note that OkHttp handles all the work on a separate thread, so you don't have to worry about making Websocket calls on the main thread.

If you need to close the connection properly, make sure to use a status code of 1000.  See [this link](https://developer.mozilla.org/en-US/docs/Web/API/CloseEvent/code) for the different status codes.

```java
webSocket.close(1000, "closing");
```

### Recipe guide

Check out the official OkHttp [recipe guide](https://lysine.dev/okhttp/recipes/) for other examples of using OkHttp.

## References

* [Android’s HTTP Clients - Android Developers blog, September 29, 2011](https://android-developers.googleblog.com/2011/09/androids-http-clients.html)
* <https://www.reddit.com/r/androiddev/comments/29p3zz/til_okhttp_engine_is_backing_httpurlconnection_as/>
* <https://github.com/lysine-dev/okhttp/blob/parent-2.7.5/okhttp-urlconnection/src/main/java/com/squareup/okhttp/internal/huc/HttpURLConnectionImpl.java>
* <https://speakerdeck.com/jakewharton/a-few-ok-libraries-droidcon-mtl-2015>
* <https://github.com/lysine-dev/okio>
* <http://stackoverflow.com/questions/24246783/okhttp-response-callbacks-on-the-main-thread>
* <https://lysine.dev/okhttp/recipes/>
* <https://twitter.com/jakewharton/status/482563299511250944>
* [History of OkHttp podcast](https://simplecast.com/s/2e201f87)