# Integrating Plain Unity with Plain React native
### Setting up Environment for React native App: 
* [React Native Getting Started](https://facebook.github.io/react-native/docs/getting-started.html)
```
npm install node
npm install watchman
npm install -g react-native-cli
```
* Stop before [**Creating a new application**](https://facebook.github.io/react-native/docs/getting-started.html#creating-a-new-application)
### Integration with Existing Apps
* [Prerequisites](https://facebook.github.io/react-native/docs/integration-with-existing-apps.html#prerequisites)
* [Peer Dependency Issue](https://github.com/yarnpkg/yarn/issues/1503#issuecomment-285732312): You must install peer dependencies yourself
* [.gitignore](https://github.com/facebook/react-native/blob/master/local-cli/templates/HelloWorld/_gitignore) for git commits
### Unity Reference to Native Activity methods
* Add reference to Android Activity using following methods
```
EventDelegate.Add (gameObject.GetComponent<UIButton> ().onClick, StartPackage );
void StartPackage(){ 
  AndroidJavaClass activityClass;
  AndroidJavaObject activity, packageManager;
  AndroidJavaObject launch;
  activityClass = new AndroidJavaClass("com.unity3d.player.UnityPlayer");
  activity = activityClass.GetStatic<AndroidJavaObject>("currentActivity");
  activity.Call("Call");
}
```
### Unity Exported android folder
* [Exporting from Unity for Android build](https://docs.unity3d.com/Manual/android-BuildProcess.html)
1. Add package name
2. Add keystore and key. Store these items.
* [Importing into Android Studio]
1. Change build.gradle script with
```
{
 classpath 'com.android.tools.build:gradle:2.3.0'
}
```
* Git Commit
1. [.gitignore](https://gist.github.com/iainconnor/8605514) for android folder

### Adding React Native to Unity project
* Create ``android`` folder inside RNApp folder. Copy contents of unity exported folder into android folder inside RNApp folder.

### Configure Maven
* Start off this with this [link](https://facebook.github.io/react-native/docs/integration-with-existing-apps.html#configuring-maven). Dont do Gradle sync yet!
* Add following to allprojects block
```
allprojects {
    repositories {
        ...
        maven {
            // All of React Native (JS, Android binaries) is installed from npm
            url "$rootDir/../node_modules/react-native/android"
        }
        mavenCentral()
    }
}
```
* Add following to dependencies block (based on on your react native version)
```
compile "com.facebook.react:react-native:0.50.4" // From node_modules.
```
* Do Gradle sync now.
### Configuring permissions in Android Manifest file: [Link](https://facebook.github.io/react-native/docs/integration-with-existing-apps.html#configuring-permissions)

### Code Integrations: [Link](https://facebook.github.io/react-native/docs/integration-with-existing-apps.html#code-integration)
####Configure React Native Dev Overlay in Root Activity : [Steps](https://facebook.github.io/react-native/docs/integration-with-existing-apps.html#3-configure-permissions-for-development-error-overlay)
* Add value to a variable just inside class
`` public int OVERLAY_PERMISSION_REQ_CODE =1;``

### Test Integration: [Link](https://facebook.github.io/react-native/docs/integration-with-existing-apps.html#test-your-integration)

#### Running App
* Change permission on gradlew
```
chmod 755 android/gradlew
```
* Start running with this command 
```
react-native run-android --appFolder /Users/shaunakdas2020/../UnityIntegrateApp/android
```