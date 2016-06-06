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
* 모든 컬렉션 클래스는 scala.collection 패키지나 그 하위 패키지인 mutable, immutable, generic 패키지 안에 있다.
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

#### 리스트
 * 리스트는 유한한 변경 불가능한 시퀀스다.
 * head나 tail에 접근하기 위해서는 상수시간이 걸린다.
 * 다른 많은 연산은 선형 시간이 걸린다. 16장과 22장에 자세히 설명

#### 스트림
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

####  백터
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

#### 변경 불가능한 스택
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

#### 변경 불가능한 큐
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

#### 범위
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

#### 해시 트라이
해스트라이는 변경 불가능한 집합이나 맵을 효율적으로 구현하는 표준적인 방법이다.
* 트라이의 표현은 벡터와 비숫하게 32개의 원소나 32개의 하위 트리를 포함하는 노드를 사용하는 트리다.
* 하지만 선택시 해시코드를 활용한다.
* 스칼라에서 맵이나 집합에서는 기본 구현으로 트라이를 사용한다.

#### 적흑 트리
적흑 트리는 일부 노드는 '빨간색' 일부 노드는 '검은색'으로 표시해둔 균형 2진 트리다.  
스칼라는 집합과 맵에 대한 내부 표현으로 적흑 트리를 제공한다. 이를 사용하려면 TreeSet이나 TreeMap을 사용해야 한다.

```scala
scala> val set = collection.immutable.TreeSet.empty[Int]
        set: scala.collection.immutable.TreeSet[Int] = TreeSet()
        scala> set + 1 + 3 + 3
        res33: scala.collection.immutable.TreeSet[Int]
          = TreeSet(1, 3)
```

적흑 트리는 스칼라 SortedSet의 표준 구현이기도 하다. 적흑 트리를 사용하면 모든 원소를 정렬 순서대로 방문할 수 있는 효율적인 이터레이터를 만들 수 있기 때문이다.

#### 변경 불가능한 비트 집합
비트 집합은 작은 정수들의 컬렉션을 그 정수들보다 더 큰 정수의 비트로 표현한다.
* 예를들어 3,2,0 을 포함하는 비트 집합은 2진수 1101, 즉 10진수 13으로 표현할 수 있다.

내부적으로 비트 집합은 64비트 Long의 배열을 사용한다. 배열의 첫 번째 Long은 0부터 63까지의 정수를 표현하고, 두 번째 Long은 64부터 127까지를 표현하는 식이다

* 비트 집합 연산은 매우 빠르다.
* 원소 포함 여부 검사는 상수 시간이 걸린다.
* 원소를 추가하는데 걸리는 시간은 Long의 개수에 선형으로 비례한다.

#### 리스트 맵
리스트 맵은 키-값 쌍의 연결 리스트로 맵을 표현한다.
* 일반적으로 리스트 맵에 대한 연산은 전체 리스트를 이터레이션해야 한다.
* 리스트 맵에 대한 연산은 맵의 크기에 선형으로 비례하는 시간이 걸린다.
* 표준적인 변경 불가능 맵이 더 빠르기 때문에 스칼라에서 리스트 맵을 사용할 일은 거의 없다.
* 어떤 이유로든 맵의 첫 원소를 다른 원소들 보다 더 자주 선택해야 하는 방식으로 구성하는 경우에는 사용한다.

### 변경 가능한 구체적인 컬렉션 클래스

#### 배열버퍼
배옆 버퍼에 대해서는 17.1 에 설명되있다.
* 배옆버퍼에 대한 대부분의 연산은 배열과 속도가 같다.
* 각 연산은 단지 내부의 배열을 호출하거나 변경하기 때문이다.
* 추가로 배열 버퍼는 데이터를 배열 끝에 효율적으로 추가 할 수 있다.
* 배열 버퍼에 원소를 추가하는데는 상수 분할 상환 시간이 걸린다.
```scala
cala> val buf = collection.mutable.ArrayBuffer.empty[Int]
  buf: scala.collection.mutable.ArrayBuffer[Int]
    = ArrayBuffer()
  scala> buf += 1
  res37: buf.type = ArrayBuffer(1)
  scala> buf += 10
  res38: buf.type = ArrayBuffer(1, 10)
  scala> buf.toArray
  res39: Array[Int] = Array(1, 10)
```

