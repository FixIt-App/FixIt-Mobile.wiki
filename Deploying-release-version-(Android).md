# Deploying release version

## Requirements
* Ionic
* Android Sdk (Its highly recommended to install Android Studio which include everything needed in this guide)
* Git
* NodeJs

## Guide

To upload a release version to the google play store, you need first to compile the project in production release mode for ionic. Just following the next steps

**1. Code checkings**

You first have to check in the code that in the services.util.ts file the variable SERVER_URL should be pointing to the aws server, not local server. You will have also to increase the version number in the config.xml file by one. Google play console will not let you upload the apk if it has the same version that is currently running.
 
**2. Build**

`$ ionic cordova build android --prod --release`

**3. Sign the apk**

To sign the apk an android application jarsigner is needed, it comes with the build-tools pack available to download from Android Studio.

`$ jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore fixit-release-key.keystore android-release-unsigned.apk fixit_key`

It will ask for a phrase. You have to ask for it to David, Fabián or Alredo.

**4. zipalign**

This is a tool from Android SDK and will help to optimize the application. If the command line does not recognize the command, you can copy and paste the tool from the build tools path (/path/to/Android/sdk/build-tools/VERSION/zipalign) and run the following command including ./

`zipalign -v 4 android-release-unsigned.apk fixit.apk`

**5. Upload to Google Play Console**

Currently uploading as alfa testers.
