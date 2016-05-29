### 스칼라 컬렉션 API
* 사용하기 쉬움
 20~50개의 메소드만 알아두면 된다...
* 간결함
* 안전함
 * 타입검사를 통해 컴파일 시간에 애러 감지
* 빠름
 * 컬렉션 연산은 튜닝과 최적화 된것
* 보편적임
 * 어떤 연산을 제공하는 것이 타당하다면 각 컬렉션은 같은 연산을 제공한다.

### 변경 가능, 변경 불가능 컬렉션
스칼라 컬렉션에서는 변경 불가능한 것과 변경 가능한 것을 조직적으로 구분한다.
* 변경 가능 컬렉션은 메모리상에서 변경하거나 확장할 수 있는 컬렉션이다.
* 코든 컬렉션 클래스는 scala.collection 패키지나 그 하위 패키지인 mutable, immutable, generic 패키지 안에 있다.
* 컬렉션 자체의 정적 타입은 변경을 위한 연산을 제공하지 않는다.
 * 실행 시점의 타입은 변경 가능한 컬렉션 일 수도 있다.
* 기본적으로 스칼라는 항상 변경 불가능한 컬렉션을 선택한다.
 * 앞에 mutable 패키지를 import 하지 않으면 기본적으로 변경 불가능한 컬렉션을 참조한다.
* 컬렉션 계층구조에 있는 마지막 패키지는 collection.generic 이다.
 * 이 클래스에는 컬렉션을 만드는 구성 요소가 들어 있다.
 * 보통 컬렉션 클래스들은 자신이 제공하는 연산에 대한 구현은 generic 에 있는 클래스에 위임한다.
 * 하지만 최종사용자가 generic 컬렉션에 접근할 일은 거의 없다.

### 컬렉션 일관성
어떤 종류의 컬렉션이라도 같은 일관된 문법으로 생성 할 수 있다.
```
Traversable
    Iterable
        Seq
            IndexedSeq
                Vector
                ResizableArray
                GenericArray
            LinearSeq
                MutableList
                List
                Stream
            Buffer
                ListBuffer
                ArrayBuffer
        Set
            SortedSet
                TreeSet
            HashSet (mutable)
            LinkedHashSet
            HashSet (immutable)
            BitSet
            EmptySet, Set1, Set2, Set3, Set4
        Map
            SortedMap
                TreeMap
            HashMap (mutable)
            LinkedHashMap (mutable)
            HashMap (immutable)
            EmptyMap, Map1, Map2, Map3, Map4
```
```scala
Traversable(1, 2, 3)
  Iterable("x", "y", "z")
  Map("x" -> 24, "y" -> 25, "z" -> 26)
  Set(Color.Red, Color.Green, Color.Blue)
  SortedSet("hello", "world")
  Buffer(x, y, z)
  IndexedSeq(1.0, 2.0)
  LinearSeq(a, b, c)
```
모든 컬렉션은 ```Traversable``` 이 제공하는 API를 지원하지만 반환하는 타입은 루트 클래스인 ```Traversable``` 이 아니고 구체적인 개별 클래스다.
```scala
scala> List(1, 2, 3) map (_ + 1)
        res0: List[Int] = List(2, 3, 4)
        scala> Set(1, 2, 3) map (_ * 2)
        res1: scala.collection.immutable.Set[Int] = Set(2, 4, 6)
```

### Traversable 트레이트
컬렉션 계층의 가장 꼭대기에는 Traversable(순회가능)가 있다. Traversable 에 있는 유일한 연산은 ```foreach``` 뿐이다.
```scala
def foreach[U](f: Elem => U)
```
클래스가 Traversable을 구현하려면 이 메소드만 정의하면 된다. 다른 모든 메소드는 Traversable의 것을 상속한다.
foreach 메소드의 목적은 컬렉션의 모든 원소를 순회하면서 주어진 연산 f 를 각 원소에 적용하는 것이다.  
연산타입은 ```Elem => U ``` 로 Elem은 컬렉션 원소의 타입이고, U는 임의의 결과 타입이다.
* f를 호출하는 이유는 부수 효과 때문이다.
메소드 들은 555p를 참조

### Iterable 트레이트
두번째 트레이트는 ```Iterable``` 이다.  
```Iterable``` 는 컬렉션의 원소를 하나하나 돌려준다. ```Iterable```은 ```Traversable``` 에 있는 ```foreach``` 메소드를 ```iterator``` 를 사용해 정의한다.
```scala
def foreach[U](f: Elem => U): Unit = {
    val it = iterator
    while (it.hasNext) f(it.next())
}
```
```Iterable```의 서브 클래스 중 상당수는 ```Iterable``` 에 있는 표준 ```foreach``` 구현을 오버라이드 한다.  
```Iterable```에는 이터레이터를 반환하는 메소드가 2가지 더 있다.
* grouped
* sliding
```scala
scala> val xs = List(1, 2, 3, 4, 5)
  xs: List[Int] = List(1, 2, 3, 4, 5)
  scala> val git = xs grouped 3
  git: Iterator[List[Int]] = non-empty iterator
  scala> git.next()
  res2: List[Int] = List(1, 2, 3)
  scala> git.next()
  res3: List[Int] = List(4, 5)
  scala> val sit = xs sliding 3
  sit: Iterator[List[Int]] = non-empty iterator
  scala> sit.next()
  res4: List[Int] = List(1, 2, 3)
  scala> sit.next()
  res5: List[Int] = List(2, 3, 4)
  scala> sit.next()
  res6: List[Int] = List(3, 4, 5)
```
추가 메소드들은 561p를 참조.

#### Traversable 과 Iterable이 각각 존재하는 이유는 무엇인가?
 * Traversable 이 있는 이유 중 하나는 때때로 iterator을 구현하는 것보다 foreach 메소드의 구현을 효율적으로 하는 편이 쉬운 경우가 있기 때문이다.