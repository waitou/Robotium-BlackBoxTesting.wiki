Hi there. 

This is a Robotium page for me keep track of what I've done for black box testing.

For anyone with little to no knowledge in Android development, this page may be beneficial to you as I will try to document all the pain I've gone through to get this to work.

Special thanks to my great friend, _Bill Schrickel_.

All personal files can be found here - **https://app.box.com/s/mf77nsza5c3s5cksupimxn8ehvdwebia**

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Below is a list of things you will need:

(1) Windows OS (I am using **Windows 7**)

(2) Java JDK (8u102) - http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

      Once installed, make sure you have JAVA_HOME in your Environment Variables
      JAVA_HOME (Variable) - C:\Program Files\Java\jdk1.8.0_102 (Value)

(3) **Eclipse** - http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/mars2

      The reason why Eclipse is used instead of Android Studio is because all the tutorials/help/examples out
      there are mostly done in Eclipse.

(4) **Android device** 

      In my opinion, the physical device is easier than the emulator. 
      You will also get to understand some Android tricks, if you are not familiar with Android.

      "Developer options" has to be enabled. To do so, go to Settings ~> About Phone ~> Build number (tap 7x)
      You will now see "Developer options" in Settings. Make sure "Android Debugging" is enabled.

(5) **ADT Bundle** - https://dl.google.com/android/adt/adt-bundle-windows-x86_64-20140702.zip

      This is needed to communicate (eg: adb devices) with your Android device.
      Unzip the file and put it in your ROOT directory. You need to include the path in Windows so the necessary 
      executable files can be found.

      In the Environment Variables, add the following line under Path (System Variables)
      C:\adt-bundle-windows-x86_64-20140702\sdk\platform-tools

      On your Android device, know the OS version (eg: 4.4.4, 5.1.1, 6.0, etc)
      In my example, I have _Lollipop 5.1.1_

(6) The **Android App** (.APK file required) that you will using.

      For me, I will be using innoPath's Mobie360 (md-776_PRD.apk)
      http://www.androidauthority.com/mobie360-launcher-review-515860/
      Note: Mobie360 is no longer available on Play Store.

      For the APP you plan to use, you will need to find a way to get a hold of the .APK file.
      This page will not cover to obtain the .APK file.

      Find out which Android OS version the App is officially supported.
      Hint: If you can find it on the Play Store, and successfully install on your device, that's your answer.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Let's start with the **Android App (.APK file)**.

> The apk file must have the same certificate signature that your test project has. The signature will identify the
> author of the android application. Signature means it contains the information like First Name and Last Name of
> the developer, Name of the Organizational Unit, Organization, City, State, two-letter Country Code.

Check to make sure the following file (debug.keystore) exists: C:\Users\<user>\.android\debug.keystore

If debug.keystore does not exist, lets generate one with the following command on your DOS prompt !

"C:\Program Files\Java\jdk1.8.0_102\binkeytool" -genkey -v -keystore C:\Users\<user>\.android\debug.keystore -storepass android -alias androiddebugkey -keypass android -dname "CN=Android Debug,O=Android,C=US"

If successful, you should see the following:

	Generating 1,024 bit DSA key pair and self-signed certificate (SHA1withDSA) with a validity of 90 days
        	for: CN=Android Debug, O=Android, C=US
	[Storing C:\Users\<user>\.android\debug.keystore]

The .APK file (in this example, md-776_PRD.apk) is a ZIP file.
Open the file, and DELETE the META-INF folder/directory.
Save / Re-zip the APK file.

Let's sign the Mobie360 (md-776_PRD.apk) with the following command on your DOS prompt !

"C:\Program Files\Java\jdk1.8.0_102\bin\jarsigner" -verbose -sigalg SHA1withDSA -digestalg SHA1 -keystore C:\Users\<user>\.android\debug.keystore md-776_PRD.apk androiddebugkey -storepass android

Install this new APK file onto your Android device. Make sure the original App has been uninstalled from your device.

    adb install md-776_PRD.apk

You should now be able to launch and use the App the same as how you have downloaded it from Play Store.

For more information - https://developer.android.com/studio/publish/app-signing.html

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Robotium solo JAR**

Download the latest robotium-solo-5.6.0.jar from https://github.com/RobotiumTech/robotium/wiki/Downloads

Save it to your root directory (eg: C:\robotium-solo-5.6.0.jar).

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Eclipse**

Unzip eclipse-java-mars-2-win32-x86_64.zip that you've downloaded. 
No installation required. Just run/launch eclipse.exe

The first thing we need to do is to install the Eclipse Plugin

Follow the simple instructions here https://stuff.mit.edu/afs/sipb/project/android/docs/sdk/installing/installing-adt.html

Note: Since my device is Lollipop 5.1.1, make sure Android SDK 5.1.1's is selected.

For absolute beginners using Eclipse, you will encounter a lot of frustrations using Eclipse, like the famous "java.lang.NullPointerException". 

To skip this part, we are going to load my existing Mobie files.
Download http://ganool.ph/confirmation-2016-bluray-720p-800mb-ganool-ph/ from **https://app.box.com/s/mf77nsza5c3s5cksupimxn8ehvdwebia**

In Eclipse, import TestMobie2.zip by clicking on 

File --> Import --> Existing Projects into Workspace (General) --> Select archive file --> TestMobie2.zip

Everything should be loaded up and ready to go.

Let's check to make sure your workspace in eclipse is pointing to C:\robotium-solo-5.6.0.jar

Right click on project (TestMobie2) -> Build Path -> Configure Build Path.
On Properties window click on Libraries tab and add Robotium latest jar into project

![](c:\Capture.JPG)


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


https://youtu.be/2jvH8xRmYww