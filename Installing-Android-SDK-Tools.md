The Android SDK is split into several packages: **Platform Tools** (`adb`, `fastboot`, `logcat`), **Build Tools** (`aapt2`, `apksigner`, `zipalign`, `d8`/`r8`), the per-API-level **Platforms**, and the **Command-Line Tools** (`sdkmanager`, `avdmanager`, `apkanalyzer`, `lint`). The legacy `tools/` package — which provided the old `android` CLI, `ddms`, `hierarchyviewer`, and `draw9patch` — was [deprecated and replaced by the `cmdline-tools` package in February 2020](https://developer.android.com/tools/releases/cmdline-tools); the `android` command itself was removed in SDK Tools revision 25.3.0 (March 2017). This page covers headless installs of the new `cmdline-tools` package; if you have [Android Studio](https://developer.android.com/studio) installed, use its built-in [SDK Manager](https://developer.android.com/studio/intro/update) instead and skip the rest of this page.

## Installing the Android SDK (via Homebrew)

On macOS, the [`android-commandlinetools` Homebrew cask](https://formulae.brew.sh/cask/android-commandlinetools) installs the command-line tools. This cask replaced the older `android-sdk` cask, which was retired alongside Google's deprecation of the `tools/` package:

```bash
brew install --cask android-commandlinetools
```

By default the SDK root is `$HOMEBREW_PREFIX/share/android-commandlinetools` (`/opt/homebrew/share/android-commandlinetools` on Apple Silicon, `/usr/local/share/android-commandlinetools` on Intel). Export that as `ANDROID_HOME` and add the tool directories to your `PATH` — see [the environment variables section below](#setting-environment-variables).

## Installing the Android SDK (Manual Way)

Use the manual flow on a headless build machine (CI, Docker image, remote box) where you don't want the full IDE.

### 1. Download the Command-Line Tools

Download the **Command line tools only** package for your OS from the [Android Studio downloads page](https://developer.android.com/studio#command-line-tools-only). The current files follow the pattern `commandlinetools-{linux,mac,win}-<build>_latest.zip`. For example, to fetch the Linux build:

```bash
wget https://dl.google.com/android/repository/commandlinetools-linux-14742923_latest.zip
```

Substitute `mac` or `win` for `linux`, and check the downloads page for the latest build number — `14742923` is the current revision at the time of writing and changes with each `cmdline-tools` release.

### 2. Arrange the Files

The `sdkmanager` tool requires the [exact directory layout](https://developer.android.com/tools/sdkmanager) `cmdline-tools/latest/`. The zip extracts to a top-level `cmdline-tools/` directory whose contents must be moved into a `latest/` subdirectory under your SDK root:

```bash
mkdir -p ~/android-sdk/cmdline-tools
unzip commandlinetools-linux-14742923_latest.zip -d /tmp/cltools
mv /tmp/cltools/cmdline-tools ~/android-sdk/cmdline-tools/latest
```

The final layout should be:

```
~/android-sdk/
└── cmdline-tools/
    └── latest/
        ├── bin/             # sdkmanager, avdmanager, apkanalyzer, lint, ...
        ├── lib/
        ├── NOTICE.txt
        └── source.properties
```

### 3. Setting Environment Variables

The current variable is `ANDROID_HOME`; [`ANDROID_SDK_ROOT` is deprecated](https://developer.android.com/tools/variables) (Android Studio and the Android Gradle Plugin will warn if both are set inconsistently). Add the following to `~/.bash_profile`, `~/.zshrc`, or whichever shell config you use, and reload it with `source`:

```bash
# Android
export ANDROID_HOME=$HOME/android-sdk
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools
```

### 4. Install Platforms and Build Tools

Use [`sdkmanager`](https://developer.android.com/tools/sdkmanager) to install the platform tools, a build-tools version, and a platform SDK. Match the versions to your project's `compileSdkVersion` / `buildToolsVersion`:

```bash
sdkmanager --update
sdkmanager "platform-tools" "platforms;android-34" "build-tools;34.0.0"
sdkmanager --licenses
```

Useful follow-ups:

- `sdkmanager --list` shows every installed and available package.
- `sdkmanager "ndk;26.1.10909125"` installs an NDK side-by-side release.
- `sdkmanager --uninstall "build-tools;33.0.2"` removes a package.

### Linux Dependencies

Some Android SDK binaries (notably parts of the emulator and historical build-tools binaries) ship as 32-bit executables, so on 64-bit Linux you may need the i386 multiarch runtime libraries. On Debian / Ubuntu:

```bash
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libc6:i386 libstdc++6:i386 zlib1g:i386
```

You will also need a JDK. Current Android Gradle Plugin versions require JDK 17:

```bash
sudo apt-get install openjdk-17-jdk
```
