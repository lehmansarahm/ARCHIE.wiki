# Issues with Unity (Mac)

### Android

* Unity can't find JAVA_HOME:
    * Reset [Unity's JDK, Android SDK paths](https://stackoverflow.com/questions/56722286/how-to-fix-java-home-environment-references-a-directory-in-unity3d)
    * Update local [JAVA_HOME environment variable](https://stackoverflow.com/questions/22842743/how-to-set-java-home-environment-variable-on-mac-os-x-10-9)

### iOS

* Etc.

### Firebase

* Missing method after importing package: GooglePlayServices.UnityCompat.SetAndroidMinSDKVersion()  **[Unity 2020]**
    * Try setting up a **[new Gradle template](https://firebase.google.com/docs/unity/setup#missing_firebase_android_config_file_in_unity_2020)**
    * Try downloading, importing the latest **[External Dependency Manager for Unity (EDM4U)](https://github.com/googlesamples/unity-jar-resolver/raw/master/external-dependency-manager-latest.unitypackage)**
    * https://github.com/firebase/quickstart-unity/issues/622

# Issues with Firebase Back-end

* Etc.