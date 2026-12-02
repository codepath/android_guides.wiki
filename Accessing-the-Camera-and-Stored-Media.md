## Overview
 
This guide covers how to work with the camera and how to access media stored on the phone.

## Using the Camera

The [camera](http://developer.android.com/guide/topics/media/camera.html) implementation depends on the level of customization required:

 * The easy way - launch the camera with an intent, designating a file path, and handle the result with the [Activity Result API](https://developer.android.com/training/basics/intents/result).
 * The hard way - use the Camera API to embed the camera preview within your app, adding your own custom controls.

### Setup FileProvider

You must configure a `FileProvider` as shown in this [[section|Sharing-Content-with-Intents#sharing-files-with-a-fileprovider]]. The example below uses `com.codepath.fileprovider` and should match the `authorities` XML tag specified.

If you see a "INSTALL_FAILED_CONFLICTING_PROVIDER" error when attempting to run the app, change this to something unique, such as `com.codepath.fileprovider.YOUR_APP_NAME_HERE`, and also update the value in your XML tag to match.

### Using Capture Intent

In your AndroidManifest.xml, add the following `queries` block:

```xml
<manifest ...>

    <queries>
        <!-- Camera -->
        <intent>
            <action android:name="android.media.action.IMAGE_CAPTURE" />
        </intent>
    </queries>

</manifest>
```

Easy way works in most cases, using the intent to [launch the camera](http://developer.android.com/guide/topics/media/camera.html). The intent is launched with `cameraResultLauncher`, an `ActivityResultLauncher` that is registered in the result-handling snippet further below:

```java
public final String APP_TAG = "MyCustomApp";
public String photoFileName = "photo.jpg";
File photoFile;

public void onLaunchCamera(View view) {
    // create Intent to take a picture and return control to the calling application
    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
    // Create a File reference for future access
    photoFile = getPhotoFileUri(photoFileName);  

    // wrap File object into a content provider
    // required for API >= 24
    // See https://guides.codepath.com/android/Sharing-Content-with-Intents#sharing-files-with-a-fileprovider
    Uri fileProvider = FileProvider.getUriForFile(MyActivity.this, "com.codepath.fileprovider", photoFile);
    intent.putExtra(MediaStore.EXTRA_OUTPUT, fileProvider); 
    
    // If you launch an intent that no app can handle, your app will crash.
    // So as long as the result is not null, it's safe to use the intent.
    if (intent.resolveActivity(getPackageManager()) != null) {
        // Start the image capture intent to take photo
        cameraResultLauncher.launch(intent);
    }
}
```
```kotlin
val APP_TAG = "MyCustomApp"
val photoFileName = "photo.jpg"
var photoFile: File? = null

fun onLaunchCamera() {
    // create Intent to take a picture and return control to the calling application
    val intent = Intent(MediaStore.ACTION_IMAGE_CAPTURE)
    // Create a File reference for future access
    photoFile = getPhotoFileUri(photoFileName)

    // wrap File object into a content provider
    // required for API >= 24
    // See https://guides.codepath.com/android/Sharing-Content-with-Intents#sharing-files-with-a-fileprovider
    if (photoFile != null) {
        val fileProvider: Uri =
            FileProvider.getUriForFile(this, "com.codepath.fileprovider", photoFile!!)
        intent.putExtra(MediaStore.EXTRA_OUTPUT, fileProvider)

        // If you launch an intent that no app can handle, your app will crash.
        // So as long as the result is not null, it's safe to use the intent.
        if (intent.resolveActivity(packageManager) != null) {
            // Start the image capture intent to take photo
            cameraResultLauncher?.launch(intent)
        }
    }
}
```

### Create a File Reference

We need to define the `getPhotoFileUri()` function:

```java
// Returns the File for a photo stored on disk given the fileName
public File getPhotoFileUri(String fileName) {
    // Get safe storage directory for photos
    // Use `getExternalFilesDir` on Context to access package-specific directories.
    // This way, we don't need to request external read/write runtime permissions.
    File mediaStorageDir = new File(getExternalFilesDir(Environment.DIRECTORY_PICTURES), APP_TAG);

    // Create the storage directory if it does not exist
    if (!mediaStorageDir.exists() && !mediaStorageDir.mkdirs()){
       Log.d(APP_TAG, "failed to create directory");
    }

    // Return the file target for the photo based on filename
    File file = new File(mediaStorageDir.getPath() + File.separator + fileName);

    return file;
}
```
```kotlin
// Returns the File for a photo stored on disk given the fileName
    fun getPhotoFileUri(fileName: String): File {
        // Get safe storage directory for photos
        // Use `getExternalFilesDir` on Context to access package-specific directories.
        // This way, we don't need to request external read/write runtime permissions.
        val mediaStorageDir =
            File(getExternalFilesDir(Environment.DIRECTORY_PICTURES), APP_TAG)
    
        // Create the storage directory if it does not exist
        if (!mediaStorageDir.exists() && !mediaStorageDir.mkdirs()) {
            Log.d(APP_TAG, "failed to create directory")
        }
    
        // Return the file target for the photo based on filename
        return File(mediaStorageDir.path + File.separator + fileName)
    }
```

When the camera app finishes, the callback passed to `registerForActivityResult()` is called. `registerForActivityResult()` only registers that callback and returns the `ActivityResultLauncher` used above to launch the camera; register it unconditionally every time the activity is created, because the camera app may cause your process and activity to be destroyed and recreated before the result arrives:

```java
ActivityResultLauncher<Intent> cameraResultLauncher;

//Within the onCreate method
cameraResultLauncher = registerForActivityResult(
        new ActivityResultContracts.StartActivityForResult(),
        result -> {
            if (result.getResultCode() == RESULT_OK) {
                // by this point we have the camera photo on disk
                Bitmap takenImage = BitmapFactory.decodeFile(photoFile.getAbsolutePath());
                // RESIZE BITMAP, see section below
                // Load the taken image into a preview
                ImageView ivPreview = ivPostImg;
                ivPreview.setImageBitmap(takenImage);
            } else { // Result was a failure
                Toast.makeText(this, "Error taking picture", Toast.LENGTH_SHORT).show();
            }
        }
);
```

```kotlin
var cameraResultLauncher: ActivityResultLauncher<Intent>? = null

//Within the onCreate method
cameraResultLauncher = registerForActivityResult(StartActivityForResult()) { 
    result: ActivityResult ->
        if (result.resultCode == RESULT_OK) {
            // by this point we have the camera photo on disk
            val takenImage = BitmapFactory.decodeFile(photoFile!!.absolutePath)
            // RESIZE BITMAP, see section below
            // Load the taken image into a preview
            val ivPreview = ivPostImage
            ivPreview!!.setImageBitmap(takenImage)
        } else { // Result was a failure
            Toast.makeText(this, "Error taking picture", Toast.LENGTH_SHORT).show()
        }
    }
```

Check out the official [Photo Basics](http://developer.android.com/training/camera/photobasics.html) guide for more details.

### Loading the Bitmap

In certain cases, when loading a bitmap with `BitmapFactory.decodeFile(file)` decoding the Bitmap in memory may actually cause a crash with an `OutOfMemoryError: Failed to allocate` error. Check out the  [Loading Bitmaps Efficiently](http://developer.android.com/training/displaying-bitmaps/load-bitmap.html) guide and this [stackoverflow post](http://stackoverflow.com/questions/29624487/java-lang-outofmemoryerror-failed-to-allocate-a-31961100-byte-allocation-with-1) for an overview of the solutions.

### Resizing the Picture

Photos taken with the Camera intent are often quite large and take a very long time to load from disk. After taking a photo, you should strongly consider [[resizing the Bitmap|Working-with-the-ImageView#scaling-a-bitmap]] to a more manageable size and then **storing that smaller bitmap to disk**. We can then use that resized bitmap before displaying in an `ImageView`.

Resizing a large bitmap and writing to disk can be done with:

```java
// `getPhotoFileUri` (defined above) returns a plain File reference; no Uri is
// needed for local file access — only cross-app sharing requires a FileProvider Uri.
File takenPhotoFile = getPhotoFileUri(photoFileName);
// by this point we have the camera photo on disk
Bitmap rawTakenImage = BitmapFactory.decodeFile(takenPhotoFile.getAbsolutePath());
// See BitmapScaler.java: https://gist.github.com/nesquena/3885707fd3773c09f1bb
Bitmap resizedBitmap = BitmapScaler.scaleToFitWidth(rawTakenImage, SOME_WIDTH);
```

Then we can write that smaller bitmap back to disk with:

```java
// Configure byte output stream
ByteArrayOutputStream bytes = new ByteArrayOutputStream();
// Compress the image further
resizedBitmap.compress(Bitmap.CompressFormat.JPEG, 40, bytes);
// Create a new file for the resized bitmap (`getPhotoFileUri` defined above)
File resizedFile = getPhotoFileUri(photoFileName + "_resized");
resizedFile.createNewFile();
FileOutputStream fos = new FileOutputStream(resizedFile);
// Write the bytes of the bitmap to file
fos.write(bytes.toByteArray());
fos.close();
```

Now, we can store the path to that resized image and load that from disk instead for much faster load times.

### Rotating the Picture

When using the Camera intent to capture a photo, the picture is always taken in the orientation the camera is built into the device. To get your image rotated correctly you'll have to read the orientation information that is stored into the picture (EXIF meta data) and perform the following transformation using the [ExifInterface Support Library](https://android-developers.googleblog.com/2016/12/introducing-the-exifinterface-support-library.html):

```java
public Bitmap rotateBitmapOrientation(String photoFilePath) {
    // Create and configure BitmapFactory
    BitmapFactory.Options bounds = new BitmapFactory.Options();
    bounds.inJustDecodeBounds = true;
    BitmapFactory.decodeFile(photoFilePath, bounds);
    BitmapFactory.Options opts = new BitmapFactory.Options();
    Bitmap bm = BitmapFactory.decodeFile(photoFilePath, opts);
    // Read EXIF Data
    ExifInterface exif = null;
    try {
      exif = new ExifInterface(photoFilePath);
     } catch (IOException e) {
      e.printStackTrace();
     }
    String orientString = exif.getAttribute(ExifInterface.TAG_ORIENTATION);
    int orientation = orientString != null ? Integer.parseInt(orientString) : ExifInterface.ORIENTATION_NORMAL;
    int rotationAngle = 0;
    if (orientation == ExifInterface.ORIENTATION_ROTATE_90) rotationAngle = 90;
    if (orientation == ExifInterface.ORIENTATION_ROTATE_180) rotationAngle = 180;
    if (orientation == ExifInterface.ORIENTATION_ROTATE_270) rotationAngle = 270;
    // Rotate Bitmap
    Matrix matrix = new Matrix();
    matrix.setRotate(rotationAngle, (float) bm.getWidth() / 2, (float) bm.getHeight() / 2);
    Bitmap rotatedBitmap = Bitmap.createBitmap(bm, 0, 0, bounds.outWidth, bounds.outHeight, matrix, true);
    // Return result
    return rotatedBitmap;
}
```

See [this guide](http://stackoverflow.com/a/12933632/313399) for the source for this answer. Be aware that on certain devices even the EXIF data isn't set properly, in which case you should [checkout this workaround](http://stackoverflow.com/a/8864367/313399) for a fix. You can [read more here about the ExifInterface Support Library](https://android-developers.googleblog.com/2016/12/introducing-the-exifinterface-support-library.html).

### Checking image type

If you need to lookup the image type, there is the `guessContentTypeFromStream()` in the Java library that allows you to get back the mime type (i.e. `image/jpeg`).   It will read the first 16 bytes to determine the type of file.  In order to use this API call, you must pass in a `BufferedInputStream()` which supports the `mark()` and `reset()` method calls required for the `guessContentTypeFromStream()` to work.

```java
// need BufferedInputStream() to satisfy the `markSupported()` condition described in 
// http://hg.openjdk.java.net/jdk9/dev/jdk/file/3f00e1b74464/src/java.base/share/classes/java/net/URLConnection.java#l1447
BufferedInputStream bis = new BufferedInputStream(new FileInputStream(file));
String contentType = URLConnection.guessContentTypeFromStream(bis);
```

### Applying Filters to Images

For applying filters to your captured images, check out the following libraries:

 * [CameraFilter](https://github.com/nekocode/CameraFilter) - Realtime camera filters. Process frames by OpenGL shaders.
 * [photofilter](https://github.com/mukeshsolanki/photofilter) - Apply filters to images after they are captured.

### Saving to External Storage

If you sure to enable access to the external storage to save to the public image, you must add this permission to your `AndroidManifest.xml` file:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
  ...>
    <!- ... -->

    <!--- requesting the WRITE_EXTERNAL_STORAGE permission will also include READ_EXTERNAL_STORAGE permission -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

    <!- ... -->
</manifest>
```

**Note:** The permissions model has changed starting in Marshmallow. If your `targetSdkVersion` >= `23` and you are running on a Marshmallow (or later) device, you may need to [[enable runtime permissions|Managing-Runtime-Permissions-with-PermissionsDispatcher]]. You should also read more about the [[runtime permissions changes|Understanding-App-Permissions#runtime-permissions]].

### Building a Custom Camera

Instead of using the capture intent to capture photos "the easy way", a custom camera can be built directly into your app. For new apps, the official [CameraX overview](https://developer.android.com/media/camera/camerax) recommends starting with CameraX, a Jetpack library that provides a consistent, easy-to-use API across the vast majority of Android devices, back to Android 5.0 (API level 21). See the [Getting Started with CameraX codelab](https://developer.android.com/codelabs/camerax-getting-started) and the [CameraX sample apps](https://github.com/android/camera-samples).

For lower-level control you can use the [Camera2 API](https://developer.android.com/reference/android/hardware/camera2/package-summary) directly, but a custom camera built this way is much more complicated to implement. Google's older [Camera2Basic sample](https://github.com/googlearchive/android-Camera2Basic) and its [CameraView](https://github.com/google/cameraview) library are both archived on GitHub, and CameraView is marked deprecated. There is also a [Google video overview of Camera2](https://www.youtube.com/watch?v=Xtp3tH27OFs) which explains how `Camera2` works.  

There are a number of `Camera2` tutorials you can review:

 * [Android Camera Tutorial](http://inducesmile.com/android/android-camera-api-tutorial/)
 * [Android Camera2 Tutorial](http://coderzpassion.com/android-working-camera2-api/)
 * [Android Camera2 Video Tutorial](https://www.youtube.com/watch?v=dfeencf-TpM)
 * [Camera2 Explained](http://pierrchen.blogspot.com/2015/01/android-camera2-api-explained.html)

There are also a number of third-party libraries available to make custom cameras easier:

 * [CameraKit](https://www.camerakit.website/)
 * [EasyCamera](https://github.com/Glamdring/EasyCamera) (Camera 1 API)
 * [SquareCamera](https://github.com/boxme/SquareCamera) (Camera 1 API)
 * [Many other libraries](http://android-arsenal.com/tag/141)

Leveraging `Camera2` or the libraries above, apps can develop a camera that functions in anyway required including custom overlays for depositing checks, taking pictures with a particular form factor, or scanning custom barcodes.

## Accessing Stored Media

Similar to the camera, the media picker implementation depends on the level of customization required:

 * The easy way - launch the Gallery with an intent, and get the media URI in onActivityResult.
 * The hard way - fetch thumbnail and full-size URIs from the MediaStore ContentProvider.

**Note:** For picking images and videos, Android now provides the [photo picker](https://developer.android.com/training/data-storage/shared/photo-picker), which lets users grant your app access to only the items they select instead of their entire media library. Launch it with the `PickVisualMedia` (single item) or `PickMultipleVisualMedia` (multiple items) activity result contract from `androidx.activity` 1.7.0 or higher; on devices where the photo picker isn't available, the library falls back to the `ACTION_OPEN_DOCUMENT` intent action.

Make sure to enable access to the external storage first before using the camera (**Note:** The permissions model has changed starting in Marshmallow. If your `targetSdkVersion` >= `23` and you are running on a Marshmallow (or later) device, you may need to [[enable runtime permissions|Managing-Runtime-Permissions-with-PermissionsDispatcher]]. You should also read more about the [[runtime permissions changes|Understanding-App-Permissions#runtime-permissions]]):

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
  ...>
    <!- ... -->

    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

    <!- ... -->
</manifest>
```

Easy way is to use an intent to launch the gallery:

```java
// PICK_PHOTO_CODE is a constant integer
public final static int PICK_PHOTO_CODE = 1046;

// Trigger gallery selection for a photo
public void onPickPhoto(View view) {
    // Create intent for picking a photo from the gallery
    Intent intent = new Intent(Intent.ACTION_PICK,
        MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
    
    // If you call startActivityForResult() using an intent that no app can handle, your app will crash.
    // So as long as the result is not null, it's safe to use the intent.
    if (intent.resolveActivity(getPackageManager()) != null) {
       // Bring up gallery to select a photo
       startActivityForResult(intent, PICK_PHOTO_CODE);
    }
}

public Bitmap loadFromUri(Uri photoUri) {
    Bitmap image = null;
    try {
        // check version of Android on device
        if(Build.VERSION.SDK_INT > 27){
            // on newer versions of Android, use the new decodeBitmap method
            ImageDecoder.Source source = ImageDecoder.createSource(this.getContentResolver(), photoUri);
            image = ImageDecoder.decodeBitmap(source);
        } else {
            // support older versions of Android by using getBitmap
            image = MediaStore.Images.Media.getBitmap(this.getContentResolver(), photoUri);
        }
    } catch (IOException e) {
        e.printStackTrace();
    }
    return image;
}

@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {
    if ((data != null) && requestCode == PICK_PHOTO_CODE) {
        Uri photoUri = data.getData();

        // Load the image located at photoUri into selectedImage
        Bitmap selectedImage = loadFromUri(photoUri);

        // Load the selected image into a preview
        ImageView ivPreview = (ImageView) findViewById(R.id.ivPreview);
        ivPreview.setImageBitmap(selectedImage);
    }
}
```

Check out [this Stack Overflow post](http://stackoverflow.com/questions/5309190/android-pick-images-from-gallery/5309217#5309217) for an alternate approach using mimetypes to restrict content user can select.

### Selecting Multiple Images from Gallery

First, we can add the `Intent.EXTRA_ALLOW_MULTIPLE` flag to an `ACTION_GET_CONTENT` intent. The `EXTRA_ALLOW_MULTIPLE` documentation refers to `ACTION_GET_CONTENT` and `ACTION_OPEN_DOCUMENT`, not `ACTION_PICK`, so this example uses `ACTION_GET_CONTENT` instead of the `ACTION_PICK` intent from the example above:

```java
Intent intent = new Intent(Intent.ACTION_GET_CONTENT);
intent.setType("image/*");
intent.putExtra(Intent.EXTRA_ALLOW_MULTIPLE, true);
startActivityForResult(Intent.createChooser(intent, "Select Picture"), PICK_PHOTO_CODE);
```

and then inside of `onActivityResult`, we can access all the photos selected with:

```java
@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (data != null && data.getClipData() != null) {
        ClipData mClipData = data.getClipData();
         mArrayUri = new ArrayList<Uri>();
         mBitmapsSelected = new ArrayList<Bitmap>();
         for (int i = 0; i < mClipData.getItemCount(); i++) {
             ClipData.Item item = mClipData.getItemAt(i);
             Uri uri = item.getUri();
             mArrayUri.add(uri);
             // Use the loadFromUri method from above
             Bitmap bitmap = loadFromUri(uri);
             mBitmapsSelected.add(bitmap);
         }
    }
}
```

**Note:** that you may need to [load the selected bitmaps efficiently](https://developer.android.com/training/displaying-bitmaps/load-bitmap.html) or [[resize them|Working-with-the-ImageView#scaling-a-bitmap]] if they are large images to avoid encountering `OutOfMemoryError` exceptions. 

### Custom Gallery Selector

Alternatively, we can use a custom gallery selector that is implemented inside of our application to take full control over the gallery picking user experience. Check out [this custom gallery source code gist](https://gist.github.com/nesquena/55f3d8c87759f10a5343e3bb478f8858) or [older libraries wrapping this up](https://github.com/luminousman/MultipleImagePick) for reference. You can also take a look at [older tutorials on custom galleries](http://geekonjava.blogspot.com/2015/10/easy-multiple-image-pick-android.html). 

### File Pickers

For allowing users to pick files from their system or online services, check out these helpful filepicker libraries:

 * [Android-FilePicker](https://github.com/DroidNinja/Android-FilePicker)
 * [MaterialFilePicker](https://github.com/nbsp-team/MaterialFilePicker)

These allow users to pick files beyond just images and are easy to drop into any app.

## References

 * <http://developer.android.com/guide/topics/media/camera.html>
 * <http://developer.android.com/reference/android/hardware/Camera.html>