#### 리스트버퍼
리스트버퍼는 배열 버퍼와 비슷하지만 내부에서 배열 대신 연결 리스트를 사용한다는 점이 다르다.
* 버퍼를 다 구성한 다음에 리스트로 변환할 예정이라면 배열버퍼 대신에 리스트 버퍼를 사용하는게 좋다.

```scala
scala> val buf = collection.mutable.ListBuffer.empty[Int]
  buf: scala.collection.mutable.ListBuffer[Int]
    = ListBuffer()
  scala> buf += 1
  res40: buf.type = ListBuffer(1)
  scala> buf += 10
  res41: buf.type = ListBuffer(1, 10)
  scala> buf.toList
  res42: List[Int] = List(1, 10)
```

#### 문자열 빌더
배열 버퍼가 배열을 만들 때 유용하고, 리스트 버퍼가 리스트를 만들때 유용한 것처럼 문자열 빌더는 문자열을 만들 때 유용하다.
* 문자열 빌더는 기본 네임스페이스에 이미 들어가 있기 때문에 ``` new StringBuilder ```를 사용해 다음과 같이 빌더를 만들 수 있다.
```scala
scala> val buf = new StringBuilder
        buf: StringBuilder = StringBuilder()
        scala> buf += 'a'
        res43: buf.type = StringBuilder(a)
        scala> buf ++= "bcdef"
        res44: buf.type = StringBuilder(a, b, c, d, e, f)
        scala> buf.toString
        res45: String = abcdef
```

#### 연결 리스트
연결 리스트는 다음 노드를 가리키는 next 포인터로 서로 연결해둔 노드들로 이뤄진 변경 가능 시퀀스다.
* 대부분의 언어에서 빈 연결 리스트를 표현하기 위해 null을 사용한다
 * 하지만 스칼라에서는 사용 불가능하다. 빈 시퀀스일지라도 시퀀스의 모든 메소드를 지원해야 하기 때문이다
 * 특히 ```LinkedList.empty.isEmpty ``` 는 ```true```를 반환해야지 ```NullPointerException```을 던져서는 안된다.
* 빈 연결 리스트 대신 next 포인터가 자기 자신을 가리키는 특별한 방법으로 표시한다.

#### 이중 연결 리스트
DoubleLinkedList는 단일 연결 리스트와 비슷하지만 next 외에 현재 노드의 바로 앞 노드를 가리키는 변경 가능한 필드 prev를 제공한다.
* 원소삭제가 아주 빠르다.

#### 변경 가능한 리스트
MutableList는 단일 연결 리스트의 맨 마지막 빈 노드를 가리키는 포인터가 더 들어 있다. 
* 그로 인해 리스트 뒤에 덧붙이는 연산을 상수 시간에 할 수 있다.
* 마지막 노드를 찾기 위해 전체 노드를 다 방문할 필요가 없기 때문이다.

#### 큐
스칼라는 변경 불가능한 큐외에 변경 가능한 큐도 제공한다.
* 변경 불가능한 큐와 비슷하지만 enqueue 대신 +=나 ++=연산을 사용해 큐에 원소를 덧 붙인다.
* dequeue 메소드는 큐의 헤드 원소를 제거하고 그 원소를 반환한다.
```scala
scala> val queue = new scala.collection.mutable.Queue[String]
        queue: scala.collection.mutable.Queue[String] = Queue()
        scala> queue += "a"
        res46: queue.type = Queue(a)
        scala> queue ++= List("b", "c")
        res47: queue.type = Queue(a, b, c)
scala> queue
        res48: scala.collection.mutable.Queue[String] = Queue(a, b, c)
        scala> queue.dequeue
        res49: String = a
scala> queue
        res50: scala.collection.mutable.Queue[String] = Queue(b, c)
```

#### 배열 시퀀스
배열 시퀀스는 원소를 내부에서 Array[AnyRef]로 저장하는 구정된 크기의 변경 가능한 시퀀스다
* 배열과 같은 성능 특성이 필요한데, 원소의 타입도 모르고 실행 시점에 ClassManifest도 없는 상황에서 시퀀스의 제네릭한 인스턴스를 만들 필요가 있따면 보통 ArraySeq를 사용한다.

