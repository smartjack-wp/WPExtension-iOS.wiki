# WPExtension Guide Wiki
### Work and Play iOS Extension

SmartJack 내에서 iOS 프로젝트에 흩어져 있는 Extension을 통합하고 관리하기 위한 private library

### 설치 및 사용

#### 설치
pod 'WPExtension', :git => 'https://github.com/smartjack-wp/WPExtension-iOS'

#### 사용
- import WPExtension
- Guide 확인 후 원하는 기능 사용

### 업데이트

1. 필요한 Extension 기능 추가
2. TestPlan을 통해서 추가된 혹은 기존의 기능들을 테스트하고 확인한다.
    - 반드시 테스트 코드를 작성해야 하며, 최대한 Code Coverage 를 높히도록 하자.
    - 여기서 **최대한** 이라는 말은 불가피한 경우( 어쩔수 없는 guard else 구문 등등 )를 제외하고 모두 테스트가 되어야 함을 의미
3. Quick Help 작성
    - [Quick Help Writing Guide](https://github.com/smartjack-wp/WPExtension-iOS/wiki/Quick-Help-Writing-Guide) 참고
4. cocoa pods 업데이트
    - [Private Cocoapods Library update guide]() 참고

### Guide

guide 에는 간단한 summary 만 작성하고, 자세한 내용은 코드상의 Quick Help 혹은 구현된 파일의 주석을 참고하도록 하자.

|Short|Long|
|---|---|
|SV|Static Variable|
|CP|Computed Property|
|IM|Instance Method|
|SM|Static Method|


[Int+Extension Summaries](https://github.com/smartjack-wp/WPExtension-iOS/wiki/Int---Extension-Summaries)

[Float+Extension Summaries](https://github.com/smartjack-wp/WPExtension-iOS/wiki/Float-Extension-Summaries)



