## Overview

This guide focuses on defining custom services including the various mechanisms for sending messages and managing threads to do background work. Android has many different abstractions related to messages and thread management which need to be summarized and understood. These threading abstractions are often related to [defining custom services](https://developer.android.com/develop/background-work/services) because a service by default still runs in the application's main thread and background work must be delegated to threads.

> **Era note:** This guide was written around the Java-era framework APIs. Several of the classes it covers are now deprecated: [`AsyncTask`](https://developer.android.com/reference/android/os/AsyncTask) and [`IntentService`](https://developer.android.com/reference/android/app/IntentService) were both deprecated in API level 30, and the AndroidX [`LocalBroadcastManager`](https://developer.android.com/jetpack/androidx/releases/localbroadcastmanager) artifact is fully deprecated. For new code, the official [background tasks guide](https://developer.android.com/develop/background-work/background-tasks) lists Kotlin coroutines and Java threads as the common options for asynchronous work while the app is in use, and states that "In most cases, your best option for running background tasks is to use WorkManager." The `HandlerThread`, `ThreadPoolExecutor`, `Handler`/`Looper` and `Service` material below still describes how those platform classes work.

### Understanding the Main Thread

When an application is launched, the system creates a thread of execution for the application, called "main." This thread is very important because it is in charge of dispatching events and rendering the user interface and is usually called the **UI thread**. All components (activities, services, etc) and their executed code run in the same process and are **instantiated by default in the UI thread**. 

<img src="https://i.imgur.com/gOLOBYs.png" width="500" />

Keep in mind that performing long operations such as network access or database queries in the UI thread will block the entire app UI from responding. When the UI thread is blocked, no events can be dispatched, including drawing events. From the user's perspective, the application will appear to freeze. Additionally, keep in mind the **Android UI toolkit is not thread-safe** and as such you must **not manipulate your UI from a background thread**. 

In short, throughout this guide keep in mind two important rules: 

* Do not run long tasks on the main thread (to avoid blocking the UI)
* Do not change the UI at all from a background thread (only the main thread)

For additional details about how the UI Thread is constructed, refer to the [[handlers and loopers section|Managing-Threads-and-Custom-Services#handler-and-loopers]]. Next, let's understand the connection between services and threading.

### Services and Threading

[Services](https://developer.android.com/develop/background-work/services) and [thread management](https://developer.android.com/develop/background-work/background-tasks) are closely related but distinct topics. A service is a component that can run in the background **even when the user is not interacting with your app**. You should only create a service if you **need to perform work while your app isn't open**. Note that if your app targets API level 26 or higher, the system imposes [restrictions on running background services](https://developer.android.com/about/versions/oreo/background) when the app itself isn't in the foreground, and the official services guide recommends scheduling such work with WorkManager instead.

Thread management is important to understand because a custom service **still runs in your application's main thread by default**. If you create a custom `Service`, then you will still **need to manage the background threads** manually. (The [[IntentService|Starting-Background-Services]] subclass that used to handle this for you was deprecated in API level 30.)

## Thread Management

As a result of the major problems with blocking the UI thread outlined above, every Android app should **utilize background threads** to perform all long-running tasks such as reading from or writing to the disk or performing network operations. However, there are **several different abstractions for managing threads in the Android framework**. The following table breaks down the most practical options for running background tasks:

| Type            | Description                                    | Built On |
| --------------- | -----------------------------------            | -------- |
| `AsyncTask` (deprecated in API level 30) |  Sequentially runs short tasks updating the UI | `ThreadPoolExecutor` |
| `HandlerThread` | Sequentially runs tasks on a single thread | `Handler`, `Looper` |
| `ThreadPoolExecutor` | Concurrently runs tasks using a thread pool | `Executor`, `ExecutorService` |

### Using an AsyncTask

> **Deprecated:** `AsyncTask` was deprecated in API level 30. Its [reference page](https://developer.android.com/reference/android/os/AsyncTask) says to "Use the standard `java.util.concurrent` or Kotlin concurrency utilities instead", and explains that integrating it into UI "would cause Context leaks, missed callbacks, or crashes on configuration changes." The description below is kept for readers maintaining existing code.

[[AsyncTask|Creating-and-Executing-Async-Tasks]] allows for short sequential tasks to be performed within an activity context in the easiest way possible. Often the `AsyncTask` is used to run a background task, report progress and then update the UI thread with the results. `AsyncTask` is designed as a helper class around the [ThreadPoolExecutor](http://developer.android.com/reference/java/util/concurrent/ThreadPoolExecutor.html) which removes the need for a user to be exposed to threads and operations directly. However, the use of executing tasks in parallel with `AsyncTask` has [evolved and changed frequently](http://stackoverflow.com/questions/4068984/running-multiple-asynctasks-at-the-same-time-not-possible/4072832#4072832) and as such can be a [bit](http://blog.danlew.net/2014/06/21/the-hidden-pitfalls-of-asynctask/) [error](http://www.jayway.com/2012/11/28/is-androids-asynctask-executing-tasks-serially-or-concurrently/) [prone](http://bon-app-etit.blogspot.com/2013/04/the-dark-side-of-asynctask.html), so the latest implementation has been switched back to running tasks sequentially by default.

See the [AsyncTask source code](https://github.com/android/platform_frameworks_base/blob/master/core/java/android/os/AsyncTask.java#L200) if you are curious about how this class was implemented.

**Caveats:** `AsyncTask` should be used for executing short operations (a few seconds at the most) in a sequential order. If you need to keep threads running for long periods of time or execute threads in parallel, it is highly recommended you use the [ThreadPoolExecutor](http://developer.android.com/reference/java/util/concurrent/ThreadPoolExecutor.html) instead. If you need to have more control over how you are running sequential background tasks, see the [HandlerThread](http://developer.android.com/reference/android/os/HandlerThread.html) below.

### Using a HandlerThread

[HandlerThread](http://developer.android.com/reference/android/os/HandlerThread.html) is a handy class for starting up a new worker thread that **sequentially runs tasks**. If you need a **single background thread** that starts a loop capable of running code or processing messages in the order that they arrive, this is the tool for the job. 

The `HandlerThread` is a convenience class that initiates a [Looper](http://developer.android.com/reference/android/os/Looper.html) within a [Thread](http://developer.android.com/reference/java/lang/Thread.html) to process `Runnable` or [Message](http://developer.android.com/reference/android/os/Message.html) objects. Note that a [Handler](http://developer.android.com/reference/android/os/Handler.html) is used to **handle the insertion** of the `Runnable` or `Message` objects into the looper's queue:

```java
// Create a new background thread for processing messages or runnables sequentially
HandlerThread handlerThread = new HandlerThread("HandlerThreadName");
// Starts the background thread
handlerThread.start();
// Create a handler attached to the HandlerThread's Looper
mHandler = new Handler(handlerThread.getLooper()) {
    @Override
    public void handleMessage(Message msg) {
        // Process received messages here!
    }
};
```

Now we can enqueue either a [Message](http://developer.android.com/reference/android/os/Message.html) to pass data or process a [Runnable](http://developer.android.com/reference/java/lang/Runnable.html) to execute code. In either case, the enqueued object is added through the `Handler` into the `Looper`'s internal `MessageQueue` for processing.

#### Executing Runnables on HandlerThread

Once the `HandlerThread` is started, we can execute code on the worker thread through the [Handler](http://developer.android.com/reference/android/os/Handler.html):

```java
// Execute the specified code on the worker thread
mHandler.post(new Runnable() {
    @Override
    public void run() {
        // Do something here!
    }
});
```

In the code above, we invoke the `post` method on the handler to enqueue a `Runnable` to be executed as soon as possible. The `Handler` class supports several other ways to schedule a `Runnable` to be processed at a future time:

| Method                | Description |
| ------                | ----------- |
| `post`                | Immediately enqueue Runnable to be executed. |
| `postAtTime`          | Enqueue Runnable to execute at an absolute time in millis, on the `SystemClock.uptimeMillis()` time base. |
| `postDelayed`         | Enqueue Runnable to execute after the specified delay in millis.  |
| `postAtFrontOfQueue`  | Immediately enqueue Runnable to the front to be executed.         |

See the [Handler docs](http://developer.android.com/reference/android/os/Handler.html) for more details.

#### Processing Messages on HandlerThread 

Rather than running arbitrary code on the background thread using a `Runnable` as shown above, `Handler` can also enqueue messages with bundled information. To send a [Message](http://developer.android.com/reference/android/os/Message.html) on the worker thread through the [Handler](http://developer.android.com/reference/android/os/Handler.html):
 
```java
// Secure a new message to send
Message message = mHandler.obtainMessage();
// Create a bundle
Bundle b = new Bundle();
b.putString("message", "foo");
// Attach bundle to the message
message.setData(b);
// Send message through the handler
mHandler.sendMessage(message);
// or instead send an empty message with
// mHandler.sendEmptyMessage(0);
```

In the code above, we invoke the `sendMessage` method on the handler to enqueue a `Message` to be processed as soon as possible. The `Handler` class supports several other ways to schedule a `Message` to be processed at a future time:

| Method                    | Description |
| ------                    | ----------- |
| `sendMessage`             | Pushes a message onto the end of the message queue, after all pending messages before the current time. |
| `sendMessageDelayed`      | Enqueues a message after all pending messages before (current time + delay in millis). |
| `sendMessageAtTime`       | Enqueues a message after all pending messages before the specified absolute time, on the `SystemClock.uptimeMillis()` time base. |
| `sendEmptyMessage`        | Sends Message containing only a single int code.  |
| `sendEmptyMessageDelayed` | Sends Message to be delivered after the specified time elapses. |
| `sendEmptyMessageAtTime`  | Sends Message to be delivered at the specified absolute time.   |

The "empty message" still [contains a single int value](http://stackoverflow.com/a/15339106/313399) representing the type of message. Empty messages can be used for simple handlers receiving a "refresh" or "notify" type message not requiring additional data.

**Messages vs Runnables?** Often the purpose for a `Handler` accepting both `Runnable` and `Message` comes into question. Keep in mind that a [Runnable is simply a Message storing the codeblock](http://stackoverflow.com/a/22533988/313399) and that both are contained within the same [MessageQueue](http://developer.android.com/reference/android/os/MessageQueue.html) to be processed. However, one advantage of a `Message` is that a class sending one to a `Handler` doesn't necessarily need to [know anything about the implementation](http://stackoverflow.com/a/20205625/313399) which can enable better encapsulation.

#### Stopping the HandlerThread

The worker thread can be stopped immediately with:

```java
handlerThread.quit(); // quits immediately
```

On API >= 18, we should use `quitSafely()` instead to finish processing pending messages before shutting down.

#### HandlerThread Caveats

`HandlerThread` is great for running tasks linearly (sequentially) on a thread and affords the developer control over how and when messages and runnables are processed by exposing access to the underlying `Looper` and `Handler`. However, if we need the ability to run tasks concurrently with one another, then we should use a `ThreadPoolExecutor` which helps us to manage a thread pool to execute the tasks in parallel.

### Using a ThreadPoolExecutor

[ThreadPoolExecutor](http://developer.android.com/reference/java/util/concurrent/ThreadPoolExecutor.html) is a great way to **execute parallelized tasks across multiple different threads** within a limited thread pool. If you want to execute work concurrently and retain control over how the work is executed, this is the tool for the job. 

#### Constructing the ThreadPoolExecutor

Using a `ThreadPoolExecutor` starts with [constructing a new instance along with many arguments](http://developer.android.com/reference/java/util/concurrent/ThreadPoolExecutor.html#ThreadPoolExecutor\(int, int, long, java.util.concurrent.TimeUnit, java.util.concurrent.BlockingQueue<java.lang.Runnable>\)) configuring the thread pool:

```java
// Determine the number of cores on the device
int NUMBER_OF_CORES = Runtime.getRuntime().availableProcessors();
// Construct thread pool passing in configuration options
// int minPoolSize, int maxPoolSize, long keepAliveTime, TimeUnit unit,
// BlockingQueue<Runnable> workQueue
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    NUMBER_OF_CORES*2,
    NUMBER_OF_CORES*2,
    60L,
    TimeUnit.SECONDS,
    new LinkedBlockingQueue<Runnable>()
);
```

If you are using a `ThreadPoolExecutor` within a service, create it once in `onCreate()` and shut it down in `onDestroy()`, following the [service lifecycle](https://developer.android.com/develop/background-work/services): the system calls `onCreate()` only when the service is first created, while `onStartCommand()` runs for every start request, so creating the pool there would build a new pool per request. Once an executor has been shut down it [rejects new tasks](https://developer.android.com/reference/java/util/concurrent/ThreadPoolExecutor), and with the default `AbortPolicy` handler, `execute()` throws a `RejectedExecutionException`.

See additional options for control by reviewing [this advanced guide](http://thegreyblog.blogspot.com/2011/12/using-threadpoolexecutor-to-parallelize.html).

#### Executing Runnables on ThreadPoolExecutor

Next, we can queue up a `Runnable` code block to execute on a thread in the pool with:

```java
// Executes a task on a thread in the thread pool
executor.execute(new Runnable() {
    public void run() {
        // Do some long running operation in background
        // on a worker thread in the thread pool!
    }
});
```

Threads are used to process each runnable concurrently as the message is received until all threads are busy. If all threads are currently busy, the `Executor` will queue a new task until a thread becomes available.

Note that the `ThreadPoolExecutor` is incredibly flexible and affords the developer significant control over all aspects of how tasks are executed. For a more comprehensive overview of `ThreadPoolExecutor` and all underlying components, check out [this excellent tutorial](http://codetheory.in/android-java-executor-framework/) by codetheory.  

#### Stopping the ThreadPoolExecutor

The thread pool can be shutdown any time with the [shutdown](http://developer.android.com/reference/java/util/concurrent/ThreadPoolExecutor.html#shutdown\(\)) command:

```java
executor.shutdown();
```

This will shutdown the executor safely once all runnables have been processed. To shut down the executor immediately, instead use `executor.shutdownNow()`.

### Threading Glossary

All threading management options within Android including `AsyncTask`, `HandlerThread` and `ThreadPoolExecutor` are all built on several foundational classes that power threading within the Android OS:

| Name           | Description |
| ----           | ----------- |
| `Runnable`     | Represents code that can be executed on any `Thread`.  |
| `Thread`       | Concurrent unit of execution which runs code specified in a `Runnable` |
| `Message`      | Represents data that can be sent or received through a `Handler` |
| `Handler`      | Processes `Runnable` or `Message` objects on a `Thread`. |
| `Looper`       | Loop that processes and sends `Runnable` or `Message` objects to a `Handler` |
| `MessageQueue` | Stores the list of `Runnable` or `Message` objects dispatched by the `Looper` |

<img src="https://i.imgur.com/VekPWIr.png" width="500" />

Note that often these objects are primarily used within the context of higher-order abstractions such as `AsyncTask`, `HandlerThread` and `ThreadPoolExecutor`. A brief overview of these underlying concepts can be found below. For a more detailed description of these basic building blocks, check out this [excellent post on the subject](http://codetheory.in/android-handlers-runnables-loopers-messagequeue-handlerthread/). 

#### Runnable

A `Runnable` represents code that can be executed on a thread usually scheduled through a `Handler`. `Runnable` is an interface with a single [`run` method to implement](https://developer.android.com/reference/java/lang/Runnable#run\(\)).   

```java
Runnable taskToRun = new Runnable() {
    @Override
    public void run() {
        // The code to execute when the runnable is processed by a thread
    }
};
```

Refer to [this guide on defining runnables](https://developer.android.com/training/multiple-threads/define-runnable.html) for additional context.

#### Thread

A `Thread` is a concurrent unit of execution which runs code specified in a `Runnable`. The `Runnable` defined above `taskToRun` can be executed using a `Thread`:

```java
// Start a new thread to execute the runnable codeblock
Thread thread = new Thread(taskToRun);
thread.start();
```

See the [Thread docs](https://developer.android.com/reference/java/lang/Thread.html) for more details on configuring the priority or other behavior.

#### Handler and Loopers

A [Handler](http://developer.android.com/reference/android/os/Handler.html) manages the sending and processing of `Message` (data) or `Runnable` (code) objects to a [Looper](http://developer.android.com/reference/android/os/Looper.html) which is continuously enqueuing and processing incoming messages. As the `Looper` is dequeuing messages, the `Handler` also executes the messages or runnables as they get dispatched. Note that a `Handler` **requires a Looper to function**. Generally the following sequence occurs:

1. `Handler` enqueues a `Message` or `Runnable` object onto the `MessageQueue`
2. `Looper` dequeues `Message`s off the `MessageQueue` in sequential order
3. `Looper` dispatches the `Message` or `Runnable` to the `Handler` to be processed

Note that the **UI Thread** that is the main thread within an app is a singleton `Looper` processing all incoming view-related events. The UI Looper can be accessed anytime with `Looper.getMainLooper()`. A `Handler` can therefore also be used to post code to be run on the main thread from any other threads running:

```java
// Create a handler attached to the UI Looper
Handler handler = new Handler(Looper.getMainLooper());
// Post code to run on the main UI Thread (usually invoked from worker thread)
handler.post(new Runnable() {
     public void run() {
          // UI code goes here
     }
});
```

See [this post by Kaushik Gopal](https://kau.sh/blog/primer-on-threading-and-handlers-in-android/) for better code samples. Since this pattern of accessing the UI thread's handler is so common within an Activity, the [`Activity.runOnUiThread(Runnable action)` method](https://developer.android.com/reference/android/app/Activity#runOnUiThread\(java.lang.Runnable\)) simplifies the above code even further:

```java
// From within an Activity, 
// usually executed within a worker thread to update UI
runOnUiThread(new Runnable(){
     public void run() {
          // UI code goes here
     }
});
```

Note that the `Handler` supports additional "scheduling" commands to execute runnable code blocks after a short delay or at a specified future time. A `Handler` can also invoke itself recursively to [[repeat periodic tasks|Repeating-Periodic-Tasks#handler]] (i.e polling for new updates) within an app.

## Custom Services

### Background Services with IntentService 

> **Deprecated:** `IntentService` was deprecated in API level 30. Its [reference page](https://developer.android.com/reference/android/app/IntentService) explains that it "is subject to all the background execution limits imposed with Android 8.0 (API level 26)" and says to consider using WorkManager instead. The rest of this section describes how it worked, for existing code.

One very common use case for services is to generate a background service to process a defined task. Once the task is completed, the background service shuts down. Historically, for a simple service that fires up, does a job, and then completes, the tool for the job was the [[IntentService|Starting-Background-Services]]. The `IntentService` starts up a new service running a `HandlerThread` which processes incoming work until the queue is empty and then shuts down automatically. 

However, `IntentService` does have a few limitations. The biggest limitation is that the `IntentService` uses a **single worker thread** to handle start requests **one at a time** in sequence. As long as you don't require that your service handles multiple requests simultaneously, the `IntentService` should work just fine. One other limitation is that **IntentService** shuts down automatically when the worker queue is empty rather than waiting to be told to stop. 

In cases where you do need background tasks to be processed in parallel using a concurrent thread pool, `IntentService` was never suitable, and you extend from [Service](https://developer.android.com/reference/android/app/Service) directly. The rest of this guide covers extending `Service` directly.

### Defining Custom Services

First, you define a class within your application that extends `Service` and defines the `onStartCommand` which describes the work to do when this intent is executed:

```java
import android.app.Service;

public class MyCustomService extends Service {

    @Override
    public void onCreate() {
        super.onCreate();
        // Fires when a service is first initialized
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
       // Fires when a service is started up, do work here!
       // ...
       // Return "sticky" for services that are explicitly 
       // started and stopped as needed by the app. 
       return START_STICKY;
    }
   
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }

    @Override
    public void onDestroy() {
       // Cleanup service before destruction
    }
}
```

Note that [onStartCommand](https://developer.android.com/reference/android/app/Service#onStartCommand\(android.content.Intent, int, int\)) is the method that is triggered when an intent triggers the service. The method `onStartCommand` returns an int that tells the system what semantics to use for the service's started state, its "mode of operation". There are two major modes of operation: `START_STICKY` is used for services that are [explicitly started and stopped as needed](https://developer.android.com/reference/android/app/Service#START_STICKY), while `START_NOT_STICKY` or `START_REDELIVER_INTENT` are used for services that should only remain running while processing any commands sent to them. 

At the core, this is all that is required to define the skeleton of a service. However, remember that the custom service **runs in your app's main thread and process by default**. We need to manage the background thread(s) that will execute tasks within our service. But first, let's register our service in the manifest.

### Registering the Service

Each service needs to be **registered in the manifest** for your app in `AndroidManifest.xml`:

```xml
<application
        android:icon="@drawable/icon"
        android:label="@string/app_name">

        <service
          android:name=".MyCustomService"
          android:exported="false"/>
</application>
```

Notice that we specify this in the manifest file with the `name` and `exported` properties set. `exported` determines whether or not the service can be executed by other applications.

### Threading within the Service

If you create a custom `Service`, then you will **need to manage the background threading** yourself using the [[threading management options|Managing-Threads-and-Custom-Services#thread-management]] outlined in the earlier part of this guide. In particular, there are two options readily available:

* **Sequential:** If you want the service to run a **single worker thread** sequentially processing tasks, [[use a HandlerThread|Managing-Threads-and-Custom-Services#using-a-handlerthread]].
* **Concurrent:** If you want the service to run tasks concurrently within a thread pool, [[use a ThreadPoolExecutor|Managing-Threads-and-Custom-Services#using-a-threadpoolexecutor]].

For example, we are going to use a `HandlerThread` below to process the tasks in the background of the service:

```java
import android.os.Handler;
import android.os.Looper;

public class MyCustomService extends Service {
    private volatile HandlerThread mHandlerThread;
    private ServiceHandler mServiceHandler;

    // Define how the handler will process messages
    private final class ServiceHandler extends Handler {
        public ServiceHandler(Looper looper) {
            super(looper);
        }

        // Define how to handle any incoming messages here
        @Override
        public void handleMessage(Message message) {
            // ...
            // When needed, stop the service with
            // stopSelf();
        }
    }

    // Fires when a service is first initialized
    public void onCreate() {
        super.onCreate();
        // An Android handler thread internally operates on a looper.
        mHandlerThread = new HandlerThread("MyCustomService.HandlerThread");
        mHandlerThread.start();
        // An Android service handler is a handler running on a specific background thread.
        mServiceHandler = new ServiceHandler(mHandlerThread.getLooper());
    }

    // Fires when a service is started up
    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        // ...
        return START_STICKY;
    }

    // Defines the shutdown sequence
    @Override
    public void onDestroy() {
        // Cleanup service before destruction
        mHandlerThread.quit();
    }

    // Binding is another way to communicate between service and activity
    // Not needed here, local broadcasts will be used instead
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }
}
```

### Running Tasks in the Service

The above code sets up the `HandlerThread` that allows background tasks to be performed. Next, we can either send a [Message](http://developer.android.com/reference/android/os/Message.html) or process a [Runnable](http://developer.android.com/reference/java/lang/Runnable.html) to execute code in the background with:

```java
public class MyCustomService extends Service {
    private volatile HandlerThread mHandlerThread;
    private ServiceHandler mServiceHandler;
    // ...

    // Fires when a service is started up
    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        // Send empty message to background thread
        mServiceHandler.sendEmptyMessageDelayed(0, 500);
        // or run code in background
        mServiceHandler.post(new Runnable() {
            @Override
            public void run() {
                // Do something here in background!
                // ...
                // If desired, stop the service
                stopSelf();
            }
        });
        // Keep service around "sticky"
        return START_STICKY;
    }

    // ...
}
```

## Starting the Service

Once we have defined the service, let's take a look at how to trigger the service and pass the service data. This is done using the same `Intent` system we are already familiar with. We simply create an intent like normal specifying the `Service` to execute:

```java
public class MainActivity extends Activity { 
    // Call `launchTestService` to initiate the service
    public void launchTestService() {
        // Construct our Intent specifying the Service
        Intent i = new Intent(this, MyCustomService.class);
        // Add extras to the bundle
        i.putExtra("foo", "bar");
        // Start the service
        startService(i);
    }
}
```

You can start the `Service` from any Activity or Fragment while your app is in the foreground. Once you call `startService()`, the `Service` fires the `onStartCommand()` method and runs until the service is explicitly shut down.

Note that if your app targets API level 26 or higher, the system [imposes restrictions](https://developer.android.com/about/versions/oreo/background) on background services: a background app is not allowed to create a background service, and once the app has been in the background for several minutes the system stops its background services as if they had called `stopSelf()`. Work that must continue after the user leaves the app should use WorkManager or a foreground service started with `startForegroundService()`, as described in the [background tasks guide](https://developer.android.com/develop/background-work/background-tasks).

### Communicating with the Service

> **Deprecated:** `androidx.localbroadcastmanager` has been fully deprecated. Its [release notes](https://developer.android.com/jetpack/androidx/releases/localbroadcastmanager) state that "There will be no further releases of this library" and recommend replacing `LocalBroadcastManager` "with other implementations of the observable pattern", such as `LiveData` or reactive streams. The snippets below show the historical approach for existing code.

If an `Activity` or other component wants to communicate with a service, the [LocalBroadcastManager](https://developer.android.com/jetpack/androidx/releases/localbroadcastmanager) was traditionally used. The service can send messages through a local broadcast that will be received by the `Activity`. A broadcast can be sent anytime to the activity from a service with:

```java
public class MyCustomService extends Service {
    private ServiceHandler mServiceHandler;
    // ...
    private LocalBroadcastManager mLocalBroadcastManager;
    public static final String ACTION = "com.my.app.MyCustomService";

    // Fires when a service is first initialized
    public void onCreate() {
        super.onCreate();
        // ... setting up handler thread from before
        // Get access to local broadcast manager
        mLocalBroadcastManager = LocalBroadcastManager.getInstance(this);
    }

    // Fires when a service is started up
    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        mServiceHandler.post(new Runnable() {
            @Override
            public void run() {
                // Send broadcast out with action filter and extras
                Intent intent = new Intent(ACTION);
                intent.putExtra("result", "baz");
                mLocalBroadcastManager.sendBroadcast(intent);
                // If desired, stop the service
                stopSelf();
            }
        });
        // Keep service around "sticky"
        return START_STICKY;
    }

    // ...
}
```

This service is now sending this local broadcast message to any component that wants to listen for these messages based on the `ACTION` namespace. Next, we need to construct a new `BroadcastReceiver`, register to listen and define the `onReceive` method to handle the messages within our `Activity`:

```java
public class MainActivity extends Activity {
    // ...onCreate...

    @Override
    protected void onResume() {
        super.onResume();
        // Register for the particular broadcast based on ACTION string
        IntentFilter filter = new IntentFilter(MyCustomService.ACTION);
        LocalBroadcastManager.getInstance(this).registerReceiver(testReceiver, filter);
        // or `registerReceiver(testReceiver, filter)` for a normal broadcast
    }

    @Override
    protected void onPause() {
        super.onPause();
        // Unregister the listener when the application is paused
        LocalBroadcastManager.getInstance(this).unregisterReceiver(testReceiver);
        // or `unregisterReceiver(testReceiver)` for a normal broadcast
    }

    // Define the callback for what to do when message is received
    private BroadcastReceiver testReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            String result = intent.getStringExtra("result");
            Toast.makeText(MainActivity.this, result, Toast.LENGTH_SHORT).show();
        }
    };
}
```

Keep in mind that any activity or other component in this app can listen for the messages using this same approach. This is what makes the `BroadcastReceiver` a powerful approach for communication between services and activities. 

### Stopping the Service

Note that when a service is started, it has a lifecycle that's **independent of the component that started it** and the service can run in the background indefinitely, even if the component that started it is destroyed. As such, the service should stop itself when its job is done by calling `stopSelf()`, or the activity (or other component) can stop it by calling `stopService()`.

### Bound Services

In the section above, we outlined how to communicate between an activity and a service using the now-deprecated [LocalBroadcastManager](https://developer.android.com/jetpack/androidx/releases/localbroadcastmanager) to send and receive messages powered by the `Intent` messaging system. 

Note that there is an additional concept of a [bound service](https://developer.android.com/develop/background-work/services/bound-services) which allows components (such as activities) to bind to the service, send requests, receive responses, and even perform interprocess communication (IPC). The bound service returns an `IBinder` from `onBind()`, and the official guide describes three ways to define that interface:

* **Extend the `Binder` class:** the preferred technique when the service is private to your own app and runs in the same process as the client. The client receives the `Binder` and calls public methods on it (or on the `Service`) directly.
* **Use a `Messenger`:** for communicating across processes. The service defines a `Handler` that receives `Message` objects, and the `Messenger` wraps it in an `IBinder`. This is the simplest way to perform IPC, because the `Messenger` queues all requests into a single thread so the service doesn't have to be thread-safe.
* **Use [AIDL](https://developer.android.com/guide/components/aidl) directly:** only when the service must handle multiple requests from other processes simultaneously, in which case it must be thread-safe. The guide notes that AIDL isn't the best choice for most applications. 

For communication within a single process, the AndroidX release notes recommend replacing `LocalBroadcastManager` with an observable such as `LiveData` or reactive streams, noting that it "is an application-wide event bus and embraces layer violations in your app". `Messenger` and AIDL are mainly used when your app needs to **communicate to other processes** via IPC. 

### Learn More About Services

There is quite a bit more that can be done to configure services. See the [official services guide](http://developer.android.com/guide/components/services.html) for more of that detail.

## References

* <http://developer.android.com/guide/components/services.html>
* <http://developer.android.com/guide/components/processes-and-threads.html#Threads>
* <http://developer.android.com/training/multiple-threads/index.html>
* <http://www.techotopia.com/index.php/A_Basic_Overview_of_Android_Threads_and_Thread_handlers>
* <http://codetheory.in/android-handlers-runnables-loopers-messagequeue-handlerthread/>
* <http://stackoverflow.com/questions/7597742/what-is-the-purpose-of-looper-and-how-to-use-it>
* <http://developer.android.com/reference/java/util/concurrent/ExecutorService.html>
* <http://edisontus.blogspot.com/2014/01/simple-guide-to-executorservice.html>
* <http://codetheory.in/android-java-executor-framework/>
* <http://thegreyblog.blogspot.com/2011/12/using-threadpoolexecutor-to-parallelize.html>
* <http://developer.android.com/guide/components/bound-services.html>
* <http://stackoverflow.com/questions/25246185/what-is-more-efficient-broadcast-receiver-or-handler>
* <http://codetheory.in/android-interprocess-communication-ipc-messenger-remote-bound-services/>
* <http://www.intertech.com/Blog/using-localbroadcastmanager-in-service-to-activity-communications/>
* <http://blog.nikitaog.me/2014/10/11/android-looper-handler-handlerthread-i/>
* <http://blog.denevell.org/android-service-handler-tutorial.html>
* <http://nerds.weddingpartyapp.com/tech/2014/06/20/primer-threading-handlers-android/>