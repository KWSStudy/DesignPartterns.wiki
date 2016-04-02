### MP3에대한 MVC
![](https://raw.githubusercontent.com/KWSStudy/DesignPartterns/0678b828cb148776111851ab30fcaa4f100eb075/images/model-view-controller-p567.JPG)

### 디자인 패턴의 관계에서 바라본 MVC
![](https://github.com/KWSStudy/DesignPartterns/blob/master/images/mvc.png?raw=true)

1. 사용자는 뷰하고만 접촉할 수 있다.
2. 컨트롤러에서 모델한테 상태를 변경하라는 요청을 한다. 
3. 컨트롤러에서 뷰를 변경해 달라고 요청할 수도 있다.
4. 상태가 변경되면 모델에서 뷰한테 그 사실을 알린다.
5. 뷰에서 모델한테 상태를 요청한다. 

### 패턴 안경을 끼고 MVC를 살펴보자

![](https://github.com/KWSStudy/DesignPartterns/blob/master/images/mvc2.png?raw=true)

* 스트래티지 패턴의 적용 원칙
- 자주 바뀌는 부분(기능)을 바뀌지 않는 부분과 분리하여 캡슐화 한다.

스트래티지 패턴- 뷰 객체를 여러 전략을 써서 제공한다. 전략은 컨트롤러가 제공한다. 뷰에서는 애플리케이션의 겉모습에만 신경을 쓰고, 인터페이스의 행동에 대한 결정은 모두 컨트롤러한테 맡긴다. 스트래티지 패턴을 사용하는 것은 뷰를 모델로부터 분리시키는데 도움이 된다.
