Reminder: Ensure all [[Required apps]] are installed. 


Download [Appverse-mobile](https://github.com/Appverse/appverse-mobile) from GitHub. 
Appverse-mobile is a the part of the appverse project responsible for deploying app verse Apps to the various platforms/devices. 

## If you've not used GitHub before:  
For developers on a Mac there's a handy Mac client called GitHub that uses the Github Clone button on the top of the project page that provides a GUI to manage your various Github projects. 
For developers using Eclipse/IntelliJ and others, you can download the project directly and import in your favorite IDE, or use a GitHub plugin. 

Please read Terms of Service for Contributors here or Fork the project. 



## Hello World application: AppverseTwitter
Compile and publish the Sample applications 


This gives you a quick app installation for demonstration and appraisal of appverse and validates your system meets all correctly configured for Android/iOS installation before creating your own apps from the appverse archetype.

If you are new to mobile this is an excellent walkthrough for learning Android and iOS deployment. 

If you are new to Appverse this is an excellent opportunity to confirm that the deployed apps have an identical look & feel across multiple devices.


### Target: Android 
Note that there currently is a compile error in the Android Sample. Please comment out the line in error. 

start an android phone emulator with Android SDK's Android AVD Manager
(the phone should appear on your screen and it will take several minutes for the OS to boot)

in appverse-mobile/appverse-samples/AppverseTwitter_Eclipse
 
run android update project to create manifest file if not present

run ant clean debug install 

or 

run ant installd (if alread compiled)

If the phone is done booting the install will the app and a success message will appear. 

Open and Test run the Twitter App. 



### Target: iOS

Open MonoDevelop and open the 'solution' 
Compile and Run as (against target environment debug-iPhone or other device)
 
target Release requires Mono license (?) and iPhone release requires Apple Developer license. 

The iOS device simulation will appear on screen and appear as real life counterpart. 

Open and Test run the Twitter App. 

 





