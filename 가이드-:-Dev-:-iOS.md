iOS 앱 개발자를 위한 가이드입니다.

## 가이드: Dev : iOS 앱



### 기초쌓기💡

-------

#### 개발 언어

iOS는 주로 Swift와 Objective-C라는 언어로 개발합니다.

__Swift__ 는 애플에서 Objective-C, Ruby, Python, C#, Rust, Haskell, CLU 등 기존의 언어와 신생 언어의 많은 부분을 참고하여 만들었습니다. Swift는 명령형 프로그래밍 패러다임, 객체지향 프로그래밍 패러다임, 함수형 프로그래밍 패러다임, 프로토콜 지향 프로그래밍 패러다임을 지향하는 다중 패러다임 프로그래밍 언어입니다. 현재 Swift 5까지 업데이트되어 전무후무한 발전을 거듭시키고있습니다.

__Objective-C__ 는 절차지향 언어인 C를 객체 지향 언어로 발전시킨 것으로 Swift가 나오기 전까지는 iOS 개발을 주로 Objective-C로 하였습니다.



#### 개발툴

iOS를 개발하는 개발툴은 Xcode입니다.

__Xcode__는 애플 특유의 심플하고 세련된 디자인으로 쾌적한 개발환경을 제공합니다. 앱스토어에서 다운받을 수 있고, Mac에서만 구동됩니다.



### 본격적으로🔥

-----

#### H.I.G(Human Interface Guideline)