#### 스택
변경 가능 스택은 그 자리에서 변경한다는 점을 제외하면 변경 불가능한 버전과 똑같이 동작한다.
```scala
scala> val stack = new scala.collection.mutable.Stack[Int]
        stack: scala.collection.mutable.Stack[Int] = Stack()
        scala> stack.push(1)
        res51: stack.type = Stack(1)
scala> stack
        res52: scala.collection.mutable.Stack[Int] = Stack(1)
        scala> stack.push(2)
        res53: stack.type = Stack(2, 1)
scala> stack
        res54: scala.collection.mutable.Stack[Int] = Stack(2, 1)
        scala> stack.top
res55: Int = 2
scala> stack
        res56: scala.collection.mutable.Stack[Int] = Stack(2, 1)
        scala> stack.pop
res57: Int = 2
scala> stack
        res58: scala.collection.mutable.Stack[Int] = Stack(1)
```

#### 배열 스택
ArrayStack은 변경 가능 스택에 대한 대체 구현이다.
* ArrayStack은 필요에 따라 크기를 변화시키는 배열을 기반으로 한다.
* 배열 스택은 인덱스를 사용한 빠른 접근을 제공하며, 일반적인 스택보다 대부분의 연산에서 보통 아주 약간 더 효율적이다.

#### 해시 테이블
해시 테이블은 원소를 배열에 저장한다. 이때 각 원소의 해시 코드에 따라 그 위치를 결정한다.
* 해시 테이블에 있는 배열에 이미 같은 해시 코드를 갖는 원소가 없는 한, 해시 테이블에 원소를 추가하는데는 상수 시간만 걸린다.
* 원소들의 분포가 고르면 해시 테이블은 아주 빠르다.
* 스칼라의 변경 가능 맵과 변경 가능 집합 타입의 기본 구현은 해시 테이블을 기반으로 한다.

```scala
scala> val map = collection.mutable.HashMap.empty[Int,String]
        map: scala.collection.mutable.HashMap[Int,String] = Map()
        scala> map += (1 -> "make a web site")
        res59: map.type = Map((1,make a web site))
        scala> map += (3 -> "profit!")
        res60: map.type = Map((1,make a web site), (3,profit!))
        scala> map(1)
        res61: String = make a web site
        scala> map contains 2
        res62: Boolean = false
```
해시 테이블에 대한 이터레이션은 어떤 정해진 순서를 따르지 않는다.
* 이터레이션은 단순히 내부 배열을 있는 그대로 방문할 뿐이다.
* 이터레이션 순서를 보장해야 한다면 일반 해시 맵이나 집합 대신 연결 해시 맵이나 집합을 사용해야 한다.
* 연결 해시 맵이나 집합은 일반 해시 맵이나 집합과 같지만, 원소를 추가한 순서대로 각 원소 간의 연결 리스트를 유지한다.

#### 약한 해시맵
약한 해시 맵은 쓰레기 수집기가 맵 내부에 저장한 키를 따라 방문하지 않는 특별한 종류의 해시 맵이다.  
* 어떤 키와 그 키에 대응하는 값은 해당 키에 대한 다른 참조가 없다면 맵에서 사라진다.
* 약한 해시 맵은 비용이 많이 드는 함수의 결과를 저장해 뒀다가 같은 인자로 호출 시 저장했던 결과를 바로 사용하는 캐시 같은 작업에서 유용하다.
* 키나 함수 결과를 일반 해시 맵에 저장한다면 맵이 계속 자라고, 키는 결고 재활용 대상이 될수 없다.
* 약한 해시 맵을 사용하면 이런 문제를 피할 수 있다.
* 키 객체가 도달 불가능해지면 그 엔트리는 약한 해시 맵에서 제거된다.

#### 동시적 맵
동시적 맵은 여러 스레드에서 동시에 접근 가능하다. 일반적인 맵 연산과 더불어 다음과 같은 원자적 연산을 제공한다.
594p 참조

#### 변경 가능한 비트 집합
변경 가능한 비트 집합은 제자리에서 변경이 가능하다는 사실을 제외하면 변경 불가능한 집합과 같다.
* 변경 불가능한 집합에 원소를 넣거나 빼는 것보다 약간 더 효율적이다.
 * 바뀌지 않는 Long을 복사할 필요가 없기 때문이다.
```scala
scala> val bits = scala.collection.mutable.BitSet.empty
  bits: scala.collection.mutable.BitSet = BitSet()
  scala> bits += 1
  res63: bits.type = BitSet(1)
  scala> bits += 3
  res64: bits.type = BitSet(1, 3)
scala> bits
  res65: scala.collection.mutable.BitSet = BitSet(1, 3)
```

