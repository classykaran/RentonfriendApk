RentOnFriend Android wrapper project

1. Install Android Studio (current stable version).
2. Open this folder as an existing project.
3. Let Gradle sync and install the Android SDK platform 35 if prompted.
4. Connect an Android phone or use an emulator and press Run.
5. To create an APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
   Android Studio will show the APK output location.

App ID: com.rentonfriend.app
Website: https://www.rentonfriend.com/

Notes:
- This is a WebView wrapper project, not a compiled APK.
- External websites open in the device browser; rentonfriend.com stays inside the app.
- Before publishing, test login, payment/checkout, uploads, notifications, and all flows on real devices.
- Add your final app icon under app/src/main/res/mipmap-* before release.
