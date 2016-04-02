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

* 스트래티지패턴 :