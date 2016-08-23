## 그루비란
* 전세계 16위 언어비중을 차지 ( http://www.tiobe.com/tiobe-index )
* 안드로이드의 빌드 스크립트로 널리 쓰임
* 기존 언어와는 달리 변수 타입이 동적(dynamical)이고 유연하며, 소스 파일을 컴파일하지 않고 바로 실행시키는 스크립팅 언어
* 리스트와 맵을 위한 리터럴이 언어 자체에 녹아 있어 코딩량이 현격하게 줄고, 개발 시간도 단축

## 문자열
* 작은 따옴표 (') : 자바의 문자열과 거의 같은 용도 
 * String name = '문자열'
* 큰 따옴표 (") : 문자열 내부의 $ 기호로 동적인 내용 추가가능, 내부적으로 그루비의 GString 클래스가 사용
 * String title = "Project: ${project.name}"
 * String name = "Project: $name"

## 메세드 호출 시 괄호 생략
* 인수가 한개 : println 'Hello World!'
* 인수가 여러개 : printf '%5.3f, 345.0
* 인수가 없을때(생락불가능) : println() // ()가 없으면 에러
* 메소드 호출할때(생략불가능) : println someMethod('foo')

## def를 이용한 형 지정 생략
* String name = 'Lee' -> def name = 'Lee'
* def를 이용한 형 지정 생략은 변수, 메소드, 인수, 반환값에도 적용 가능
* def를 지정하는 것은 자바에서 Object형을 지정한 것과 같음.