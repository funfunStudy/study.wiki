XML 다루기

### 반 구조화 데이터
* XML은 반 구조화 데이터(semi-structured data)의 한 형태다. XML은 데이터를 트리 구주로 조직화해뒀기 때문에, 일반적인 문자열보다는 더 구조화 되어 있다.
* 일반적인 XML은 태그사이에 임의의 텍스트가 들어갈 수 있고, 타입 시스템도 없기 때문에, 프로그래밍 언어의 객체보다는 덜 구조화 되어 있다.
* 반 구조화 데이터는 파일에 프로그램 데이터를 저장하거나, 네트워크를 통해 데이터를 보내기 위해 직렬화할 경우 아주 유용하다.
* 구조화 데이터를 바이트 수준으로 변환하는 대신, 반 구조화 데이터를 만들거나 반구조화 데이터에서 구조화 데이터를 만들 수 있다.
* 많은 반 구조화 데이터가 있지만, 인터넷에서 가장 널리 사용중인 것은 XML?? 이다
 * 스칼라는 XML 처리를 특별히 지원

### XML 개요
XML은 두가지 기본 요소로 되어 있다. (태그, 텍스트)
* 태그는 <pod> 와 같이 쓰며, 여는 부둥호, 알파벳 또는 숫자로 이러진 라벨, 그리고 다시 닫는 부등호로 이뤄진다.
* 여는 태그와 닫는 태그가 있어야 한다.
 * 같이 있을 수도 있다.(</pod>)
* 여는 태그와 닫는 태그는 마치 괄호처럼 서로 짝이 맞아야 한다
* 여는 태그와 닫는 태그는 엇 갈릴 수 없다.
```scala
//불법 태그
One <pod>, two <pod> zoo
<pod>Three <peas> in the </pod></peas>
```
```scala
//올바른 태그
One <pod>, two </pod> zoo
<pod>Three <peas></peas> in the </pod>
```
태그가 이와 같이 매치돼야 하므로 XML은 내표 관계에 있는 원소들로 구조화 된다.
* 각 시작과 끝 태그는 엘리먼트(element)를 이루며, 각 엘리먼트는 다른 엘리먼트에 포함될 수 있다. 
* 빈 엘리먼트는 <peace/>  로 짧게 쓸 수 있다.

시작 태그에는 애트리뷰트(attrivute)가 있을 수 있다. 애트리뷰트는 이름-값 쌍이다. 읾과 값 사이에는 등호를 적는다. 이름자체는 구조가 없는 일반적인 텍스트이고, 값은 큰 따옴표("")나 작은 따옴표('')로 둘러싸야 한다.
```scala
<pood peas="3" strings="true"/>
```

### XML 리터럴
스칼라에서 올바른 식이 들어갈 수 있는 곳이라면 XML 리터럴을 넣을 수 있다. 시작태그를 입력하고 XML을 입력하면 닫는 태그를 만날 때 까지 XML 내용을 읽을 것이다.

```
scala> <a>
         This is some XML.
         Here is a tag: <atag/>
       </a>
res0 : scala.xml.ELEM = 
<a>
         This is some XML.
         Here is a tag: <atag></atag>
       </a>
```
이 식의 결과는 Elem 타입이다. 이는 라벨('a')과 자식('This ...')이 있는 XML 엘리먼트다.

XML 클래스에는 다음과 같은 것이 있다.
* NODE 클래스는 모든 XML 노드의 추상 슈퍼 클래스다.
* Text는 텍스트만 포함하는 노드다. 예를 들어 <a>stuff</a>에서 stuff 부분이 바로 Text 클래스다.
* NodeSeq는 노드의 시퀀스를 갖는다. 얼핏 생각하기에 개별 노드를 처리해야 할 것 같은 XML 라이브러리의 여러 부분에서 실제로는 NodeSeq를 처리한다. 하지만 Node가 NodeSeq를 확장하기 때문에 여전히 개별 노드에 대해 같은 메소드를 사용할 수 있다.

리터럴 중간에 중괄호로 이스케이프한 스칼라 코드를 넣으면 스칼라 식을 계산할 수 있다.
```
scala> <a> {"hello"+", world"} </a>
res1: scala.xml.Elem = <a> hello, world </a>
```
중괄호 안에는 임의의 스칼라 문장을 넣을 수 있다. 심지어 추가 XML 리터럴도 넣을 수 있다. 따라서 수준이 깊어지면서 코드가 XML과 일반 스칼라 코드를 넘나들 수 있다.
```scala
scala> val yearMade = 1955
yearMade: Int = 1955
scala> <a> { if (yearMade < 2000) <old>{yearMade}</old>
else xml.NodeSeq.Empty }
</a>
res2: scala.xml.Elem =
<a> <old>1955</
```
중괄호 안의 코드를 계산한 결과과 XML노드나 XML 노드의 시퀀스이면, 그 노드를 그대로 삽입한다. 아무것도 없음은 xml.NodeSeq,Empty를 사용한다.

중괄호 이스케이프 안의 식 결과가 XML노드가 아닐 수도 있다. 내부 식은 계싼 결과 어떤 스칼라 값이든 될 수 있다. 그런 경우, 결과를 문자열로 변환해 텍스트 노드에 담아서 추가한다.
```scala
scala> <a> {3 + 4} </a>
res3: scala.xml.Elem = <a> 7 </a>
```

<, >, & 문자는 이스케이프한다. 노드를 다시 출력해보면 알 수 있다.
```scala
scala> <a> {"</a>potential security hole<a>"} </a>
res4: scala.xml.Elem = <a> &lt;/a&gt;potential security
hole&lt;a&gt; </a>
```

반면, 저 수준 문자열 연산을 사용해 XML을 만들면 문제가 발생한다.
```scala
scala> "<a>" + "</a>potential security hole<a>" + "</a>"
res5: java.lang.String = <a></a>potential security
hole<a></a>
```
사용자가 추가한 문자열 안에 XML 태그 </a> 와 <a>가 들어 있었다. 이런 동작은 프로그램을 맨 청므 작성한 사람을 놀라게 할 것이다. 의도한<a> 엘리먼트 내부 영역을 벗어난 위치의 XML 트리에 사용자가 영향을 끼칠 수 있기 때문이다. 이런 종류의 문제를 막기 위해서는 항상 문자열을 사용하지 않고, XML 리터럴을 사용해 XML을 만들어야 한다.

### 직렬화