### 배열
스칼라 컬렉션에서 배열은 특별하다. 어떤 면에서 스칼라 배열은 자바 배열과 일대일로 대응한다.
* 스칼라 배열 Array[Int]는 자바 int[]로 표현한다. double, string 등 도 동일
* 동시에 스칼라 배열은 자바 쪽의 같은 배열에 비해 훨씬 많은 기능을 제공한다.
 1. 스칼라 배열은 제네릭 할 수 있다. 타입 파라미터나 추상타입 T를 가지고 Array[T]를 만들 수 있다.
 2. 스칼라 배열은 스칼라 시퀀스와 호환 가능하다. Array[T]를 Seq[T]가 필요한 곳에 넘길 수 있다.
```scala
scala> val a1 = Array(1, 2, 3)
        a1: Array[Int] = Array(1, 2, 3)
        scala> val a2 = a1 map (_ * 3)
        a2: Array[Int] = Array(3, 6, 9)
scala> val a3 = a2 filter (_ % 2 != 0) a3: Array[Int] = Array(3, 9)
        scala> a3.reverse
        res1: Array[Int] = Array(9, 3)
```
이런 다른점은 스칼라 2.8 이전과 이후가 다르다. 예전에는 스칼라 컴파일러가 조금 '마술처럼' 필요에 따라 배열을 Seq 객체로 포장하거나 벗겨내는 일을 했다. 이를 박싱, 언박싱 이라 부른다.  
이 과정은 매우 복잡했지만 2.8에서 개선을 많이 했다.
596p~600p 까지 참조

### 문자열
배열과 마찬가지로 문자열 자체가 시퀀스는 아니다. 하지만 이들도 시퀀스로 변환할 수 있고 모든 시퀀스 연산을 지원한다.
```scala
scala> val str = "hello"
  str: java.lang.String = hello
  scala> str.reverse
  res6: String = olleh
  scala> str.map(_.toUpper)
  res7: String = HELLO
  scala> str drop 3
  res8: String = lo
  scala> str slice (1, 4)
  res9: String = ell
  scala> val s: Seq[Char] = str
  s: Seq[Char] = WrappedString(h, e, l, l, o)
```
이런 연산은 두 가지 암시변환을 통해 지원한다.

### 성능 특성
602p 참조

### 동일성
컬렉션 라이브러리는 동일성과 해시에 대해 한결같은 접근 방법을 취한다. 
* 기본적으로 컬렉션을 집합, 맵, 시퀀스로 구분하는것이다.
* 다른 범주에 속하는 컬렉션은 언제나 같지 않다.
 * Set(1,2,3)은 List(1,2,3)과 같지 않다.
* 반대로 같은 범주에 속한 두 컬렉션이 포함하는 원소가 모두 같으면 두 컬렉션은 서로 같으며 그 역도 성립한다.
 * 다만 시퀀스의 경우는 원소도 같고 순서도 같아야 한다
 * List(1,2,3) === Vector(1,2,3,)이고 HashSet(1,2) == TreSet(2,1)이다.
동일성의 관점에서 볼 때 컬렉션이 변경 가능한지 여부는 중요하지 않다.
* 변경 가능 컬렉션의 경우 동일성은 비교가 진행된 시점에 컬렉션 안에 있는 원소에 따라 결정된다.
 * 변경 가능한 컬렉션은 원소를 추가하거나 삭제함에 따라, 각기 다른 시점에 각기 다른 컬렉션과 같을 수 있다는 뜻이다.
```scala
scala> import collection.mutable.{HashMap, ArrayBuffer}
  import collection.mutable.{HashMap, ArrayBuffer}
  scala> val buf = ArrayBuffer(1, 2, 3)
  buf: scala.collection.mutable.ArrayBuffer[Int] =
  ArrayBuffer(1, 2, 3)
  scala> val map = HashMap(buf -> 3)
  map: scala.collection.mutable.HashMap[scala.collection.
  mutable.ArrayBuffer[Int],Int] = Map((ArrayBuffer(1, 2, 3),3))
  scala> map(buf)
res13: Int = 3
  scala> buf(0) += 1
  scala> map(buf)
  java.util.NoSuchElementException: key not found:
    ArrayBuffer(2, 2, 3)
```
마지막 줄의 선택은 대부분 실페할 텐데, 이유는 배열xs의 해시 코드가 끝에서 두 번째 줄의 변경으로 인해 바뀔 수 있기 때문이다.

