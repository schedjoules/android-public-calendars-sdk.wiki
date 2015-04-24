# 5 minutes install

These are the instructions for how to build a SchedJoules calendar store app within 5 minutes. This tutorial uses Eclipse but Android Studio or other IDEs should work as well.  The following commands assume that your SchedJoules workspace is located in `~/SchedJoules`.

# Before you start the clock

Before you begin please make sure you've

* properly set up Eclipse (or any other IDE with support for Android development),
* properly configured the Android Development Tools [ADT Plugin](http://developer.android.com/tools/sdk/eclipse-adt.html) for your IDE,
* installed a GIT plugin for your IDE or you know how to use the `git` shell command,
* received your SchedJoules API Token,
* found your Play Store license key.

Also make sure you have a working internet connection.

# Step 1: Clone the SDK

First, clone the SchedJoules Android SDK and all submodules into your workspace. The clone URL is `https://github.com/schedjoules/Android-SDK.git`.

### On the command line

Just go to your workspace and clone the repository. Don't forget to update the submodules as well.

```
cd
mkdir SchedJoules
cd SchedJoules
git clone https://github.com/schedjoules/Android-SDK.git
cd Android-SDK
git submodule init
git submodule update
```

Now import the projects `SchedJoules-SDK` and `color-picker` in your IDE.

### In Eclipse

Open Git view and choose to clone an existing repository

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import1.png "Open Git View and choose to clone an existing repository")

Enter (or copy & paste: `https://github.com/schedjoules/Android-SDK.git`) the location of the SchedJoules Android SDK

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import2.png "Enter the location of the SchedJoules Android SDK")

Hit "Next"

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import3.png "Hit next")

Finish, but don't forget to clone submodules as well.

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import4_h.png "Finish, but don't forget to clone submodules as well")

Import projects from this repository.

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import5.png "Import projects from this repository.")

...

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import6.png)

Select the projects `color-picker` and `SchedJoules-SDK`, you won't need the other projects.

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import7.png "Select the projects color-picker and SchedJoules-SDK")

Update the Android Support Library for both projects.

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import8.png "Update the Android Support Library for both projects")

If you still have error markers, you may have to clean the project.

![alt text](https://raw.githubusercontent.com/schedjoules/Android-SDK/master/5-minutes-install/import9.png "If you still have error markers, you may have to clean the project")

# Step 2: Create the App Project

The easiest way to create an app is by copying the existing Demo project.

# Step 3: Configure the App

## Replace icon files

Ensure that you replace all `ic_launcher.png` files in all `drawable-*` directories and the `miniicon.png` in `drawable`. If you choose a different file name for the icons, don't forget to update `res/xml/authenticator.xml` and your `AndroidManifest.xml`.

# Congratulations

Congratulations, your SchedJoules calendar store app is now ready to run. Before you can publish it you still need to do a few things:


* properly obfuscate API Token and Play Store license key. These keys should not appear in plain text in your final build, so ensure you obfuscate them properly. Consider to use [DexGuard](http://www.saikoa.com/dexguard)
* upload In-App Products


