# 1. Get all the tools
1. Download [Git](https://git-scm.com/), if you’re on Windows
2. Download [Android Studio](https://developer.android.com/studio/)
3. Send us an E-Mail, so we can invite you to our project management tools. We use Trello and Slack.

# 2. Install Android Studio
1. [Go here to install Android Studio.](https://developer.android.com/studio/)
2. Do a fresh install according to your operating system.
3. Use recommended options

ℹ️ If you’re on a **Mac** you might need to install [J](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)[DK (Java Development Kit)](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

# 3. Clone the repository 
Now you can clone the project onto your computer. Select the repository folder of your choice by navigating to the location inside your terminal like this:


    cd path/to/your/repo/folder

Then clone the project. You might be prompted to install developer tools. Hit OK. Then clone the repo again. You now are the owner of a local copy of the repository! Yay! 🎉

Please check out the `develop` branch, it’s the main development branch we’re working on. The master branch is not up to date.

# 4. Set up Android Studio
## A. Import the project in Android Studio
1. Select Import project (Gradle, Eclipse ADT, etc) → Find and select the project folder of your repository. It is called klangfang-android
2. The project will open and start syncing. On the bottom of Android Studio a Build / Sync window will open if there are any problems with syncing the project. Android Studio will tell you the problems and provide you with blue links to fix the problems. Fix all the problems by clicking on the links. 

If you see warnings marked by a ⚠️ just ignore them for now. They are not critical. 

## B. Install a Virtual Device
When coding, we need to test if our code is doing the right things. For testing, we need to set up a virtual device (phone simulator) or plug in our real phone.

1. On the top right of Android Studio, hit the **Play-Button.**
2. A window will appear. Hit **Create new virtual device** on the bottom left.
3. Select a **device** that you want to install. For example the Pixel 2
4. Hit **Next.** Then select an **Android version**, that you want to install on this device. For example Pie (API 28). The virtual device will now be installed. Once it’s finished, you can select the device whenever you want to run your app.

ℹ️ If your graphic card isn’t good enough, you will be shown a GPU error. In this case, you need to use your real phone instead of the simulator – or try different simulators.

# 5. Set up your smartphone for testing

1. Take your Android smartphone and open the settings app. Look for "System" (you may need search it in the search bar) → Find the build number and hit it multiple times, to enable **Developer Settings**
2. Open Developer Settings and enable **USB Debugging.**
3. Connect your smartphone to your computer via USB. Allow the USB Connection and hit **Remember this Computer.**
4. Hit the **Play-Button** in Android Studio. Your smartphone should be displayed in the list. If you build the project now, it should install the app on your device.
5. 💡 If your Smartphone is too old, you need a lower SDK version. Change it in Gradle Scripts → build.gradle (Module: app)
    
      android {
        defaultConfig {
        minSdkVersion 24 // Set to lower number, e.g. 23
        }

**You're ready to start developing!** 🤘
 
# 5. Troubleshooting
## Android Studio shows: [Version Control mapping](https://stackoverflow.com/questions/43732446/registered-as-a-git-root-but-no-git-repositories-were-found-there)

![A window that pops out on the right bottom of the screen.](https://paper-attachments.dropbox.com/s_52C7682EC7D5B037BEAAA3744B05BB25276509CB08A554CCD5A152FFF9D9DC18_1548008834790_Screen+Shot+2019-01-20+at+19.26.28.png)

You cloned the project, but Android Studio is telling you in the event log: or you generally see [red files](https://stackoverflow.com/questions/25246043/android-studio-all-file-names-in-project-are-red-but-there-are-no-errors) in your file structure.

**Solution**
This is most probably a Git Version Control problem. It could occur if you clone the project using HTTPS. If you did that, please don’t hesitate to ask us about it. We will help you configure your repository with an SSH Key.


## Emulator not working
Select an older phone with less resolution:
https://stackoverflow.com/questions/16717064/emulator-in-android-studio-doesnt-start

## Some lines in the code are marked red. 
Some lines in the code are marked red. They start with android: or tools:

**Solution**
Most probably you did **open** the project instead of **importing** it. Go to File → Close project
You will see the standard Welcome-Screen. Follow the instructions described [here.](https://paper.dropbox.com/doc/Getting-Started-with-Klangfang--AXZir6U3FTyvZCDEuIRnAV23Ag-YULrqvTJj2QwwNnwSzXiZ#:uid=784154460990366530335766&h2=A.-Import-the-project-in-Andro)

## Split APK Error when trying to build app:
`…/klangfang-android/app/build/intermediates/instant_run_split_apk_resources/debug/instantRunSplitApkResourcesDebug/out/slice_6/resources_ap`

**Solution:**
Open the Settings or Preferences dialog. Navigate to Build, Execution, Deployment > Instant Run. Uncheck the box next to Enable Instant Run.
*Source: https://stackoverflow.com/questions/42672157/how-to-stop-installation-of-multiple-slice-apk-in-android-studio-2-3*


## Build errors (run tasks is red)
- Delete APK Cache: go to Gradle → clean everywhere
- Instant Run Error (⚡) 
- Disable Instant Run in Settings 
- Build again (should take some time now)
- App should be able to start now