### 뷰
컬렉션에서는 새로운 컬렉션을 만들 수 있는 메소드가 꽤 많이 들어 있다.
 * map, filter, ++ 등이 있다. 이런 메소드를 변환기라 부른다.

변환기 구현은 엄격하거나 엄격하지 않은 2가지 방식이 있다.
* 엄격한 변환기는 새 컬렉션에 모든 원소를다 집어 넣는다.
* 엄격하지 않은 변환기는 결과 컬렉션에 대한 프록시만을 만들고 원소는 요청이 있을 때 만들어 낸다.
```scala
//엄격하지 않은 변환기 예
def lazyMap[T, U](coll: Iterable[T], f: T => U) =
    new Iterable[U] {
      def iterator = coll.iterator map f
    }
```

lazyMap이 주어진 컬렉션 coll의 모든 원소를 방문하지 않으면서 새 Iterable을 내놓는다는 점에 유의하자. 대신에 새 컬렉션 이터레이터의 원소에 필요 할 때마다 함수 f를 적용한다.

스칼라 컬렉션의 변환기는 Stream의 메소드들을 제외하고는 기본적으로 모두 엄격하다. Stream은 모든 메소드를 게으르게 구현한다.  
하지만 모든 컬렉션을 엄격하게 만들거나 반대로 되돌리는 체계적인 방법은 컬렉션 뷰를 바탕으로 한다.
* 뷰는 어떤 기반 컬렉션을 표현하면서, 모든 변환기를 게으르게 구현하는 특별한 종류의 컬렉션이다.
* 컬렉션에서 뷰를 만들려면 그 컬렉션에 대해 view 메소드를 호출하면 된다.
* xs가 컬렉션이라면, xs.view는 모든 변환기가 게으른 같은 컬렉션이다. 뷰에서 다시 엄격한 컬렉션으로 돌아오고 싶다면 force 메소드를 호출하면 된다.

예를 들어 Int의 벡터가 있는데 두 함수를 연속으로 map 하고 싶다면
```scala
scala> val v = Vector(1 to 10: _*)
  v: scala.collection.immutable.Vector[Int] =
    Vector(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
  scala> v map (_ + 1) map (_ * 2)
  res5: scala.collection.immutable.Vector[Int] =
    Vector(4, 6, 8, 10, 12, 14, 16, 18, 20, 22)
```
마지막 문장에서 v map(_ + 1)은 새로운 벡터를 만들고, 그 벡터는 다시 두 번째 맵인 map (_ * 2) 호출에 의해 세 번째 벡터로 변환된다.  
많은 경우 첫 번째  map 호출에서 중간 결과를 만드는 것은 낭비라 할 수 있다. 실전에서는 (_ + 1)과 (_ * 2)를 합성한 함수를 컬렉션에 한번만 map하는 편이 더 빠를것이다.  
하지만 두 함수의 데이터 구조를 변환하는 일이 각기 다른 프로그램 모듈에서 벌어지는 경우가 아주 흔하다. 벡터를 먼저 뷰로 바꾸고 모든 변환을 뷰에 적용한 다음, 마지막에 뷰를 벡터로 강제로 변환하는 것이다.
```scala
scala> (v.view map (_ + 1) map (_ * 2)).force
  res12: Seq[Int] = Vector(4, 6, 8, 10, 12, 14, 16, 18, 20, 22)
```
```scala
scala> val vv = v.view
  vv: scala.collection.SeqView[Int,Vector[Int]] =
    SeqView(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
```
v.view 호출은 SeqView, 즉 필요에 따라 계산하는 Seq를 반환한다. SeqView 타입에는 타입 파라미터가 둘 있다. 첫 번째 타입 파라미터 Int는 뷰의 원소 타입을 의미하고, 두 번째인 Vector[Int]는 뷰를 강제로 엄격한 컬렉션으로 만들 때 사용할 타입 생성자를 보여준다. 첫 map을 뷰에 적용하고 나면 다음과 같은 결과를 얻는다.
```scala
scala> vv map (_ + 1)
  res13: scala.collection.SeqView[Int,Seq[_]] = SeqViewM(...)
```
map의 결과는 SeqViewM(...)을 출력하는 값이다. 이 값은 근본적으로 벡터 v에 함수 ( _ +1 ) 을 가지고 map을 적용해야 한다는 사실을 감싸는 객체다. map을 적용하라고 요청받기 전까지는 실제로 적용하지 않는다. SeqView 뒤에 M은 뷰에 map 연산을 넣어 뒀음을 의미한다. S는 지연(slice), R은 지연(reverse)이다.
```scala
scala> res13 map (_ * 2)
  res14: scala.collection.SeqView[Int,Seq[_]] = SeqViewMM(...)
```
이렇게 두 맵 연산을 감싼 SeqView를 얻었다. 따라서 M이 2개 들어가는 SeqViewMM(...) 을 표시한다.마지막으로 최종 결과를 강제로 계산하면 다음과 같다.
```scala
scala> res14.force
  res15: Seq[Int] = Vector(4, 6, 8, 10, 12, 14, 16, 18, 20, 22)
```
force 연산을 실행 하면서 저장했떤 두 함수를 모두 적용하고, 새 벡터를 만든다. 이런 방식을 사용하기 때문에, 중간 데이터 구조가 필요 없다. 
특이점이 있다면 타입이 Vetor가 아니라 seq라는 것이다. 
첫 지연 map 호출이 끝나자 마자, 결과의 정적인 타입이 SeqView[Int, seq[]]였음을 알 수 있다. 모든 구체적인 클래스마다 뷰를 구현하면 코드의 양이 꽤 많기 때문에 스칼라 컬렉션 라이브러리는 보통 개별 구현이 아닌 일반적인 컬렉션 타입에 대한 뷰만을 제공한다.

