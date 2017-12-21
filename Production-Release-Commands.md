*  Environment Variables
```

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