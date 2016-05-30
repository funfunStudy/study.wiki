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

#### Iterable의 분류
상속 계층에서 Iterable 아래에는 Seq, Set, Map 이렇게 세 가지 트레이트가 있다. 이 세가지 트레이트의 공통점은 PartialFunction 을 구현해서 apply 와 isDefineAt 메소드를 제공한다. 하지만 각 트레이트가 PartialFunction을 구현하는 방식은 각기 다르다.
```scala
Seq(1, 2, 3)(1) == 2
Set('a', 'b', 'c')('b') == true
Set()('a') == false
Map('a' -> 1, 'b' -> 10, 'c' -> 100)('b') == 10
```

### 시퀀스 트레이트 : Seq, IndexedSeq, LinearSeq
Seq 트레이트는 시퀀스를 표현한다. 시퀀스는 길이가 정해져 있고 각 원소의 위치를 0 부터 시작하는 정해진 인덱스로 지정할 수 있는 일종의 Iterable이다.  
연산들은 564p를 참조.

Seq 트레이트에는 두 가지 하위 트레이트 LinearSeq와 IndexedSeq 가 있다. 이들은 새로운 연산을 추가하지는 않지만 성능 특성이 다르다.
* 선형 시퀀스는 더 효율적인 head와 tail 연산을 제공하지만 인덱스 시퀀스는 더 효율적인 apply, length, update 연산을 제공한다.
* List나 Stream 은 가장 많이 쓰이는 선형 시퀀스다.
* Aray와 ArrayBuffer는 가장 많이 쓰이는 인덱스 시퀀스다.
* 벡터는 사실상 인덱스 시간과 선형접근 시간 비용이 상수라 할 수 있다. 따라서 인덱스와 선형접근을 모두 사용해야 하는 혼합 접근 패턴의 경우 벡터가 좋은 기반 클래스가 될 수 있다.

#### 버퍼
변경 가능한 시퀀스의 중요한 하위 범주로 버퍼가 있다. 기존 원소의 변경을 허용할 뿐만 아니라 원소 삽입과 원소 제거도 지원하며 버퍼의 맨 뒤에 효율적으로 원소를 추가하도록 지원한다.  
주요 메소드에는 맨 뒤에 원소를 추가하는 += , ++=, 맨 앞에 원소를 추가하는 +=: 와 ++=: 이 있고 원소 삽입을 위한 insert와 insertAll, 원소 제거를 위한  -= 와 remove가 있다.
연산들은 567p 참조

### 집합
집합은 원소 중복을 허용하지 않는 Iterable 이다.
연산은 569p 참조

* 변경 불가능한 집합과 마찬가지로 변경 가능 집합도 원소 추가를 위한 +, ++ 나 원소 제거를 위한 -, -- 를 제공한다. 하지만 이런 연산은 집합을 복사하기 때문에 변경 가능한 집합에서는 잘 사용하지 않는다.
* 변경 가능 집합에서는 더 효율적인 대안으로 변경 메소드 +=, -=를 제공한다.
* s += elem 은 s집합에 elem을 부수 효과를 사용해 추가하고, 그렇게 변한 집합을 결과로 반환한다.
* s -= elem은 s집합에서 elem을 부수효과를 사용해 제거하고, 그렇게 변한 집합을 결과로 반환한다.
* += 나 -= 외에도 순회 가능한 컬렉션이나 이터레이터에 있는 여러 원소를 집합에 추가, 제거할 수 있는 ++=, --=도 있다.

```scala
scala> var s = Set(1, 2, 3)
  s: scala.collection.immutable.Set[Int] = Set(1, 2, 3)
  scala> s += 4; s -= 2
  scala> s
  res9: scala.collection.immutable.Set[Int] = Set(1, 3, 4)
```
```scala
scala> val s = collection.mutable.Set(1, 2, 3)
  s: scala.collection.mutable.Set[Int] = Set(1, 2, 3)
  scala> s += 4
  res10: s.type = Set(1, 4, 2, 3)
  scala> s -= 2
  res11: s.type = Set(1, 4, 3)
```
* 최종효과는 거의 비슷하지만 하는일은 많이 다르다.
* add와 remvoe도 제공하지만 연산에 대해 효과가 있는데 boolean 값을 반환한다.
* 변경 가능한 집합에 대한 기본 구현에서는 해시 테이블을 사용해 집합의 원소를 저장한다.
* 변경 불가능한 집합의 기본 구현은 집합에 들어 있는 원소의 개수에 따라 가변적인 표현방식을 사용한다.
 * 빈 집합은 싱글톤 객체를 단 하나 사용
 * 원소가 4개 이하인 집합은 모든 원소를 필드로 지정하는 방식
 * 4개가 넘어가는 집합은 해시 트라이를 사용한다.
