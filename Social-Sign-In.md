# Google Sign In
https://developers.google.com/identity/sign-in/android/start-integrating

https://forum.ionicframework.com/t/what-keystore-does-ionic-use-to-sign-the-apk/66919

HEY when you run ionic cordova run android (without --release), the key is already signed with the one in your $user/.android/debug.keystore. and this keystore password is empty. :) hope this help you in the future.

# Facebook Sign In
Original doc
https://ionicframework.com/docs/native/facebook

Getting hash key when needed by facebook android platform settings
- get the hexed sha1 using `keytool -exportcert -keystore path-to-debug-or-production-keystore -list -v`
- then use http://tomeko.net/online_tools/hex_to_base64.php to convert to base64

credit :
https://github.com/facebook/react-native-fbsdk/issues/424#issuecomment-469047955

#### BELOW METHOD WILL GIVE YOU THE WRONG HASH DON'T USE IT. USE ABOVE INSTEAD.
```
keytool -exportcert -alias androiddebugkey -keystore "C:\Users\USERNAME\.android\debug.keystore" | "PATH_TO_OPENSSL_LIBRARY\bin\openssl" sha1 -binary | "PATH_TO_OPENSSL_LIBRARY\bin\openssl" base64
```

# For Playstore App Signing enabled app, you need to use the sha1 given by the Playstore and registered
in both facebook developer app settings, and google credentials

