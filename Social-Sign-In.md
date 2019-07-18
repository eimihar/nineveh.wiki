# Google Sign In
https://developers.google.com/identity/sign-in/android/start-integrating

https://forum.ionicframework.com/t/what-keystore-does-ionic-use-to-sign-the-apk/66919

HEY when you run ionic cordova run android (without --release), the key is already signed with the one in your $user/.android/debug.keystore. and this keystore password is empty. :) hope this help you in the future.

# Facebook Sign In
Outdated doc
https://ionicframework.com/docs/native/facebook

To generate sha1 hash from signature
```
keytool -exportcert -alias androiddebugkey -keystore "C:\Users\USERNAME\.android\debug.keystore" | "PATH_TO_OPENSSL_LIBRARY\bin\openssl" sha1 -binary | "PATH_TO_OPENSSL_LIBRARY\bin\openssl" base64
```

