# AOS EDM4U 전환 가이드
### 1. 버전 2.18.0 이상의 Bidmad Plugin 적용
[UnityPackage 다운로드](https://github.com/bidmad/Bidmad-Unity/releases)
### 2. EDM4U Gradle 설정 적용
- Assets → External Dependency Manager → Android Resolver → Settings에서 Use Gradle Deamon 체크<br>
![이미지](https://i.imgur.com/RQywYoH.png)
### 3. Bidmad Plugin 이전 버전 요소 제거
- Assets/Plugins/Android/bidmad 폴더 제거
- launcherTemplate.gradle에 선언한 apply from: "${getRootDir()}/../../Assets/Plugins/Android/bidmad/bidmad.gradle" 제거