뷰는 효율과 모듈화를 잘 조화시켜주는 강력한 도구다. 하지만 지연 계싼의 여러 양상에 복잡하게 얽히지 않기 위해서는 뷰를 두 가지 상황에서만 사용하도록 제한 할 필요가 있다. 즉 부수 효과가 없는 컬렉션 변환을 사용하는 완전히 함수적인 코드에서 뷰를 사용하거나, 모든 변경을 명시적으로 수행하는 변경 가능 컬렉션 에서만 뷰를 사용해야 한다.

### 이터레이터
이터레이터는 컬렉션이 아니다, 하지만 컬렉션의 원소에 하나씩 접근 할 수 있는 수단이다.
```scala
while (it.hasNext)
    println(it.next())
```
스칼라 이터레이터는 Traversable, Iterable, Seq에 있는 대부분의 메소드도 제공한다.
```scala
 for (elem <- it) println(elem)
```
이터레이터의 foreach와  컬렉션의 같은 메소드 사이에는 중요한 차이가 있다. 이터레이터의 경우 foreach를 수행하고 나면 이터레이터의 위치는 맨 마지막 원소 다음이다. 반면 컬렉션에 대해 foreach 롤 호출한다고 해도 컬렉션의 원소 개수는 그대로다. foreach 외에도 실행하면 맨 마지막으로 위치를 옮긴다는 특성은 변하지 않는다.연사은 613p참조

#### 버퍼 이터레이터
이터레이터의 일부를 '미리보기' 할 수 있으면 좋은 경우가 있다. 예를들어 문자열 중에 빈 문자열들을 제외한다고 가정을 하자.
```scala
// This won’t work
  def skipEmptyWordsNOT(it: Iterator[String]) {
    while (it.next().isEmpty) {}
}
```
코드를 자세히보면 첫번째 문자가 비어있는지 없는지 확인하지 않고 바로 지나쳐 버린다. 이런 경우 BufferedIterator 트레이트의 인스턴스인 버퍼가 있는 이터레이터를 사용하는 것이다. BufferedIterator는 Iterator의 서브트레이트다. BufferedIterator는 head라는 메소드를 더 제공한다. head를 호출하면 이터레이터의 첫 원소를 반환하지만, 위치는 변경하지 않는다.
```scala
def skipEmptyWords(it: BufferedIterator[String]) =
    while (it.head.isEmpty) { it.next() }
```
모든 이터레이터는 buffered 메소드를 호출해서 버퍼 이터레이터로 바꿀 수 있다.
```scala
scala> val it = Iterator(1, 2, 3, 4)
  it: Iterator[Int] = non-empty iterator
  scala> val bit = it.buffered
  bit: java.lang.Object with scala.collection.
    BufferedIterator[Int] = non-empty iterator
  scala> bit.head
res10: Int = 1
  scala> bit.next()
res11: Int = 1
  scala> bit.next()
res11: Int = 2
```

