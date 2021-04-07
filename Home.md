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
    - UI Test 의 경우 값을 체크할 수 있는 부분은 TestCode 를 작성하고, 그렇지 못한 경우는 example에서 실행을 시켜 확인을 하고 업데이트 한다.
3. Quick Help 작성
    - [Quick Help Writing Guide](https://github.com/smartjack-wp/WPExtension-iOS/wiki/Quick-Help-Writing-Guide) 참고
4. cocoa pods 업데이트
    - [Private Cocoapods Library update guide](https://github.com/smartjack-wp/WPExtension-iOS/wiki/Private-Cocoapods-Library-update-guide) 참고

### Extension Summaries

각 extension에 대한 quick help 들을 모아 두었으며, 자세한 실행 방식이나 테스트는 코드를 참고하도록 하자

[Extension Summaries](https://github.com/smartjack-wp/WPExtension-iOS/wiki/Extension-Summaries)


