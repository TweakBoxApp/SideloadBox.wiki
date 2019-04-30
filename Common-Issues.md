
# **Common Issues**
Welcome to the Wiki for Common Issues and fixes if you find an issue that is not on here please post an image of the error in the Support chat in the TweakBox Server...

## **"you already have a current iOS Development certificate or a pending certificate request"**

![Image of Error](https://github.com/Dragonblitz10/TweakBoxAssets/blob/master/PendingCert.jpg)

This usually means that you have an active certificate somewhere else to fix this you must revoke all active certificates from the Xcode section (refer to the image below)

![Image of Xcode](https://github.com/Dragonblitz10/TweakBoxAssets/blob/master/RevokeCert2.png)

## **"An app ID with identifier 'app.com.iOS' is not available please try a different string"**

![Image of AppInstalled](https://github.com/Dragonblitz10/TweakBoxAssets/blob/master/AppString.jpg)

This is a common error while self-signing applications as it means the app you are trying to install is already installed (Spotify++ cant be installed with Spotify already there etc)
You should delete the original version of the app you are downloading.

## **"please sign in with an app-specific-password."**

![Image of AppInstalled](https://github.com/Dragonblitz10/TweakBoxAssets/blob/master/App-Specific-Password.jpg)

This error only appears if you have 2fa enabled and are using your normal password to fix this please generate an app password and use that (you only need one, refer to the link below on how to create an app password) 
https://support.apple.com/en-ca/HT204397 

##  **"LockDown_E_Plist_Error"**

![Image of LockDown](https://github.com/Dragonblitz10/TweakBoxAssets/blob/master/LockDown.jpg)

This error is usually produced when your iDevice does not trust the computer or it was locked during the installation to fix this You should 
- trust the computer 
- Keep your phone unlocked 
- Remove passcode if it persists



## **My Apps aren't downloading from Sideload!**
Sideload is for self-signers that download the IPA and sign it using cydia impactor, ReProvison and Extender while Jailbroken users that have a tweak called 'AppSync Unified' that allows them to install applications as if they were signed...

![Image of AppSync](https://github.com/Dragonblitz10/TweakBoxAssets/blob/master/AppSync.jpg)

Sideload Download page:

![Image of AppSync](https://github.com/Dragonblitz10/TweakBoxAssets/blob/master/SideLoadDownload.jpg)
