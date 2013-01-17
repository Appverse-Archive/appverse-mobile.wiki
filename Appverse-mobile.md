## Ant and NAnt (iOS)
Ant targets for excecuting build.xml files provided in the projects. 
Handles compiling and deploying java code to target Android devices. 
More details to follow, basic example: 

_ant clean debug_

build/package code

_ ant debug install _

build and install/publish to target Android device

or 

_ant dinstall_

install/publish to target Android device

Note that an emulated target environment must be running, the install script will wait until the device is found. See next section. 

## Android SDK 
Contains Ant and Android emulator
Open source available here: http://developer.android.com/sdk/index.html
run sdk/tools/android and the Android SDK Manager will appear. Make sure you have Android version above v11. Current is Android 4.2 API 17

you must run android update project to create the manifest files. 
run the application and run the simulator for target environment: android v17  (any phone) 
name the target android-17 (found this name in the build.xml targets)

Note that a simulated device must be running before running the ant dinstall script. 
For a list of available targets, run avd
 
## iOS xCode
Xcode iOS libraries and Virtual devices 

## Xamarin Mono | MonoDevelop 
Required for csharp to native conversion
MonoDevelop be used to publish to IOS virtual device and so can Xcode


