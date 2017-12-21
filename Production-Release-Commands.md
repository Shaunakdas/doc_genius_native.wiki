*  Environment Variables
```
//pure/common/constants.js
// Options: 'expo' and 'integrated'
export const ENVIRONMENT = 'integrated';
// Options: 'MOCK','DEV','TEST','STAGE','PROD'
export const SERVER = 'STAGE';
```
* Creating Production apk
```
cd android && ./gradlew assembleRelease
```
* Installing already created production level apk
```
react-native run-android --appFolder /Users/shaunakdas2020/Documents/workspace/react_native_projects/genius_app/android/  --variant=release
```
* Open AndroidManifest.xml and change version code
```
android:versionCode="2"
android:versionName="1.0.0.1"
```

* Using this [link](https://facebook.github.io/react-native/docs/signed-apk-android.html) from Facebook page.