- [휴먼 인터페이스 가이드라인](https://developer.apple.com/design/human-interface-guidelines/)

  iOS 개발시 어떻게 화면을 구성해야하는지 등 애플의 UI/UX 권장사항들을 볼 수 있습니다.



#### App Life Cycle

- [앱 생명주기]([https://velog.io/@cskim/iOS-App-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0Life-Cycle](https://velog.io/@cskim/iOS-App-생명주기Life-Cycle))

  앱이 실행되고 동작하다가 종료되기까지의 과정

  - Not Running(Terminated) : 앱이 시작되지 않았거나 실행되었지만 시스템에 의해 종료된 상태
  - Inactive(Foreground) : 앱이 전면에서 실행 중이지만, 아무런 이벤트를 받지 않고 있는 상태
  - Active(Foreground) : 앱이 전면에서 실행 중이며, 이벤트를 받고있는 상태
  - Background : 앱이 백그라운드에 있지만 여전히 코드가 실행되고 있는 상태를 나타냅니다. 대부분 앱은 Suspended 상태로 이행하는 도중에 일시적으로 이 상태에 진입하지만 파일 다운로드나 업로드, 연산 처리 등 여분의 실행 시간이 필요한 앱일경우 특정 시간 동안 이 상태로 남아있게 되는 경우도 있습니다.
  - Suspended : 앱이 메모리에 유지되지만 실행되는 코드가 없는 상태입니다. 메모리가 부족한 상황이 오면 iOS 시스템은 포그라운드에 있는 앱의 여유 메모리 공간을 확보하기 위해 Suspended 상태에 있는 앱들을 특별한 알림 없이 정리합니다.

  

#### AutoLayout

- [오토레이아웃](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/AutolayoutPG/index.html#//apple_ref/doc/uid/TP40010853-CH7-SW1)

  제약조건을 이용해서 뷰의 위치를 지정하는 것으로 뷰의 크키와 위치를 지정하여 여러 해상도를 지원하기 위해 만들어졌습니다. 아이폰 기종마다 화면 사이즈가 다르기 때문에 오토레이아웃을 지정해주지 않으면 iPhone 11에서는 UI가 정상적인데 iPhone SE2에서는 UI가 뒤죽박죽 엉켜있을 수 있습니다. 

  - 오토레이아웃은 스토리보드와 코드를 통해 구현할 수 있습니다. 

#### Cocoa Design Patten

1. __MVC 패턴__

   Model - View - Controller의 줄임말입니다.

   Model은 데이터에 관한 로직을 담는 부분으로 값을 계산하고 저장하는 부분입니다.

   View는 사용자에게 보여지는 화면을 가리키며 값들이 보여지는 UI입니다.

   Controller는 View에 입력된 값을 Model에 전달해주는 역할을 합니다.

   

2. __MVVM 패턴__

   Model - View - ViewModel의 줄임말입니다.

   Model의 변화를 ViewModel에게 알려주면 ViewMoel과 바인딩되어있는 View가 업데이트됩니다.

   View에 들어온 Event를 ViewModel에게 알려주면 ViewModel은 Model을 업데이트 시킵니다.

   

3. __VIPER 패턴__

   View - interactor - Presenter - Entity - Router의 줄임말입니다.



#### System Framework

애플리케이션 제작을 빠르고 편리하게 할 수 있도록 미리 뼈대를 이루는 각종 코드를 제작하여 모아둔 것

- Core Foundation

  응용 프로그램 서비스, 응용 프로그램 환경 및 응용 프로그램 자체에 유용한 기본 소프트웨어 서비스를 제공하는 프레임워크입니다.

- [Cocoa Touch](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/Cocoa.html)

  iOS 애플리케이션 개발 환경으로 애플리케이션의 다양한 기능 구현에 필요한 여러 프레임워크를 포함하는 최상위 레벨의 프레임워크입니다. 

  - UIKit
  - Foundation
  - CoreData

  

#### Reactive Programming

데이터 흐름과 전달에 관한 프로그래밍 패러다임입니다.

- RxSwift

  RxSwift는 Rx(ReacgtiveX)+Swift가 합쳐진 용어로써왜 써야하는지는 [링크]([https://medium.com/@jang.wangsu/ios-swift-rxswift-%EC%99%9C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%A9%B4-%EC%A2%8B%EC%9D%84%EA%B9%8C%EC%9A%94-5c9995f47bab](https://medium.com/@jang.wangsu/ios-swift-rxswift-왜-사용하면-좋을까요-5c9995f47bab))를 걸어두겠습니다. ReactiveX는 관찰 가능한 시퀀스를 사용하여 비동기식 및 이벤트 기반 프로그램을 구성하기 위한 라이브러리입니다. RxSwift 말고도 RxJava, RxRuby 등이 있습니다.

- Combine

  Apple에서 만든 buit-in 프레임워크로 비동기 이벤트처리를 구성하기 위한 라이브러리입니다. 시간이 지남에 따라 값을 처리하기 위한 선언적 Swift API를 제공합니다. 



#### 데이터 지속성

1. JSON(JavaScript Object Notation)

   Javascript 객체 문법으로 구조화된 데이터를 표현하기 위한 문자 기반의 표준 포맷입니다. 

   - [JSON 구조](http://tcpschool.com/json/json_basic_structure)

2. firebase 

   모바일 앱 및 웹 애플리케이션 개발에 필요한 데이터베이스, 사용자 인증, 호스팅, 스토리지, 크래시리포팅, 퍼포먼스, 광고 등을 API의 형태로 제공하는 백엔드 서비스이다.

3. icloud

   애플에서 제공하는 클라우드 컴퓨팅 서비스로 아이폰, 아이패드, macOS 등 다수에 장비에 다운로드하여 공유할 수 있습니다. 

4. Core Data

   넓은 의미로는 앱의 모델 계층이며, 객체 그래프를 관리하는 프레임워크입니다. Core Data를 사용하면 디바이스에 permanent data를 저장할 수 있습니다. 

   - [Core Data 적용하기](https://zeddios.tistory.com/987)

#### Cocoapods

Swift 및 Objective-C Cocoa 프로젝트의 종속성 관리자입니다. 28000개가 넘는 라이브러리를 가지고 있으며 170만개가 넘는 응용 프로그램에서 사용되고 있습니다.

- [코코아팟 설치 방법](https://zeddios.tistory.com/25)



#### Testing

- [XCTest](https://developer.apple.com/documentation/xctest)

  Xcode 프로젝트에 대한 단위 테스트, 성능 테스트 및 UI 테스트를 작성하고 실행합니다.



#### Debugging

- Break point

  코드를 실행하다가 중간중간 확인하고 싶은 부분에 breakpoint를 걸어두면 앱을 실행했을 때 breakpoint를 걸어둔 부분에서 멈춥니다. 그래서 말 그대로 중단점이라고 보면 더 이해하기 쉬울 것 같습니다. 

- LLDB

  만약 앱 실행시 알 수 없는 오류로 앱이 멈췄다면 LLDB를 통해 버그를 추척할 수 있습니다. Xcode의 Debugging Area에서 LLDB의 명령문을 쓰며 디버깅을 할 수 있습니다.



#### App Store 

- [iOS 앱 배포과정](https://developer.apple.com/kr/support/enrollment/)

  iOS 앱을 배포하기 위해선 먼저 애플 앱스토어 개발자 등록을 해야합니다. Apple developer 사이트에 방문하여 가입을 해야만 배포를 하기 위한 작업들을 실행시킬 수 있습니다. 그리고 애플 개발자 등록 비용은 1년에 $99 입니다. 

- [App Store 심사 지침](https://developer.apple.com/kr/app-store/review/guidelines/)

  앱 등록을 하기 전에 읽어보면 좋을 것 같습니다.



### iOS 커뮤니티💻

----

- __Slack__ 에서 SwiftKorea로 들어오세요!

  1000 여명이 넘는 iOS 개발자들이 모여서 관련한 지식들을 공유하고 QnA를 할 수 있는 Slack 페이지

- __카카오톡__ 에서 iOS Developer KR 오픈 채팅방에 들어오세요!

  많은 개발자들이 함께있는 대표적인 오픈채팅방으로 궁금한 점이나 오류나는 이유를 물어본다면 가장 빨리 답해주는 곳이지 않을까 합니다. 그리고 그만큼 질문이 묻힐 수도 있지만 웬만해선 모두 답해주는 iOS 커뮤니티입니다.

- __페이스북__ 에서 Swift Korea로 들어오세요!

  질문도 자유롭게하고 현직 개발자분들이 포스팅한 블로그나 구인공고도 가끔 올라오는 페이스북 페이지입니다. 많은 유용한 팁도 많아서 심심할 때 둘러보는 것도 좋아요!

- __야곰닷넷__ 에 들어오세요!

  최근에 생긴 커뮤니티인데 'iOS 개발자들의 놀이터'라고 생각하면 됩니다. QnA도 있고 가끔 야곰님과 다른 개발자분들도 알려주셔서 QnA는 오픈 채팅방 다음으로 활발한 것 같네요. 

  

### iOS 추천강좌📱

------

- [부스트코스](https://www.edwith.org/boostcourse-ios/joinLectures/12966)

  처음 iOS를 시작했을 때 무엇부터 시작해야하는지 감이 오지 않을 때 추천드립니다. 

- [한글링](https://www.youtube.com/channel/UCrdcxz4V5BMzPetWWxCXDfA)

  전세계 좋은 강의들을 한글링하는 번역 유투버인데 스탠포드 대학 교수가 강의한 iOS 강의가 있어 들으면 좋을 듯합니다.

- [야곰의 스위프트](https://www.youtube.com/watch?v=2n-fSlW-jts&list=PLz8NH7YHUj_ZmlgcSETF51Z9GSSU6Uioy)

  Swift 기본 문법 강의인데, 기본적인 문법을 잘 설명해주셔서 Swift의 기초를 탄탄하게 쌓을 수 있는 강의라고 생각합니다. 

