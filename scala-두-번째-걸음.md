#scala 두 번째 걸음
3장은 2장에서보다 더욱 고급 주제를 소개 할것이다.

### 배열에 타입 파라미터를 지정해보자
* scala 에서는 new를 사용해 객체를 인스턴스화 할 수 있다. (클래스 생성)
* 파라미터화(parameterization)이라는 말은 인스턴스를 생성할 때 그 인스턴스를 설정 한다는 뜻
 * 생성자에 값을 넘기느다.
* 인스턴스를 파라미터화 할 때는 하나이상의 타입을 각괄호[] 사이에 지정한다
```
val greetStrings = new Array[String](3)

greetStrings(0) = "Hello"
greetStrings(1) = ", "
greetStrings(2) = "world!\n"

for(i <- 0 to 2)
  print(greetStrings(i)
```
* 좀 더 명시적인 코드로 만들려면
```
val greetStrings: Array[String] = new Array[String](3)
```