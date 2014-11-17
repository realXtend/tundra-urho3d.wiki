# Installing Dependencies

### Android SDK

Download and run the [Android SDK installer](https://developer.android.com/sdk/index.html). You can click the "GET THE SDK FOR AN EXISTING IDE" section if you don't want to install Eclipse/Android Studio IDE with the SDK. For building Tundra you wont be needing any Android specific IDEs.

**Version note:** Version `23.0.5` is the latest version tested to work. Please report an issue if you install a later one which does not work with these instructions.

We will refer to the install directory as `<ANDROID_SDK_INSTALL_DIR>` from now on. The default Windows location will be `C:\Program Files (x86)\Android\android-sdk`.

### Android NDK

Download and run the [Android NDK installer](https://developer.android.com/tools/sdk/ndk/index.html). You should pick the appropriate 32 or 64-bit version for Windows. 64bit version has been tested to work.

**Version note:** Version `r10c` is the latest version tested to work. Please report an issue if you install a later one which does not work with these instructions. Especially on the NDK Google does not provide easy to find links for anything but the latest release.

We will refer to the install directory as `<ANDROID_NDK_INSTALL_DIR>` from now on.

### Ant

Ant is a build tool that is used frequently in Android development. With our C++ code base it will be used to build of the small Java part that will bootstrap the C++ application up and running.

Even if Ant is a essential part of the Android development experience, it is not shipped with the Android SDK. Download and run the [Ant installer](http://ant.apache.org/bindownload.cgi).

We will refer to the install directory as `<ANT_INSTALL_DIR>` from now on.

### Make

Make is a built tool for C/C++. Android NDK will provide the cross compilation tools, make will be using tools as instructed by the projects Makefile. Make is traditionally a Linux tool but with cross compilation we will need a Windows version of it.

Android NDK provides the `make` tool, however we have experienced the tool freezing in the build if you use `-jN` where N>0. You can also use [MinGW installer](http://sourceforge.net/projects/mingw/files/latest/download).

We will refer to the directory where `make` is with `<MAKE_DIR>` from now on. If you are using the NDK it will be `<ANDROID_NDK_INSTALL_DIR>\prebuilt\windows-x86_64\bin` or with MinGW `<MINGW_INSTALL_DIR>\msys\1.0\bin`.

# Setting up the Environment

We need to be able to call a lot of tools during the building from the above dependencies. This means we need to populate a few environment variables and add locations to `PATH`.

### New Environment Variables

* Set `ANDROID_SDK` to `<ANDROID_SDK_INSTALL_DIR>`
* Set `ANDROID_NDK` to `<ANDROID_NDK_INSTALL_DIR>`

### PATH

Add the following to `PATH` environment variable: `%ANDROID_SDK%\tools;%ANDROID_SDK%\platform-tools;%MAKE_PATH%;%ANT_PATH%`.

### Example batch script to not pollute PATH permanently

Most developers don't like to pollute their `PATH` permanently if they are not going to use the tools very frequently. Here is a `SetupAndroidEnv.cmd` that you can save into `<TUNDRA_REPO>\tools\Windows` to make life a little easier.

```
set ANDROID_NDK=<ANDROID_NDK_INSTALL_DIR>
set ANDROID_SDK=<ANDROID_SDK_INSTALL_DIR>

set PATH=%ANDROID_SDK%\tools;%ANDROID_SDK%\platform-tools;%MAKE_DIR%;%ANT_INSTALL_DIR%\bin;%PATH%

:: Work around for make hanging one >1 -j. Comment below line if make freezes on you.
:: set TUNDRA_DEPS_CPUS=1
```