### 컬렉션 밑바닥부터 만들기
일반적인 컬렉션 선언
```scala
Traversable()
List()
List(1.0, 2.0)
Vector(1.0, 2.0)
Iterator(1, 2, 3)
Set(dog, cat, bird)
HashSet(dog, cat, bird)
Map('a' -> 7, 'b' -> 0)
```
```scala
List.apply(1.0, 2.0)
```
내부적으로는 각 객체의 apply를 호출한다. 이것은 실제로 클래스의 동반 객체의 apply메소드를 호출하는 것이다. 스칼라 라이브러리의 모든 컬렉션 클래스에는 이런 apply 메소드가 있는 동반 객체가 함께 있다. 컬렉션이 실제 List, Stream, Vector 등의 구체적인 클래스 이거나 Seq, Set, Traserable 등의 트레이트이거나 모두 이를 제공한다. 후자의 경우 apply를 호출하면 해당 트레이트에 대한 디폴트 구현을 만든다.
```scala
scala> List(1, 2, 3)
  res17: List[Int] = List(1, 2, 3)
  scala> Traversable(1, 2, 3)
  res18: Traversable[Int] = List(1, 2, 3)
  scala> mutable.Traversable(1, 2, 3)
  res19: scala.collection.mutable.Traversable[Int] =
    ArrayBuffer(1, 2, 3)
```
apply 외에 모든 컬렉션 동반 객체에는 empty도 들어 있다. 이 메소드는 빈 컬렉션을 반환한다. 예를들어 List() 대신 List.empty를 Map() 대신 Map.empty를 사용할 수 있다. Seq 트레이트의 자손도 역시 동반 객체를 통해 팩토리 연산을 제공한다. 620p 참조

### 자바와 스칼라 컬렉션 변환
스칼라와 마찬가지로 자바도 풍부한 컬렉션 라이브러리를 제공한다. 이 둘 사이에는 유사한 점이 많다. 두 라이브러리 모두 이터레이터, 이터러블, 집합, 맵, 시퀀스가 들어 있다. 중요한 차이라면 스칼라 라이브러리는 변하지 않는 컬렉션을 많이 강조하며, 한 컬렉션을 새로운 것으로 변환하는 많은 연산을 제공한다.
스칼라에서 자바, 자바에서 스칼라로 변환해야 되는 경우가 있다. 스칼라가 대부분의 컬렉션에 대한 암시 변환을 JavaConversions 객체에 제공하기 때문에 매위 쉽게 변환 가능하다.
```scala
Iterator ⇔ java.util.Iterator
Iterator ⇔ java.util.Enumeration
Iterable ⇔ java.lang.Iterable
Iterable ⇔ java.util.Collection
mutable.Buffer ⇔ java.util.List
mutable.Set ⇔ java.util.Set 
mutable.Map ⇔ java.util.Map
```
이런 변환을 사용하려면 
```scala
scala> import collection.JavaConversions._
  import collection.JavaConversions._
```
```scala
scala> import collection.mutable._
        import collection.mutable._
        scala> val jul: java.util.List[Int] = ArrayBuffer(1, 2, 3)
        jul: java.util.List[Int] = [1, 2, 3]
        scala> val buf: Seq[Int] = jul
        buf: scala.collection.mutable.Seq[Int] = ArrayBuffer(1, 2, 3)
        scala> val m: java.util.Map[String, Int] =
                  HashMap("abc" -> 1, "hello" -> 2)
        m: java.util.Map[String,Int] = {hello=2, abc=1}
```
내부적으로 이런 변환은 모든 연산을 하부의 컬렉션 객체에 전달하는 '래퍼'객체를 만든다. 따라서 컬렉션을 자바나 스칼라 사이에 복사하는 일은 없다. 재미있는 특징으로는 자바 타입을 스칼라 타입으로 변환한 다음 다시 그 스칼라 타입을 원래 자바 타입과 같은 타입으로 변환하는 왕복 변환을 진행한다면, 원래 시작했던 원래의 컬렉션을 그대로 얻을 수 있다는 사실이다.

### 스칼라 2.7 코드를 2.8 이후로 마이그레이션 하기
스칼라 2.7에서 작성한 기존 코드를 새로운 컬렉션으로 변환하는 것은 거의 자동으로 가능하다.

2.7에서는 사용 가능했지만 2.8에서 사용 금지된 기능을 사용 할 경우 마이그레이션 경고를 띄워준다.