* 원소가 4개 이하인 변경 불가능한 집합은 변경 가능 집합보다 훨씬 작고 훨씬 효율적이다. 따라서 집합 크기가 작다면 변경 불가능한 집합을 사용하도록 노력하자.

#### 정렬 집합
SortedSet은 원소를 집합에 추가한 순서와 관계없이, 정렬 순서대로 원소를 순회할 수 있는 집합이다.
* SortedSet의 기본 표현은 왼쪽 하위 트리에 있는 원소들이 오른쪽 하위 트리에 있는 원소들 보다 더 작아야 한다는 불변조건을 지키는, 순서가 정해진 이진 트리다.
 * 그러므로 중위순회 만으로 모든 트리 원소를 점점 커지는 순서로 돌려 줄 수 있다.
 * 스칼라의 immutable.TreeSet 클래스는 red-black tree를 사용해 이런 순서에 대한 불변 조건을 유지하는 동시에 트리의 균형을 유지한다.

빈 트리를 만들려면 원하는 순서를 지정해야만 한다.

```scala
scala> val myOrdering = Ordering.fromLessThan[String](_ > _)
  myOrdering: scala.math.Ordering[String] = ...
```
이를 사용해 빈 트리 집합을 만들 수 있다.
```scala
scala> import scala.collection.immutable.TreeSet
  import scala.collection.immutable.TreeSet
  scala> TreeSet.empty(myOrdering)
  res12: scala.collection.immutable.TreeSet[String] = TreeSet()
```
순서를 지정하는 대신 빈 집합의 원소 타입을 지정 할 수도 있다. 그렇게 하면 해당 원소 타입의 기본 순서를 사용한다.
```scala
scala> val set = TreeSet.empty[String]
  set: scala.collection.immutable.TreeSet[String] = TreeSet()
```
새 집합을 트리 집합으로부터 만드는 경우, 원래 집합의 순서를 그대로 유지할 것이다.
```scala
scala> val numbers = set + ("one", "two", "three", "four")
  numbers: scala.collection.immutable.TreeSet[String] =
    TreeSet(four, one, three, two)
```
정렬 집합은 원소의 범위도 지원한다. 

#### 비트집합
비트 집합은 음이 아닌 정수 원소들을 저장하는 집합이다.
 * 하나 이상의 워드에 비트를 꾸려 넣는 방식으로 구현
 * 비트집합의 내부 표현은 Long의 배열을 사용한다.
 * 첫 번째 Long은 0 부터 63까지, 두번째 Long은 64부터 127까지를 처리하는 식의 알고리즘을 사용
 * 모든 64 비트 Long에 대해 어떤 비트가 1이면 그 비트 위치에 해당하는 값의 원소가 집합에 들어 있고, 0 이면 집합에 없다.
  * 따라서 비트 집합의 크기는 그 안에 저장한 가장 큰 정수 원소 값에 따라 달라진다.
 * 작은 원소가 많이 들어 있는 경우 비트 집합은 다른 집합보다 훨씬 작은 공간을 차지한다.
 * 비트 집합을 사용하면, contains를 사용한 원소 포함 검사나 +=, -=를 사용한 원소 추가나 제거가 아주 효율적이다.

### 맵
맵은 키와 값의 쌍의 Iterable이다.
연산은 575p 참조.
* 맵에대한 추가와 변경 연산은 집합에서와 마찬가지다.
* 집합처럼 변경 가능한 맵도 +, -, updated 같은 파괴적이지 않은 추가/변경 연산을 제공하지만, 변경 가능 맵을 복사해야 하기 때문에 자주 사용하지는 않는다.
* 보통 m(key) = value 나 m+=(key -> value) 방식을 사용해 그자리에서 변경. 또는 m put (key, value)라는 변형도 있다.
* 맵을 캐시로 사용하는 경우 getOrElseUpdate 가 유용하다.

```scala
scala> def f(x: String) = {
         println("taking my time."); Thread.sleep(100)
         x.reverse }
  f: (x: String)String
```
비용이 많이드는 함수f

f에 부수 효과가 없다고 가정하면, 같은 인자로 다시 f를 호출하면 항상 같은 결과가 나올것이다. 그런 경우 f를 사용해 계산한 인자와 결과 값을 맵에 담아두고, f의 인자를 맵의 키에서 찾을 수 없는 경우에만 f를 호출하면 시간을 절약할 수 있다.

```scala
scala> val cache = collection.mutable.Map[String, String]()
  cache: scala.collection.mutable.Map[String,String] = Map()
```

