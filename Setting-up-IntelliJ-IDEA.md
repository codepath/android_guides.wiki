Android Studio is a version of JetBrain's [IntelliJ Community Edition](https://www.jetbrains.com/opensource/idea/) specifically tailored for Android development.  Installation instructions for Android Studio can be found [here](https://developer.android.com/studio/install).

IntelliJ IDEA contains all the features found in Android Studio.  Setup for Android development is, however, a bit more involved since it does not include the Android SDK by default.

## Prerequisites
* Install [Java 17 JDK or later](https://www.oracle.com/java/technologies/downloads/)
* Install [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
* Install [[Android SDK Tools|Installing-Android-SDK-Tools]]

## Configure IntelliJ IDEA
* Open IntelliJ IDEA
* Close all open project windows
* The IntelliJ Welcome screen will be displayed
  * Add required SDKs
  * Click on `Configure > Project Defaults > Project Structure`
    * ![welcome screen](https://raw.githubusercontent.com/codepath/android_guides/master/images/intellij_idea_welcome_screen.png)
  * Select `SDKs`
  * Add Java Development Kit
    * Click `+ > JDK`
      * ![Add JDK](https://raw.githubusercontent.com/codepath/android_guides/master/images/intellij_idea_add_sdk.png)
    * Note: Press `Cmd+Shift+.` to show hidden files in the file chooser dialog.
    * Navigate to the JDK location.  E.g., `/Library/Java/JavaVirtualMachines/jdk-17.jdk` on macOS.
    * Select the JDK folder
  * Add Android SDK
    * Click `+ > Android SDK`
    * Note: Press `Cmd+Shift+.` to show hidden files in the file chooser dialog.
    * Navigate to the Android SDK location. E.g., for Homebrew installations via the `android-commandlinetools` cask, use `$HOMEBREW_PREFIX/share/android-commandlinetools` — typically `/opt/homebrew/share/android-commandlinetools` on Apple Silicon or `/usr/local/share/android-commandlinetools` on Intel. (The older `android-sdk` cask was discontinued upstream and has been disabled in Homebrew since late 2024.)
    * Select the folder and accept the defaults presented
  * Click **OK**

## Create an Android Project
* On the welcome screen, click **Create new project** or select `File > New Project` from the menu bar.
* Select **Android** from the Project Type List on the left
* Select **Gradle:Android Module** from the options on the right
* ![project type selection](https://raw.githubusercontent.com/codepath/android_guides/master/images/intellij_idea_new_project_type.png)
* On the project details screen, specify:
  * Application name
  * Package name
  * Minimum, Target, Compile SDKs
  * ![project details](https://raw.githubusercontent.com/codepath/android_guides/master/images/intellij_idea_project_details.png)
* Select **Blank Activity** from the template screen.
* Accept or modify the subsequent defaults as necessary.
* When the project is opened, Gradle attempts to pull in any dependencies.  If there are errors:
  * In the error log, click on the recommended resolution.
  * ![missing repository](https://raw.githubusercontent.com/codepath/android_guides/master/images/intellij_idea_missing_dependency.png)

