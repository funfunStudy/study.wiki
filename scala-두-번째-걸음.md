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
* 위에 있는 예제 첫줄과 같은 의미이다.(타입추론)
* array에 대한 접근은 JAVA와 다르다.
 * JAVA는 greetStrings[0] 이런식이지만 scala는 (0) 이다.
* greetStrings의 val로 지정되어 있다. 그래서 greetStrings는 Array[Strings]의 값만 할당 가능하다.
 * 하지만 변수가 나타내는 객체는 잠재적으로 변경이 가능하다. 원소의 값은 변경 하다.
* 0 to 2는 (0).to(2)와 같은 메소드 호출로 바뀐다.
* scala 는 기술적으로는 연산자 오버로드를 제공하지 않는다.
 * 대신에 +, - *, /  등의 문자를 메소드 이름으로 사용한다.
* 또 다른 중요한 개념은 scala에서 왜 배열에 접근 할때 괄호를 사용하는가이다.
 *  scala배열도 다른 객체와 마찬가지로 평범한 클래스의 인스턴스다.
 * 변수뒤에 하나 이상의 값을 괄호로 둘러싸서 호출하면 scala는 그 코드를 변수에 대해 apply라는 메소드로 호출한다.
  * greetString(i) 는 greetString.apply(i) 로 변경된다.
```
val greetStrings = new Array[Strings](3)
greetStrings.update(0, "Hello")
greetStrings.update(1, ", ")
greetStrings.update(2, "world")
for( i <- 0.to(2))
  print(greetStrings.apply(i))
```
* scala는 배열부터 수식에 이르는 모든 것을 메소드가 있는 객체로 다룬다.

### 리스트를 사용해보자
* 함수형 프로그래밍의 가장 큰 착안점은 메소드에 부수효과가 없어야 한다는 것이다(SideEffect)
* 메소드의 유일한 동작은 계산을 해서 값을 반환만 해야 한다.(flag를 통해 값이 변경되면 안된다.)
* 두 배열을 합칠 때는 ::: 을 사용한다
```
scala> val threeFour = List(3,4)
threeFour: List[Int] = List(3, 4)

scala> val sum = oneTwo ::: threeFour
sum: List[Int] = List(1, 2, 3, 4
```
* 리스트 맨 앞에 값을 추가 할 때는 :: (콘즈) 를 사용한다.
```
scala> val twoThree= List(2,3)
twoThree: List[Int] = List(2, 3)

scala> val oneTwoThree= 1 :: twoThree
oneTwoThree: List[Int] = List(1, 2, 3)

scala> println(oneTwoThree)
List(1, 2, 3)
```
* 빈 리스트는 Nil 값을 사용해서 표현한다.
```
scala> val oneTwoThree= 1 :: 2::3::Nil
oneTwoThree: List[Int] = List(1, 2, 3)
```
* 왜 리스트 뒤에는 추가 하지 않을까?
 * List 클래스는 :+ 라는 이름의 추가 메소드를 제공하기는 한다.
  * 하지만 이 연산을 사용하는 경우는 드말다.
 * 배열의 뒤에 값을 추가하면 N번만큼의 시간이 걸리지만 앞에 추가하는건 상수시간이 걸린다.
 * 배열을 뒤집고 앞에 값을 추가하고 다시 뒤집거나 ListBuffer를 사용한다.(ListBuffer는 22.2절에...)
* 배열 사용법은 88페이지 표를 참고

### 튜플을 사용해보자
* 튜플은 또다른 유용한 컨테이너 객체다.
* 리스트와 마찬가지로 변경 불가능하지만 튜플에는 각기 다른 타입의 원소를 넣을 수 있다.
```
scala> val pair = (99, "test")
pair: (Int, String) = (99,test)

scala> println(pair._1)
99

scala> println(pair._2)
test
```
* scala 타입 추론으로 튜플을 생성한다.
```
scala> val test = ("1", '2', 3, 4.0, true)
test: (String, Char, Int, Double, Boolean) = (1,2,3,4.0,true)
```
* 튜플은 리스트처럼 (0) 으로 원소에 접근할수 없다.
 * 리스트의 apply 메소드는 항상 동일한 타입의 객체를 반환하는 반면 튜플의 각 원소들은 타입이 각기 다를 수 있기 때문이다.
 * 튜플은 0부터 시작이 아니라 1부터 시작한다.
  * 하스켈이나 ML 같이 정적인 타입들은 인덱스를 1부터 시작한다.

### 집합과 맵을 써보자.
scala의 목적은 프로그래머들이 함수형 스타일과 명령형 스타일의 장점을 모두 취할 수 이 있다.
```
scala> var jetSet = Set("Boeing", "Airbus")
jetSet: scala.collection.immutable.Set[String] = Set(Boeing, Airbus)

scala> jetSet += "Lear"

scala> println(jetSet.contains("Cessna"))
false
```
* 변경 가능한 집합만 += 을 제공한다.
* 맵도 마찬가지다.

### 함수형 스타일을 인식하는 법을 배우자
* scala를 사용해 명령형 프로그래밍을 할 수 도 있지만 함수형 스타일을 더 활용하자.
* 두 스타일의 차이를 인지하자.
 * 코드에 var가 있다면 명령형이고 val만 있다면 함수형에 가깝다.

### 파일의 내용을 줄 단위로 읽자
```
import scala.io.Source
if( args.length > 0 ) {
  for (line <- Source.fromFile(args(0)).getLines())
    println(line.length + " " +line)
  }
else
  Console.err.println("please enter filename")
```