```scala
scala> def cachedF(s: String) = cache.getOrElseUpdate(s, f(s))
  cachedF: (s: String)String
  scala> cachedF("abc")
  taking my time.
  res15: String = cba
  scala> cachedF("abc")
  res16: String = cba
```

* 에 대한 인자가 '이름에 의한 호출' 임에 유의하라
 * 두번째 인자의 값을 쓰는 경우에만 f("abc")를 호출한다

별로로 구현한 코드.
```scala
def cachedF(arg: String) = cache get arg match {
          case Some(result) => result
          case None =>
            val result = f(arg)
            cache(arg) = result
            result
}
```

### 동기화한 집합과 맵
스레드 안전한 맵이 필요하다면 SynchronizeMap 트레이트를 원하는 특정 맵 구현에 믹스인 하면 된다.
```scala
new HashMap[String, String] with
          SynchronizedMap[String, String]
```
```scala
override def default(key: String) =
          "Why do you want to know?"
```
```scala
import scala.collection.mutable.{Map,
            SynchronizedMap, HashMap}
        object MapMaker {
          def makeMap: Map[String, String] = {
              new HashMap[String, String] with
                  SynchronizedMap[String, String] {
                override def default(key: String) =
                  "Why do you want to know?"
} }
}
```
동기적인 컬렉션을 사용하려고 고려 중이라면 이런 방법 대신에 java.util.concurrent의 사용을 생각해 보거나 스칼라 액터에 동기화를 고려하지 않은 컬렉션을 사용하는 쪽이 나을 것이다. 액터는 32장에서 설명

### 변경 불가능한 구체적인 컬렉션 클래스
스칼라가 제공하는 변경 불가능한 구체적인 컬렉션 클래스는 다양하다. 각각은 구현하는 트레이트나 무한한지 여부, 여러 연산의 속도 등이 다르다.

* 리스트
 * 리스트는 유한한 변경 불가능한 시퀀스다.
 * head나 tail에 접근하기 위해서는 상수시간이 걸린다.
 * 다른 많은 연산은 선형 시간이 걸린다. 16장과 22장에 자세히 설명
* 스트림
 * 스트림은 리스트와 비슷하지만, 원소를 지연 계산한다는 점이 다르다. 이로 인해 스트림은 무한할 수가 있다.
 * 외부에서 요청하는 원소만 계산한다. 그 외에는 리스트와 비슷하다.
 * 리스트를 :: 연산자로 구성하는 반면 스트림은 #::를 사용해 구성한다.
```scala
scala> val str = 1 #:: 2 #:: 3 #:: Stream.empty
  str: scala.collection.immutable.Stream[Int] = Stream(1, ?)
```
 * 이 스트림의 헤드는 1이고 테일은 2와 3이 들어있지만 인터프리터가 테일 부분을 표시하지 않았다.
  * 이는 아직 계산이 이뤄지지 않았기 때문이다.
  * 스트림은 요청을 받으면 그 때 계산을 한다. 따라서 스트림의 toString 메소드는 추가 계산을 요구하지 않도록 주의를 기울인다.
* 백터
리스트를 사용하는 알고리즘이 주의 깊게 헤드만을 처리한다면 매우 효율적이다.   
* 리스트에 헤드에 접근, 추가, 제거하는 데는 상수 시간이 걸린다.
* 리스트의 뒤쪽에 있는 원소에 접근하거나 이를 변경하는 시간은 리스트의 길이에 선형으로 비례해 길어진다.
벡터는 스칼라 2.8 부터 생긴 새로운 컬렉션이다.
* 헤드가 아닌 원소도 효율적으로 접근 할 수 있다.
* 벡터에 있는 임의의 원소에 접근하려면 아래 정의한 대로 '사실상 상수 시간'이 걸린다.
* 리스트의 헤드에 접근하거나 배열의 원소를 읽을 경우 보다는 더 큰 상수시간이긴 하지만 그래도 상수 시간이다.
* 벡터를 사용하는 알고리즘은 시퀀스의 헤드에만 접근하고자 조심할 필요가 없다.
* 벡터는 여타 시퀀스와 마찬가지로 만들고 변경할 수 있다.
```scala
scala> val vec = scala.collection.immutable.Vector.empty
  vec: scala.collection.immutable.Vector[Nothing] = Vector()
  scala> val vec2 = vec :+ 1 :+ 2
  vec2: scala.collection.immutable.Vector[Int] = Vector(1, 2)
  scala> val vec3 = 100 +: vec2
  vec3: scala.collection.immutable.Vector[Int]
    = Vector(100, 1, 2)
  scala> vec3(0)
  res23: Int = 100
```
* 벡터는 넓고 얕은 트리로 표현한다.
* 모든 트리 노드에는 32개의 벡터 원소를 넣거나, 32개의 다른 트리 노드를 넣을 수 있다.
* 원소가 32개 이하인 벡터는 노드 하나로 표현 할 수 있다.
* 원소가 1024(32*32)개가 될 때까지는 한 번만 간접 노드를 거치면 접근이 가능하다.
* 2개의 노드를 거치면 2의 15승, 3개의 노드를 거치면 2의 20승 ...일반적인 경우 원소 선택은 최대 5단계 정도의 기본 배열 접근으로 가능하다.
* 벡터는 변경 불가능하기 때문에 벡터의 원소를 그 자리에서 바꿀 수 없다.
 * 벡터는 변경 불가능하기 때문에 벡터의 원소를 그 자리에서 바꿀 수 없다.
 * updated 메소드를 사용해 주어진 벡터와 원소가 단 하나만 다른 새 벡터를 만들 수 있다.
