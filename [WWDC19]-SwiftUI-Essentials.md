> 이글은 WWDC19 SwiftUI Essentials 을 보고 정리 한 글 입니다.

## 🎁 intro
![IG07Wwy](https://user-images.githubusercontent.com/83414134/205554743-7447d03e-5f4c-419e-b2c2-1c98b5ece8d0.png)

SwiftUI 는 바퀴를 재발명하려고 하지 않는다.
우리가 전에 UIKit 에서 사용하던 다양한 컴포넌트들 그리고 다양항 기능들이 이미 모두 들어가 있다.
그저 방법을 바꿨을 뿐이다.

![HPFBoFw](https://user-images.githubusercontent.com/83414134/205554780-2375ee8c-ec9f-4cb2-8731-a27b9826dc68.png)
기본적인 것은 쉽게 구현할 수 있게 도와주고
자유롭게 커스텀 할 수 있도록 만들었다고 한다.

## 🥑 View and modifiers
아보카도 토스트 주문 앱을 만들면서 SwiftUI와 친해져 보자.

![Gwypwiy](https://user-images.githubusercontent.com/83414134/205554830-ad723736-1371-409f-905e-bce51f389a01.png)

> 이 화면에서 보이는 모든 것은 View 로 구성되어 있다.

이 말을 이해하기 위해서 이야기를 더 들어보자.

![IA0ywqs](https://user-images.githubusercontent.com/83414134/205554895-cfe7c7ea-4fe7-4f0b-9a6c-d047122775b1.png)

일단 UIKit 에는 UIView 가 있고 AppKit 에는 NSView 가 있다.
SwiftUI 에는 View 가 있다!

![szJJGqg](https://user-images.githubusercontent.com/83414134/205554915-cb40c052-6af5-48b4-9bc4-93c820c6ec2c.png)

![JJ7xJwI](https://user-images.githubusercontent.com/83414134/205554921-ef8af91b-5637-4bd8-b207-93a440e44b75.png)

SwiftUI 에서 이런 식으로 계층구조와 코드가 작성된다.

아직 SwiftUI 를 잘 모른다고 해도 UIKit 을 안다면 여기서 이상한 점을 발견할 수 있다.

addSubView 같은 함수가 없다는 것이다.

계층 구조를 위해서 그 함수가 필요한데 말이다.

왜냐하면 SwiftUI는 View 계층 구조를 하나씩 구축하는 것이 아니라, 완성된 구조체를 만들고 그것을 초기화 하기 때문이다.

이 말은 즉

그건 UIKit 은 imperatively(명시적으로) 하게 작동하고
SwiftUI 는 declaratively(선언적으로) 하게 작동하기 때문이다.

(하나도 이해 안되는것이 정상 계속 읽어보자...)

### 🍞 imperatively VS declaratively
그건 UIKit 은 imperatively(명시적으로) 하게 작동하고
SwiftUI 는 declaratively(선언적으로) 하게 작동하기 때문이다.

명시적이고 선언적인게 무엇인지 알기 위한 예시를 보자.
명시적으로 아보카도 토스트를 만들어 보자.

![frJsSWQ](https://user-images.githubusercontent.com/83414134/205554962-6d800478-41a7-4f06-ab6c-c4dbf9749856.png)

![ltDaDQD](https://user-images.githubusercontent.com/83414134/205554971-4abba5d2-cdb2-4f16-8268-47f60ddaebec.png)

명시적으로 아보카도 토스트를 만든다는 것은 친구한테 전화로 어떻게 아보카도 토스트를 만드는지 설명하는 것과 같다.

그럼 선언적으로 아보카도 토스트를 만드는 것을 보자.

선언적으로 아보카도 토스트를 만드는 것은 아보카도 장인에게 아보카도 토스트를 주문하는 것이다.

![V1Wgfxc](https://user-images.githubusercontent.com/83414134/205555049-8ee41a06-f01e-4fe3-83a7-c58cc0784bc2.png)

이제 다시 코드를 하나한 뜯어보자.
SwiftUI 가 그 아보카도 장인 역할이다! 알아서 해줄 것이다.

![spPGlca](https://user-images.githubusercontent.com/83414134/205555078-91a8e4b3-2e21-4af4-876d-f164cf0a68c7.png)

Contianer 에 closure 는 ViewBuilder 라는 아주 특수한 녀석으로 되어 있다.
일단은 그 클로저 안에 선언을 하기만 하면 View 에서 볼 수 있다는 것을 알아 두면 된다.

![Hm2xgVk](https://user-images.githubusercontent.com/83414134/205555101-c735163e-e044-481f-b3cf-6b045d2ba82a.png)

Container 에 대표적인 예를 VStack 을 보자.
안에 다른 View 들이 들어가 있다. (SwiftUI 에서는 Image 도 Text 도 View 이다.)

![RWz8LdI](https://user-images.githubusercontent.com/83414134/205555130-e37702f5-46fe-4112-a17c-1cd87b8c5f3c.png)

좀 더 깊은 이해를 위해 제 VStack 의 내부구현을 살펴보자.

content 라는 파라미터가 있고,
클로저 타입을 받고 있지만, @ViewBuilder 가 붙어 있다.

Swift 컴파일러가 이 클로저안에 있는 모든 뷰의 값을 모아서 하나의 VStack 으로 다시 리턴하는 법을 알고 있다.

![vgbrq5N](https://user-images.githubusercontent.com/83414134/205555160-8d7ed0ba-ed4d-4bf0-a0c5-b48b119c0dc1.png)

우리는 이 클로저 안에 Text Toggle Stepper 등 어떤 종류의 View 든 넣을 수 있다.

![PAByh0Z](https://user-images.githubusercontent.com/83414134/205555181-dbd81eb3-a65c-48ff-a186-95467f650bb1.png)

익숙하지 않은 문법인 $ (달러싸인) 이 있다.
달러싸인은 일반적인 값 대신 바인딩 값을 전달하고 있다는 것을 의미한다.

![YXaAAIE](https://user-images.githubusercontent.com/83414134/205555206-a77f8830-5755-4acd-9504-5a0fb8408b87.png)

@State를 사용한 proerty를 SwiftUI가 보면,
자동으로 Scene 뒤에서 지속 상태를 생성 및 관리한 다음에 이 속성을 통해 해당 상태값을 노출한다.

스테퍼를 누를 때 값을 수정 할 수도 있어야 하기 때문에, 바인딩한 값을 받는다.

> 바인딩에 대해서 자세한 것을 알고 싶으면 SwiftUI Data Flow WWDC 를 시청하라고 한다.

### 🍞 modifier
SwiftUI는 View 계층 구조를 하나씩 구축하는 것이 아니라, 완성된 구조체를 만들고 그것을 초기화 한다.

라는 말을 이해하려면 modifier 에 대해서 알아야 한다.

![rx4LeJJ](https://user-images.githubusercontent.com/83414134/205555272-d0baf665-9699-4c55-bab1-de3aa05d0c8c.png)
SwiftUI 에서 modifier 을 이용해 새로운 뷰를 만든다.

![bR4q965](https://user-images.githubusercontent.com/83414134/205555286-6c8f2d2c-153c-42d3-9336-797e49b00fd3.png)

예시를 보자.
.modifer 를 사용해서 새로운 개념을 계속해서 추가할 수 있다.
chaining도 할 수 있다!

UIKit을 계속 썻다면 이상하다고 생각 할 수 있다.
왜냐하면 여태껏 계층구조를 가볍게 유지하도록 했으니까.

그러나 우리는 선언적 코드를 작성하고 있다. 선언적 코드는 다르게 작동한다.
마치 고차함수의 return 값 여러개를 체이닝 하듯이 모든 modifier 는 View 를 받아서 View 를 리턴한다.

그래서
**계층 구조를 하나씩 구축하는 것이 아니라, 완성된 구조체를 만들고 그것을 초기화 한다.**
라는 말이 나오는 것이다.
addSubView 가 필요 없는 이유도 이미 모든 SubView 들을 가진 상태에서 초기화가 일어나기 때문이다.

SwiftUI 를 만들면서 많은 고민을 했고 Scene 에서 rendering 시스템에서 최적화를 해주기 때문에, 성능에 대한 문제는 걱정할 필요가 없다고 한다.

#### 🤗 modifier 의 이점 🤗
1. 순서를 명시적으로 알 수 있다.
2. View 간에 공유가 가능하다.

<b>순서를 명시적으로 알 수 있다.</b>
우리는 다양한 feature 들이 적용되는 순서를 정해줄 수 있다.

![6UcyUld](https://user-images.githubusercontent.com/83414134/205555527-e8a033a3-8ccd-4f85-8ae0-561653557cf5.png)
위의 이미지는 백그라운드를 먼저 주고 패딩을 준것 이고

![M2WjiVQ](https://user-images.githubusercontent.com/83414134/205555560-fbe6303e-1196-46a7-9261-c0e10407518b.png)
위의 이미지는 패팅을 먼저 주고 백그라운드를 준 것 이다.

두개의 결과가 다른것은 modifier가 순서대로 작동하기 때문이다.

이게 만약의 modifier 가 아닌, 텍스트의 속성이라고 한다면 문서를 읽거나 실험을 해보지 않고는 어떤 속성이 먼저 적용되는지 알 수 가 없다.

modifier 를 순서대로 연결해서 명시적으로 순서를 알려주고 있는 것이다.

**View 간에 공유가 가능하다.**

![eDbNyCq](https://user-images.githubusercontent.com/83414134/205555603-5a1ebaae-b734-43fa-995b-c25af1cddff4.png)
각각의 View 에 opacity modifier 를 설정해 줄 수 있다.
같은 것은 반복해서 다니 코드가 지저분하다.

![LclbuVl](https://user-images.githubusercontent.com/83414134/205555619-67c71f4b-b2be-4fe6-9e15-2ff3a1070016.png)
위와 같이 VStack 에 opacity modifier 를 설정하면 하위 모든 뷰에도 적용이 되어서 위의 코드와 같은 형태를 볼 수 있는데 코드는 더 깔끔해 진다!

![xKjkuIP](https://user-images.githubusercontent.com/83414134/205555637-446f86d0-25f9-483f-8375-5b31c91e7c95.png)

![MXiEkFh](https://user-images.githubusercontent.com/83414134/205555647-fd3d63c8-e71c-4415-836e-adb4ab66277a.png)

## 🥑 Building custom Views
![8eXmPdy](https://user-images.githubusercontent.com/83414134/205556114-efa4042b-314a-45b8-8c93-8b482d1da9a4.jpg)
이제 진짜 아보카도 토스트 주문앱을 만들면서 예제를 보자.

![AKGQz9h](https://user-images.githubusercontent.com/83414134/205556133-23f95688-91ad-4835-bd7e-a2476db6932a.jpg)
우선 OrderHistory 라는 구조체를 View 를 채택해서 만들었다.
previousOrders 라는 배열도 만들었다.

View 에는 view 를 반환하는 body 라는 연산 프로퍼티가 있다.
body 는 body 안에 선언된 View 들을 하나의 View 로 묶어서 반환한다.
(지금 이 OrderHistory 에서는 previousOrders 를 List 형태로 만들어서 반환하고 있다.)

### 🍞 SwiftUI 에서 View 란 무엇인가?
SwiftUI 가 어떻게 Custom View 를 만드는지 부터 다시 이야기 해보자.
View 구조체가 View 프로토콜을 채택한다.

![Jaf6VYA](https://user-images.githubusercontent.com/83414134/205556182-8667fdb6-e334-421a-b8c8-72aa3bcbd85b.png)
UIKit 이나 AppKit 을 썻었다면,
View 를 클래스로 만들고, Super Class 를 상속하는 걸로 만드는 것에 익숙할 것이다.

UIView 는 alpha 값을 가지고 있고,
backgroundColor 도 프로퍼티로 가지고 있다.

그럼 SwiftUI 는 무엇이 다른가?

![h2V4qPi](https://user-images.githubusercontent.com/83414134/205556225-10884ceb-6709-4d2e-913e-0f5a6f4a9f87.png)
이런 방식이다.
개별적인 뷰에 상속되는 대신
modifier 에서 각각 뷰 계층 구조에 걸쳐 분산된다는 것을 알 수 있다.

각각의 수정자는 고유한 뷰를 만든다.
이를 통해 뷰의 무게를 줄이고, 고유한 목적에 맞게 스토리지를 최적화 할 수 있다.
그리고 상속처럼 모든 View 가 공동 탬플릿을 제공할 필요가 없고, View 라는 프로토콜을 채택 하기만 하면 된다는 것이다.

![WMmP4om](https://user-images.githubusercontent.com/83414134/205556265-e58388c2-5e41-42d9-b334-e6a54d68580a.png)
채택하는 View 프로토콜의 역할은 '나는 UI 요소다' 라고 정의를 하는 것이다.

### 🍞 View 의 재귀?
![RdpoLrT](https://user-images.githubusercontent.com/83414134/205556299-d493ca31-7ec8-496a-9e49-33a01b9de571.png)

View 프로토콜의 내부 구현을 살펴 보자.
그런데 보다보면 View 프로토콜이 View 를 리턴하고 그러니 재귀가 아닌가? 하는 생각이 든다.

![boaKZ6o](https://user-images.githubusercontent.com/83414134/205556318-a2f7cc4a-86de-4199-8107-e366e025d19f.png)
![2IFUQgR](https://user-images.githubusercontent.com/83414134/205556341-25c416b8-f8cd-47b4-a5cb-55ebc70716d3.png)
이런 식으로 계속 되는데...
재귀가 계속 일어나지 않도록 View 를 채택하고 있는 타입들의 내부 구현이

```Swift
extension Text : View {
    public typealias Body = Never
}
```
이런 식으로 Body 를 Never 로 채택하고 있어서, 계속적인 재귀가 일어나지 않는다.

![jPP6Ylc](https://user-images.githubusercontent.com/83414134/205556450-18ef2bbe-6f27-4170-a6d0-99b19259693f.png)
이런 기본적인 요소들을 모두 View 를 채택학 있다.
> 이것에 대해서 좀 더 자세한 내용을 보려면 Building swiftUI Custom View WWDC 를 시청하라고 한다.

View 는 모델에 변화가 있을 때 마다 업데이트 되도록 되어 있다.
그리고 뷰가 바뀔 때 마다 적절한 기본 애니메이션 을 넣어주기 까지 한다.

![GEJAgzO](https://user-images.githubusercontent.com/83414134/205556483-fffa486d-cd8d-49ef-a4de-424357490200.jpg)

### 🍞 View 와 modifier 를 적절하게 사용하기

소금과 후추를 추가하는 코드를 작성해보자.
먼저 소금부터!

![9716zLz](https://user-images.githubusercontent.com/83414134/205556510-11a1a55f-b549-407d-8cff-18aabeeaa2db.jpg)
if 문 과 같은 제어 흐름을 사용하면 뷰가 스택에 포함되어야 하는 시기을 알 수 있다.
선언적인 코드에서 if 문을 사용하는건 너무 너무 자연스럽다.

예시를 하나 보자.

![09OHPHq](https://user-images.githubusercontent.com/83414134/205556544-06617133-956d-463a-902d-4c014e59f8c6.jpg)
flipped 라는 속성을 가진 뷰가 있고
그 속성에 따라 앱 아아콘이 어떻게 될지 넣어 주었다.

그런데 이런 방식은 좋지 않다.

이렇게 코드를 작성하면 자연스럽게 돌아가는 애니메이션이 아니라, 이상한 cross fade 애니메이션이 나타난다.
다른 두 종류의 뷰를 전환시킨다고 인식하기 때문이다.

![Kx7K0l0](https://user-images.githubusercontent.com/83414134/205556575-3138eae3-9953-4b0d-abf8-ec953c2d4b7e.jpg)
이렇게 쓰는게 적절하다.
한개의 뷰에서 modifier 를 바꿔주는 형태로 말이다.

이렇게 하면 하나의 뷰에서 modifer 를 바꾸는 것으로 인식해서 자동으로 회전하는 아주 자연스러운 애니메이션이 들아가게 된다.

다시 만들던 아보카도 앱으로 돌아가 보자.

### 🍞 코드 분리
![SnTl6E2](https://user-images.githubusercontent.com/83414134/205556619-9d71e26a-16cb-42f1-968b-37d7ca970dbb.jpg)
이제 코드가 조금 길어지고 있다.

분리를 해보자.

![5Omc6sF](https://user-images.githubusercontent.com/83414134/205556647-da274d56-6d7e-42ff-ae85-83ae18ecfeb4.png)
OrderCell 을 만들고
우리는 이미 이 코드가 존재하니 그냥 코드를 OrderCell 로 옮기기만 하면 된다.

![xu6JKnu](https://user-images.githubusercontent.com/83414134/205556653-5039818c-0cd2-4838-8c8e-d0a7ec5ee799.png)
분리를 하고 order 프로퍼티를 추가하기만 했다.
애플은 이제 구성하는 것과 성능 최적화 사이에서 고민할 필요가 없다고 한다.
이제 고추 토핑을 추가해 보자.

![2aitI24](https://user-images.githubusercontent.com/83414134/205556668-6706aa25-c5ff-437a-86d3-dd5bfdc6b0d2.jpg)
우선은 이렇게 할 것을 생각할 것이다.
그런데...

![j34IAM9](https://user-images.githubusercontent.com/83414134/205556681-ee0827c6-a36e-4df8-b2d1-06f626bab0e1.jpg)
위와 같은 방법이 더 좋다.

List 와 마찬가지로 ForEach 는 ViewBuilider 를 사용한다.

둘이 다른점 이라고 한다면 List 는 자체적인 시각 효과를 추가한다는 것이다.
(Divider 를 사이에 추가한다거나 하는 것 같이!)

이렇게 코드를 바꾸면 뭐가 좋냐?
만약에 새로운 토핑을 추가하게 된다고 하더라도, 더 추가할 코드가 없다.

![3Nr3SvD](https://user-images.githubusercontent.com/83414134/205557375-69de8b88-7ebf-4e55-94ad-47303f28e1d0.jpg)

이렇게 계란을 세번째 아이콘으로 추가 했는데...
어떠한 코드도 더 작성하지 않아도 된다

## 🥑 Composing Controls
### 🍞 VStack -> Form

![5Q8emCu](https://user-images.githubusercontent.com/83414134/205557489-f9867866-0ecd-427e-8877-9d73fce22858.jpg)
왼쪽의 뷰를 보면 나쁘지는 않은데 뭔가 어색하다.
오른쪽 뷰가 여태껏 봐왔던 스타일이다.

![dfxbw4b](https://user-images.githubusercontent.com/83414134/205557507-3ef9de07-c84e-43f2-a8de-fd7a542328fa.jpg)
SiwftUI 에서는 오른쪽 같은 경우를 Form 으로 만들 수 있다.
표준적인 양식을 제공하는 셈이다.

오른쪽에 코드를 왼쪽에 처럼 변경하기 위해서 해야 할 것은

![7A5lIpd](https://user-images.githubusercontent.com/83414134/205557526-56df2cd3-8986-478d-a0ef-0ca5de063c1a.jpg)

![bBMs3rl](https://user-images.githubusercontent.com/83414134/205557531-aecbfc0e-8026-4450-b707-9f64714e3670.png)
그저 VStack 을 Form 으로 변경하는 것 뿐!
easy!!

### 🍞 Button 의 label
버튼 부분을 조금 자세히 보자.

![ltLWciB](https://user-images.githubusercontent.com/83414134/205557591-7c2bd1d5-57d6-4468-85f1-b447a9839d9e.png)
버튼에는 label 을 넣을 수 있는데, label 은 View 를 반환하는 형태로 되어 있다.
그러니 View 를 반환하는 그 어떤 것도 올 수 있다!

![cagkw3D](https://user-images.githubusercontent.com/83414134/205557629-4de55fc9-e76c-4cbe-a779-88157102a6cd.png)
Text 든

![1EmyXun](https://user-images.githubusercontent.com/83414134/205557643-a7104939-0d01-4ae6-b819-317da7e9cf17.png)
Image 든

![yO6ymKy](https://user-images.githubusercontent.com/83414134/205557650-385223c5-70f3-4091-a0d4-4cc34f6d578f.png)
VStack 이든 모두 넣을 수 있다.

![oD7Fwr9](https://user-images.githubusercontent.com/83414134/205557664-a649a8c3-3b60-4578-8b61-c029acceabed.jpg)

이렇게 엄청 다양한 종류의 버튼을 모두 ```Button``` 을 사용해서 만들 수 있다.
물론 버튼에도 modifier 를 추가해서 더 다양한 수정도 가능하다.

### 🍞 적응 제어, 다양한 플렛폼 활용
![KsOCl8D](https://user-images.githubusercontent.com/83414134/205557877-7681033f-588e-439b-ba6f-ce0c33d53e69.png)

**적응 제어**
* 비주얼이 아닌 목적을 선언
* 기본적인 기능보다 똑똑하다
* 재사용 가능성이 높다
* 강렬한 커스터 마이즈 기능

![behq0L2](https://user-images.githubusercontent.com/83414134/205557999-6fef1a04-279b-4d91-815f-4fd2b2307375.jpg)
우리가 워치에도 살짝 구현을 해보자.

```Toggle``` 은 플렛폼에 관계없이 작동한다.

버튼과 다른 점은 Bool 값을 바인딩 한다는 것이다.
**(대부분의 primitive 타입이 지원하고 잇다.)**

![qK1db7s](https://user-images.githubusercontent.com/83414134/205558057-f0ca9cb5-996a-4186-8325-160df259b151.png)
Toggle은 VoiceOver 기능도 완벽하게 지원하고 있다.
저런 식으로 읽어준다.

![oUnYE9N](https://user-images.githubusercontent.com/83414134/205558075-b7001f11-76c9-4674-9aa7-56ba77a70340.png)
물론 우리가 Text 가 아니라 이미지를 넣거나 그랬을 때는 accessibility를 지정해 줄 수 도 있다.

> 더 자세한 내용은 Accessibility in SwiftUI WWDC 를 보면 된다고 한다.
이번엔 macOS 에 Toggle 을 적용해 보자.

![lwLvNcB](https://user-images.githubusercontent.com/83414134/205558234-bdeeaf61-08d2-4b19-b8c4-14f132b6a64e.jpg)
Toggle 이 아니라 macOS 에 맞게 picker 를 사용할 것이다.

![bsMJF68](https://user-images.githubusercontent.com/83414134/205558253-bffd99a0-381a-4b88-b9da-58093045133a.jpg)

![vsbFwjU](https://user-images.githubusercontent.com/83414134/205558271-082d7b20-1c02-4957-9799-7352cd5af89f.jpg)
Picker 도 List 처럼 바인딩 할 값을 받을 수 있고, 그것에 대한 tag를 설정할 수 있다.
다양한 picker 스타일이 있는데, 여기서는 radio Group 을 선택했다.

![2QjEW7P](https://user-images.githubusercontent.com/83414134/205558297-cf570266-54a5-488e-95a7-d493f607dfb7.png)

![DI34ffX](https://user-images.githubusercontent.com/83414134/205558311-9bfe92b7-133e-4813-822b-cd0163dbd06e.jpg)
이런식으로 많이 만드는 것도 가능은 하다. 하지만

![lXVLBOj](https://user-images.githubusercontent.com/83414134/205558333-d8fa98b7-f0c2-4845-8b70-829e2f2ec2c9.jpg)
ForEach 를 활용하면 이렇게 더 간단하게 만들 수 있다.
SwiftUI 다양한 플렛폼에서 지원되는 frame work다!

![BZ6S9ID](https://user-images.githubusercontent.com/83414134/205558383-8fd7e625-ad00-40f9-a8f3-b302a8126811.png)
mac 에서 우클릭하면 나오는 contextMenu 부분을 보자.
잘보니 Toggle 같기도 하고 Button 같기도 한게 익숙하다.
그래서 실제로도 Toggle 과 Button 을 사용해서 구현할 수 있다.

Form 을 다시한번 보자.

![YJ558oz](https://user-images.githubusercontent.com/83414134/205558409-8b053048-1bc0-4311-ac9c-dc41fb0b339e.jpg)
전체적으로 이렇게 색깔을 지정할 수도 있다.

![ff0V70F](https://user-images.githubusercontent.com/83414134/205558436-e469ad21-57e1-432a-a166-8b1d45ee6f11.jpg)
특정 조건에서 버튼의 작동을 막을 수도 있고

![KnMEv5b](https://user-images.githubusercontent.com/83414134/205558453-65185420-64b1-4522-94dc-b6a18314010e.jpg)
네트워크에 연결이 안되어 있으면 이 모든 것을 못하게 할 수도 있다.

![dw7JPfJ](https://user-images.githubusercontent.com/83414134/205558475-8e2367ac-e8e2-422b-b7bf-2c35e3f477e0.jpg)
물론 이렇게 더 깔끔하게 짜는 것을 더 선호한다.

### 🍞 Environment
![WtovFTd](https://user-images.githubusercontent.com/83414134/205558508-67fdd2f5-b440-473a-a180-bc172c4551dd.png)

![Yw0K848](https://user-images.githubusercontent.com/83414134/205558515-4045677c-22fd-4feb-ae0e-9f9bd8fd28ff.png)
Environment 에는 많은 사항이 포함되어 있다.

![cGh7SLS](https://user-images.githubusercontent.com/83414134/205558540-e95ab926-f08a-469a-ae3f-0dc8e9068efc.png)
모든 뷰는 상위 뷰로 부터 enviornment를 받는다.

![SDJpdxT](https://user-images.githubusercontent.com/83414134/205558575-fc1ce985-5ee0-494e-9a7c-d3f3218e5551.png)
여기 레이아웃 디렉션을 상위 뷰로부터 받는 것이 environment를 받고 있다고 표현할 수 있다.

![0KaGH3r](https://user-images.githubusercontent.com/83414134/205558596-6f19ddc1-0a17-4407-ad48-6c1266f8cfcc.jpg)
environment는 우리가 다양한 환경을 만드는 것을 아주 잘 도와준다.
일단 우리 앱의 으로 아보카도 토스트에 정확하 계란의 위치를 정하는 뷰를 만들어 보자.

![C8SdYKv](https://user-images.githubusercontent.com/83414134/205558776-453f3612-ebf9-4ab4-975e-680c63b24e2e.jpg)
일단 Egg 이미지를 드레그 할 수 있게 gesture화 포시션을 만들었다.

![Bc9h1VV](https://user-images.githubusercontent.com/83414134/205558793-437eecbe-d63c-431d-982f-72c63e3bf9f1.jpg)
근데 주문을 받다보면 egg 가 부족하거나 그런 이유 때문에 disable 해야 할 때가 있다.
우리가 gesture 를 사용하고 있기 때문에 이건 전역적으로 잘 된다.

![aCRC2ex](https://user-images.githubusercontent.com/83414134/205558808-a5342932-2ae9-44ff-85ab-6c4671ffd13c.jpg)
그런데 계란이 떨어졌다는 것이 전역적으로 알려야 하는 정보라면 environment 에서 관리 할 수 도 있다.
disable 됐을 때는 이미지의 채도 자체를 줄여 주어서 지금 디스에이블 상태라는 것을 알게 하기 까지 하는 덤이다.

값이 업데이트 되면 뷰가 다시 그려지기 때문에, 업데이트의 문제는 걱정하지 않아도 된다.

## Navigation your app

![sdgnDLZ](https://user-images.githubusercontent.com/83414134/205558890-80ca7ebc-5dca-4619-ae7b-588a2782a7ca.jpg)
이 앱을 잘 만들었는데 일반적인 Navigation style 이 아니라는 문제가 있다.

화면이동을 해보자.

### 🍞 NavigationView
![wGIFddW](https://user-images.githubusercontent.com/83414134/205558909-0b9af3a7-f482-4938-a2bd-04f6b34ad007.jpg)
일단 NavigationView 로 OrderForm 을 감쌀 수 있다.
.navigationBarTitle 을 사용해서 title 을 꾸밀 수도 있다.

EggLocationPicker 라는 항목을 탭하면 화면이 계란 위치 선택하는 뷰로 이동하는 것을 구현 해보자.

![cmTnnzu](https://user-images.githubusercontent.com/83414134/205558932-5a5899b8-5002-4810-8873-097de95fd078.png)
NavigationButton 을 저렇게 추가하면 된다.

![6PUrisg](https://user-images.githubusercontent.com/83414134/205558970-7bbd68fc-cfde-4898-9d01-0fb59b0c1155.jpg)
이동된 뷰에서는 자동으로 backButton 이 생기고
Baritem 을 추가하면 reset을 만들 수도 있다.

### 🍞 TapView
![dPnIk7l](https://user-images.githubusercontent.com/83414134/205559103-96911203-12f5-4490-a50c-8bcd58f4655d.jpg)
Order List 는 완전히 다른 개념이니
TapView 로 표현하자.

![Q4ysyAM](https://user-images.githubusercontent.com/83414134/205559116-b284b6e2-c719-4bba-9c60-3881b687f7d0.jpg)
이렇게 넣고 각 뷰에 따라 tabItemLabel 을 설정해 줄 수 있다.

![su9LMNg](https://user-images.githubusercontent.com/83414134/205559132-5a768706-c2b5-4709-b0d6-ba9729bc1f3f.jpg)
![jIuVU9s](https://user-images.githubusercontent.com/83414134/205559143-8d6081d7-98f2-4ceb-b1f9-7ec500fbfc4e.jpg)
이거 아이폰에서는 이런 형태가 좋은데
아이패드나 맥북에서는 화면이 크니 스플릿뷰로 보여주게 된다.
물론 세부 정보는 조금 설정을 해주어야 한다.

중요한 포인트는 모두 같은 Navigation 이라는 것을 공유 하고 있다는 것이다.





