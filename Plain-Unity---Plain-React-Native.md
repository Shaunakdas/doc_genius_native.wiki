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