```scala
scala> val vec = Vector(1, 2, 3)
  vec: scala.collection.immutable.Vector[Int] = Vector(1, 2, 3)
scala> vec updated (2, 4)
        res24: scala.collection.immutable.Vector[Int] = Vector(1, 2, 4)
scala> vec
        res25: scala.collection.immutable.Vector[Int] = Vector(1, 2, 3)
```
위 예제를 보면 update를 호출해도 원래 벡터에는 변화가 없다.
* 선택과 마찬가지로, 함수적인 벡터 업데이트도 '사실상 상수시간' 이다.
* 벡터라 빠른 임의 접근 읽기와 빠른 임의 접근 변경 사이에서 균형을 잘 잡고 있기 때문에 변경 불가능한 인덱스가 있는 시퀀스의 기본 구현은 벡터다.

### 변경 불가능한 스택
후입선출(last in first out) 시쿼스가 필요하다면 stack을 사용할 수 있다.
* 원소를 넣을 때는 push
* 원소를 뺄 때는 pop
* 맨 위의 원소를 빼지는 않고 알아보기만 할 때는 top을 사용한다.
* 모든 연산은 상수 시간이 걸린다.
```scala
scala> val stack = scala.collection.immutable.Stack.empty
        stack: scala.collection.immutable.Stack[Nothing] = Stack()
        scala> val hasOne = stack.push(1)
        hasOne: scala.collection.immutable.Stack[Int] = Stack(1)
scala> stack
        res27: scala.collection.immutable.Stack[Nothing] = Stack()
        scala> hasOne.top
res28: Int = 1
scala> hasOne.pop
        res29: scala.collection.immutable.Stack[Int] = Stack()
```
기능상 리스트가 스택을 모두 포함하기 때문에 변경 불가능한 스택을 스칼라에서 사용하는 경우는 드물다
* push는 :: pop은 tail 과 같다.

### 변경 불가능한 큐
* 큐는 스택과 비슷하지만 선입 선출이다.
```scala
scala> val empty = scala.collection.immutable.Queue[Int]()
        empty: scala.collection.immutable.Queue[Int] = Queue()
```

enqueue를 이용하면 변경 불가능한 큐에 원소를 추가 할 수 있다.

```scala
scala> val has1 = empty.enqueue(1)
        has1: scala.collection.immutable.Queue[Int] = Queue(1)
```

여러 원소를 큐에 추가하려면 enqueue에 컬렉션을 넘기면 된다.

```scala
scala> val has123 = has1.enqueue(List(2, 3))
        has123: scala.collection.immutable.Queue[Int]
          = Queue(1, 2, 3)
```

원소를 큐의 맨 앞에서 제거하려면 deque를 사용하면 된다.

```scala
scala> val (element, has23) = has123.dequeue
        element: Int = 1
        has23: scala.collection.immutable.Queue[Int] = Queue(2, 3)
```

dequeue는 제거한 원소와 큐의 나머지 부분을 반환한다는 점을 알아두자.

### 범위
범위range란 간격이 일정한 정수를 순서대로 나열한 시퀀스다.
* 1,2,3 혹은 5, 8, 11, 14 처럼

```scala
scala> 1 to 3
  res30: scala.collection.immutable.Range.Inclusive
    with scala.collection.immutable.Range.ByOne
    = Range(1, 2, 3)
  scala> 5 to 14 by 3
  res31: scala.collection.immutable.Range
    = Range(5, 8, 11, 14)
```

* 미만을 사용하고 싶으면 until을 사용

### 해시 트라이
해스트라이는 변경 불가능한 집합이나 맵을 효율적으로 구현하는 표준적인 방법이다.
* 트라이의 표현은 벡터와 비숫하게 32개의 원소나 32개의 하위 트리를 포함하는 노드를 사용하는 트리다.
* 하지만 선택시 해시코드를 활요한다.