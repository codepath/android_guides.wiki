## Overview

The Android platform includes support for the Bluetooth network stack, which allows a device to wirelessly exchange data with other Bluetooth devices. The application framework provides access to the Bluetooth functionality through the Android Bluetooth APIs. These APIs let applications wirelessly connect to other Bluetooth devices, enabling point-to-point and multipoint wireless features.

Using the Bluetooth APIs, an Android application can perform the following:

 * Scan for other Bluetooth devices
 * Query the local Bluetooth adapter for paired Bluetooth devices
 * Connect to other devices through service discovery
 * Transfer data to and from other devices
 * Manage multiple connections

## Usage

In order to use Bluetooth features in your application, you must declare the appropriate permissions in your manifest. The permissions you need differ based on the API level your app targets.

For apps that **target Android 12 (API level 31) or higher**, declare the runtime permissions [`BLUETOOTH_SCAN`](https://developer.android.com/reference/android/Manifest.permission#BLUETOOTH_SCAN) (when looking for Bluetooth devices), [`BLUETOOTH_ADVERTISE`](https://developer.android.com/reference/android/Manifest.permission#BLUETOOTH_ADVERTISE) (when making the device discoverable), and [`BLUETOOTH_CONNECT`](https://developer.android.com/reference/android/Manifest.permission#BLUETOOTH_CONNECT) (when communicating with already-paired devices). The legacy `BLUETOOTH` and `BLUETOOTH_ADMIN` permissions should be declared with `android:maxSdkVersion="30"` so the system only requests them on older devices. See [Bluetooth permissions](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions) for the full guidance, including when `ACCESS_FINE_LOCATION` is still required (e.g. when `BLUETOOTH_SCAN` is not annotated with `usesPermissionFlags="neverForLocation"`).

```xml
<manifest ... >
  <!-- Request legacy Bluetooth permissions on older devices. -->
  <uses-permission android:name="android.permission.BLUETOOTH"
                   android:maxSdkVersion="30" />
  <uses-permission android:name="android.permission.BLUETOOTH_ADMIN"
                   android:maxSdkVersion="30" />

  <!-- Needed only if your app looks for Bluetooth devices. -->
  <uses-permission android:name="android.permission.BLUETOOTH_SCAN" />

  <!-- Needed only if your app makes the device discoverable. -->
  <uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />

  <!-- Needed only if your app communicates with already-paired devices. -->
  <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
</manifest>
```

### Set up bluetooth
1. Get the `BluetoothAdapter` via the system `BluetoothManager`. `BluetoothAdapter.getDefaultAdapter()` is deprecated — go through `BluetoothManager` instead. The `Context.getSystemService(Class)` overload used in Google's snippet was added in API 23, so on projects with `minSdk` below 23 use the backwards-compatible [`ContextCompat.getSystemService(...)`](https://developer.android.com/reference/androidx/core/content/ContextCompat#getSystemService(android.content.Context,java.lang.Class%3CT%3E)) from `androidx.core:core` (shown below).
```java
// Works on every supported API level — ContextCompat falls back to the
// String-based getSystemService(Context.BLUETOOTH_SERVICE) lookup below API 23.
BluetoothManager bluetoothManager =
        ContextCompat.getSystemService(this, BluetoothManager.class);
BluetoothAdapter bluetoothAdapter =
        bluetoothManager != null ? bluetoothManager.getAdapter() : null;
if (bluetoothAdapter == null) {
    // Device doesn't support Bluetooth
}
```
2. Enable Bluetooth. Register an [`ActivityResultLauncher`](https://developer.android.com/reference/androidx/activity/result/ActivityResultLauncher) for the `ACTION_REQUEST_ENABLE` intent — the older `startActivityForResult(...)`/`onActivityResult(...)` pair is [deprecated in favor of the Activity Result API](https://developer.android.com/training/basics/intents/result), which routes results to a lifecycle-aware callback instead of an integer request code.
```java
// Declare the launcher as a member initializer so it's registered before the
// host activity reaches the CREATED state. The launcher can be `launch(...)`ed
// any time after that.
private final ActivityResultLauncher<Intent> enableBtLauncher =
        registerForActivityResult(
                new ActivityResultContracts.StartActivityForResult(),
                result -> {
                    if (result.getResultCode() == RESULT_OK) {
                        // Bluetooth is now enabled — continue with discovery / connection.
                    } else {
                        // User declined, or enabling failed (RESULT_CANCELED).
                    }
                });

// Later — for example, from a button click handler or in onStart():
if (!bluetoothAdapter.isEnabled()) {
    Intent enableBtIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
    enableBtLauncher.launch(enableBtIntent);
}
```
A dialog appears requesting user permission to enable Bluetooth. If the user responds "Yes", the system begins to enable Bluetooth, and focus returns to your application once the process completes (or fails).

The lambda passed to `registerForActivityResult(...)` receives an [`ActivityResult`](https://developer.android.com/reference/androidx/activity/result/ActivityResult) — call `result.getResultCode()` to read the outcome. If enabling Bluetooth succeeds the code is `RESULT_OK`; if Bluetooth was not enabled due to an error (or the user responded "No") it is `RESULT_CANCELED`. There is no request-code constant to declare and no `onActivityResult(...)` override to implement — the AndroidX [`ComponentActivity`](https://developer.android.com/reference/androidx/activity/ComponentActivity) (and `Fragment`) registry restores the registration across configuration changes and process death automatically.

> Note: on Android 12 (API 31) and higher, launching `ACTION_REQUEST_ENABLE` from your app requires the `BLUETOOTH_CONNECT` runtime permission to have been granted by the user first — request it via the runtime permissions flow before calling `launch(...)`.

## Libraries

Check out these libraries for easy handling of Bluetooth in your apps:

 * [Android-BluetoothSPPLibrary](https://github.com/akexorcist/Android-BluetoothSPPLibrary) - Hardware developer? This is an easy way to use the Bluetooth Serial Port Profile
 * [RxAndroidBle](https://github.com/Polidea/RxAndroidBle) - Easily handle Bluetooth Low Energy

## References

* <https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview>
* <http://www.tutorialspoint.com/android/android_bluetooth.htm>
* <https://developer.android.com/develop/connectivity/bluetooth>
* <http://code.tutsplus.com/tutorials/create-a-bluetooth-scanner-with-androids-bluetooth-api--cms-24084>
* <http://www.intorobotics.com/how-to-develop-simple-bluetooth-android-application-to-control-a-robot-remote/>
* <https://github.com/palaima/AndroidSmoothBluetooth>
* <https://github.com/DeveloperPaul123/SimpleBluetoothLibrary>