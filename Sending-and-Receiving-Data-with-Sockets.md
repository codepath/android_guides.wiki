# Overview

Network sockets are endpoints of TCP/UDP connections between devices. An Android app typically acts as the *client*, opening a [`java.net.Socket`](https://developer.android.com/reference/java/net/Socket) to a server and exchanging bytes or text over its input/output streams. This page shows two modern ways to drive that socket off the UI thread: Kotlin coroutines with `Dispatchers.IO` (the recommended path), and an `ExecutorService` plus `Handler` for Java callers.

`AsyncTask` was the historical answer for pushing socket work onto a background thread on Android. It [was deprecated in API 30 (Android 11)](https://developer.android.com/reference/android/os/AsyncTask) with the official guidance to "use the standard `java.util.concurrent` or [Kotlin concurrency utilities](https://developer.android.com/kotlin/coroutines) instead." If you are maintaining a codebase that still uses it, the patterns below are the canonical replacements.

## Manifest and runtime constraints

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Two runtime considerations apply on every supported Android version:

* All blocking socket I/O must run off the UI thread. Calling `Socket(...)`, `readLine()`, or `OutputStream.write(...)` on the main thread raises [`NetworkOnMainThreadException`](https://developer.android.com/reference/android/os/NetworkOnMainThreadException); the StrictMode network policy enforces this on every release since API 11.
* The cleartext-traffic setting does not cover raw sockets. Cleartext support is disabled by default for apps targeting API 28+ (see [Network Security Configuration](https://developer.android.com/training/articles/security-config)), but that setting is enforced by higher-level components such as the platform HTTP and FTP stacks, `DownloadManager`, and `MediaPlayer`. The [`android:usesCleartextTraffic` documentation](https://developer.android.com/guide/topics/manifest/application-element) states that "there's no expectation that the Socket API honors this flag, because it can't determine whether its traffic is in cleartext." A plain `java.net.Socket` therefore connects without any cleartext opt-in, and nothing encrypts the stream for you. For production, wrap the socket with `javax.net.ssl.SSLSocketFactory` so the link uses TLS.

## TCP client with Kotlin coroutines (recommended)

Coroutines are the officially recommended Android concurrency primitive — see the [Kotlin coroutines on Android](https://developer.android.com/kotlin/coroutines) guide. Use [`Dispatchers.IO`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-i-o.html) for the blocking socket call, expose the operation as a `suspend` function, and launch it from a lifecycle-aware scope such as `viewModelScope`.

Add the dependencies:

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.11.0")
    implementation("androidx.lifecycle:lifecycle-viewmodel:2.11.0")
}
```

The `lifecycle-viewmodel-ktx` artifact has [been empty since Lifecycle 2.8.0](https://developer.android.com/jetpack/androidx/releases/lifecycle#version_28_2), with `viewModelScope` and other Kotlin extensions folded into the base `lifecycle-viewmodel` artifact — depend on the base artifact directly for new projects.

### The socket call

`TcpClient` opens a connection, writes a single command, and returns the first line of the response. `Socket.use { ... }` closes the socket on every exit path, including cancellation.

```kotlin
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.io.BufferedReader
import java.io.InputStreamReader
import java.io.PrintWriter
import java.net.Socket

class TcpClient(private val host: String, private val port: Int) {
    /**
     * Sends [command] to the server and returns the first line of the response.
     * Main-safe: suspends on Dispatchers.IO and never blocks the caller's thread.
     */
    suspend fun send(command: String): String = withContext(Dispatchers.IO) {
        Socket(host, port).use { socket ->
            val writer = PrintWriter(socket.getOutputStream(), /* autoFlush = */ true)
            val reader = BufferedReader(InputStreamReader(socket.getInputStream()))
            writer.println(command)
            reader.readLine().orEmpty()
        }
    }
}
```

`withContext(Dispatchers.IO)` moves the blocking work to the IO dispatcher's thread pool, which is sized for blocking I/O (64 threads or core count, whichever is larger). The function is *main-safe*: a caller on the main dispatcher can `await` it without freezing the UI.

### Driving it from a ViewModel

`viewModelScope` cancels the coroutine — and unwinds the `use { ... }` block, which closes the socket — when the `ViewModel` is cleared.

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

class ShutdownViewModel : ViewModel() {
    private val client = TcpClient(host = "192.168.1.1", port = 4444)

    private val _state = MutableStateFlow<UiState>(UiState.Idle)
    val state: StateFlow<UiState> = _state.asStateFlow()

    fun sendShutdown() {
        viewModelScope.launch {
            _state.value = UiState.Connecting
            _state.value = try {
                val response = client.send("shutdown")
                if (response == "ok") UiState.Sent else UiState.Error(response)
            } catch (t: Throwable) {
                UiState.Error(t.message ?: "unknown error")
            }
        }
    }
}

sealed interface UiState {
    data object Idle : UiState
    data object Connecting : UiState
    data object Sent : UiState
    data class Error(val reason: String) : UiState
}
```

Collect the `state` flow from your `Activity`/`Fragment` (with `collectAsStateWithLifecycle()` in Compose, or `repeatOnLifecycle(STARTED)` in a View-based UI) to drive the UI. Configuration changes do not interrupt the in-flight request because the `ViewModel` outlives them.

### Long-lived bidirectional connections

For a connection that stays open and pushes messages from the server, expose the input stream as a `Flow` and let the collector's lifecycle drive cancellation:

```kotlin
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flow
import kotlinx.coroutines.flow.flowOn
import kotlinx.coroutines.isActive

fun TcpClient.receive(): Flow<String> = flow {
    Socket(host, port).use { socket ->
        val reader = BufferedReader(InputStreamReader(socket.getInputStream()))
        while (currentCoroutineContext().isActive) {
            val line = reader.readLine() ?: break
            emit(line)
        }
    }
}.flowOn(Dispatchers.IO)
```

Cancelling the collector cancels the coroutine, which unwinds `Socket.use` and closes the connection.

## TCP client with `ExecutorService` (Java)

For Java-only modules the [official Android threading guide](https://developer.android.com/guide/background/threading) recommends a shared `ExecutorService` plus a `Handler` bound to `Looper.getMainLooper()` for delivering results back to the UI thread.

```java
import android.os.Handler;
import android.os.Looper;
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class TcpClient {
    public interface Callback {
        void onResult(String response);
        void onError(Throwable error);
    }

    private static final ExecutorService EXECUTOR = Executors.newCachedThreadPool();
    private static final Handler MAIN = new Handler(Looper.getMainLooper());

    private final String host;
    private final int port;

    public TcpClient(String host, int port) {
        this.host = host;
        this.port = port;
    }

    public void send(final String command, final Callback callback) {
        EXECUTOR.execute(() -> {
            try (Socket socket = new Socket(host, port);
                 PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
                 BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()))) {
                out.println(command);
                final String response = in.readLine();
                MAIN.post(() -> callback.onResult(response == null ? "" : response));
            } catch (Exception e) {
                MAIN.post(() -> callback.onError(e));
            }
        });
    }
}
```

Key differences from the deprecated `AsyncTask` form:

* One shared executor handles every request instead of a fresh subclass per call.
* Result delivery is a `Callback` posted with `Handler.post(...)` rather than `onPostExecute`.
* Try-with-resources closes the `Socket`, `PrintWriter`, and `BufferedReader` on every exit path.

If the `Callback` is held by an `Activity` or `Fragment`, invalidate it in `onDestroy` so a slow request cannot deliver into a torn-down view. A `ViewModel` caller does not have this problem because it survives configuration changes.

## A note on Android servers

`ServerSocket` works on Android, but a server in an app process is rarely a good fit: the OS can kill the process whenever the app is backgrounded, the device's IP changes as it roams Wi-Fi networks, and a long-lived listener is hostile to battery. If you need a listener for testing, run the `ServerSocket` from inside a [foreground service](https://developer.android.com/develop/background-work/services/fgs) so the OS will not reclaim it. For production, terminate the connection on a server you control and have the device act as the client.

## References

* [Threading in Android](https://developer.android.com/guide/background/threading) — official background-work guide.
* [Kotlin coroutines on Android](https://developer.android.com/kotlin/coroutines) — recommended replacement for `AsyncTask`.
* [`AsyncTask`](https://developer.android.com/reference/android/os/AsyncTask) — deprecation notice and recommended alternatives.
* [`Dispatchers.IO`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-i-o.html) — coroutine dispatcher for blocking I/O.
* [`java.net.Socket`](https://developer.android.com/reference/java/net/Socket) — TCP socket reference.
* [`NetworkOnMainThreadException`](https://developer.android.com/reference/android/os/NetworkOnMainThreadException) — runtime guard against network calls on the UI thread.
* [Network security configuration](https://developer.android.com/training/articles/security-config) — controls cleartext traffic on API 28+.
* [Oracle: Custom Networking](https://docs.oracle.com/javase/tutorial/networking/sockets/index.html) — generic Java socket tutorial.
