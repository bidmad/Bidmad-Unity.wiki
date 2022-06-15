구글 PlayStroe의 정책으로 앱의 타겟층에 따라 사용할 수 있는 광고 네트워크가 제한됩니다.<br>
(*[구글에서 어린이 타겟시 사용을 공인한 네트워크](https://support.google.com/googleplay/android-developer/answer/9283445?hl=ko))<br>
이를 준수하지 않고 아동을 타겟팅하는 앱에서 공인되지 않은 네트워크 포함시 PlayStore에서 앱 심사가 반려될 수 있습니다.<br>

정책에 따르면 분류가 크게 전체 이용가, 13세 이상 이용가, 13세 미만 이용가 3가지로 나뉩니다.<br>
Bidmad Plugin은 기본적으로 공인되지 않은 네트워크를 포함하고 있으므로 적용하고자 하는 앱이 13세 미만의 아동이 포함되는 전체이용가 혹은 13세 미만의 이용가라면 아래 가이드를 확인 바랍니다.

---

앱 타겟층 : 전체 이용가 혹은 13세 미만 이용가
---

13세 미만의 어린이가 포함된 경우 어린이 사용자 대상으로 공인되지 않은 네트워크를 사용할 수 없습니다.<br>

**2.18.0 이전 버전**을 사용하시는 경우 assets > Plugins > Android > bidmad > bidmad.gradle에서 fncNetwork-adapter를 제외하세요.

![example](https://i.imgur.com/uEq2CK1.png)

**2.18.0 버전**부터는 assets > Bidmad > Editor > OBHDependencies.xml에서 fncNetwork-adapter를 제외하세요.

![example](https://i.imgur.com/vrlvdn0.png)