https://developers.google.com/identity/sign-in/android/start-integrating

https://forum.ionicframework.com/t/what-keystore-does-ionic-use-to-sign-the-apk/66919

HEY when you run ionic cordova run android (without --release), the key is already signed with the one in your $user/.android/debug.keystore. and this keystore password is empty. :) hope this help you in the future.