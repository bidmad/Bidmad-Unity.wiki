Additional setup guide for PlayStore app targeting by age.

Google PlayStroe's policy limits the ad networks you can use depending on your app's target audience.<br>
(*[Networks approved by Google for targeting children](https://support.google.com/googleplay/android-developer/answer/9283445?hl=en))<br>
If you do not comply with this and include unauthorized networks in an app targeting children, your app may be rejected by the PlayStore.<br>

According to the policy, the classification is broadly divided into three categories: all users, those over 13 years old, and those under the age of 13. Bidmad Plugin basically includes unauthorized networks, so if the app you want to apply is for all users including children under 13 or for users under 13, please check the guide below.

---

App target audience: All users or users under the age of 13
---

Networks that are not authorized for child users may not be used if they include children under the age of 13.<br>

**If you are using version 2.18.0 or earlier**, please exclude fncNetwork-adapter from assets > Plugins > Android > bidmad > bidmad.gradle.

![example](https://i.imgur.com/uEq2CK1.png)

**From version 2.18.0**, exclude fncNetwork-adapter from assets > Bidmad > Editor > OBHDependencies.xml

![example](https://i.imgur.com/vrlvdn0.png)