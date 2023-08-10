Welcome to the daily_readme wiki!
## 8.10 - css 복습

### 1. css 우선순위에 대하여 (cascading) - 캐스케이딩

#### cascading이란?

'위에서 아래로 흐르는 '. '상속,또는 종속하는'
따라서 선택자에 적용된 많은 스타일 중에 어떤 스타일로 브라우저에 표현할지 결정해주는 원리

(0) 인라인 스타일 (html에 style 속성을 사용해서 지정한 스타일)
(1) 속성 값 뒤에 !important 를 붙인 속성 - 보통 지양하는 편 <br>
(2) HTML에서 style을 직접 지정한 속성<br>
(3) #id 로 지정한 속성<br>
(4) .클래스, :추상클래스 로 지정한 속성 (만약 같은 클래스에 같은 스타일을 두번 사용했다면? 더 밑에 적은 스타일이 지정됨 )<br>
(5) 태그이름 으로 지정한 속성 EX) h1 {} , span {} <br>
(6) 상위 객체에 의해 상속된 속성<br>

### box-sizing 사용

#### box-sizing : content-box ;

일반적으로 content-box가 적용되어 있으며
width와 height를 지정해도 padding과 border의 값에 따라서 실제적으로 차지하는 크기의 수치가 달라진다.

#### box-sizing : border-box ;

border-box라는 스타일을 지정하고 width와 height를 지정하면 padding과 border가 지정한 width와 height안에서 지정되기 때문에 실제적으로 차지하는 크기도 변하지 않는다.
일반적으로 border-box를 지정하는 것이 유지보수에 편하다.

### border vs outline

border-box 를 지정했을 때 border 속성르 사용하면 width 안쪽에 border가 형성되고 outline을 사용하면 width 밖에 형성이 된다. => 결국 실질적 크기가 더 크게 보임
(필요에 따라서 사용하기)

### inlineblock

block처럼 한줄에 하나씩 배치하지만 실제 사이즈는 inline처럼 컨텐츠의 크기만큼 차지하는 속성
