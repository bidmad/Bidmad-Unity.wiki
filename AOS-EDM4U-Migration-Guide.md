# AOS EDM4U Migration Guide
### 1. Apply Bidmad Plugin version 2.18.0 or higher
[UnityPackage Download](https://github.com/bidmad/Bidmad-Unity/releases)
### 2. Apply EDM4U Gradle Settings
- Check Use Gradle Daemon in Android Resolver Settings<br>
*Assets → External Dependency Manager → Android Resolver → Settings<br>
![Image](https://i.imgur.com/RQywYoH.png)
### 3. Remove Bidmad Plugin Old Version Settings
- Remove the bidmad folder in Assets/Plugins/Android
- Remove the code below in launcherTemplate.gradle<br>
*apply from: "${getRootDir()}/../../Assets/Plugins/Android/bidmad/bidmad.gradle"