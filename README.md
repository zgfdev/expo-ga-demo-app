# demod

an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

```bash
npx create-expo demod
# npm install
```

```bash
cd demod
npx expo install @react-native-firebase/app
npx expo install @react-native-firebase/analytics
```

configure GA Android data stream and retrieve google-services.json  
edit app.json

```json
{
  "expo": {
    "android": {
      "package": "com.anonymous.demod",
      "googleServicesFile": "./google-services_demod.json"
    }
  }
}
```

```bash
npx expo prebuild
npx expo run:android
# cd android
# ./gradlew assembleRelease
# adb install -r android/app/build/outputs/apk/release/app-release.apk
npx expo start --dev-client
```

```bash
adb shell setprop debug.firebase.analytics.app com.anonymous.demod
adb shell setprop log.tag.FA VERBOSE
adb shell setprop log.tag.FA-SVC VERBOSE
adb logcat -v time -s FA FA-SVC > demod_01.log
```
