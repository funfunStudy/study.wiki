XML 다루기

### 반 구조화 데이터
* XML은 반 구조화 데이터(semi-structured data)의 한 형태다. XML은 데이터를 트리 구주로 조직화해뒀기 때문에, 일반적인 문자열보다는 더 구조화 되어 있다.
* 일반적인 XML은 태그사이에 임의의 텍스트가 들어갈 수 있고, 타입 시스템도 없기 때문에, 프로그래밍 언어의 객체보다는 덜 구조화 되어 있다.
* 반 구조화 데이터는 파일에 프로그램 데이터를 저장하거나, 네트워크를 통해 데이터를 보내기 위해 직렬화할 경우 아주 유용하다.
* 구조화 데이터를 바이트 수준으로 변환하는 대신, 반 구조화 데이터를 만들거나 반구조화 데이터에서 구조화 데이터를 만들 수 있다.
* 많은 반 구조화 데이터가 있지만, 인터넷에서 가장 널리 사용중인 것은 XML?? 이다(스칼라가 만들어 졌을 당시에는 XML이 대세 현재는 Json)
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

시작 태그에는 애트리뷰트(attribute)가 있을 수 있다. 애트리뷰트는 이름-값 쌍이다. 읾과 값 사이에는 등호를 적는다. 이름자체는 구조가 없는 일반적인 텍스트이고, 값은 큰 따옴표("")나 작은 따옴표('')로 둘러싸야 한다.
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
중괄호 안의 코드를 계산한 결과과 XML노드나 XML 노드의 시퀀스이면, 그 노드를 그대로 삽입한다. 아무것도 없음은 xml.NodeSeq.Empty를 사용한다.

중괄호 이스케이프 안의 식 결과가 XML노드가 아닐 수도 있다. 내부 식은 계산 결과 어떤 스칼라 값이든 될 수 있다. 그런 경우, 결과를 문자열로 변환해 텍스트 노드에 담아서 추가한다.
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
사용자가 추가한 문자열 안에 XML 태그 </a> 와 <a>가 들어 있었다. 이런 동작은 프로그램을 맨 처음 작성한 사람을 놀라게 할 것이다. 의도한<a> 엘리먼트 내부 영역을 벗어난 위치의 XML 트리에 사용자가 영향을 끼칠 수 있기 때문이다. 이런 종류의 문제를 막기 위해서는 항상 문자열을 사용하지 않고, XML 리터럴을 사용해 XML을 만들어야 한다.

### 직렬화
```scala
abstract class CCTherm {
val description: String
val yearMade: Int
val dateObtained: String
val bookPrice: Int // in US cents
val purchasePrice: Int // in US cents
val condition: Int // 1 to 10
override def toString = description
}
```
이 클래스를 XML로 바꾸려면
```scala
abstract class CCTherm {
...
def toXML =
<cctherm>
<description>{description}</description>
<yearMade>{yearMade}</yearMade>
<dateObtained>{dateObtained}</dateObtained>
<bookPrice>{bookPrice}</bookPrice>
<purchasePrice>{purchasePrice}</purchasePrice>
<condition>{condition}</condition>
</cctherm>
}
```
사용 결과
```scala
scala> val therm = new CCTherm {
val description = "hot dog #5"
val yearMade = 1952
val dateObtained = "March 14, 2006"
val bookPrice = 2199
val purchasePrice = 500
val condition = 9
}
therm: CCTherm = hot dog #5
scala> therm.toXML
res6: scala.xml.Elem =
<cctherm>
<description>hot dog #5</description>
<yearMade>1952</yearMade>
<dateObtained>March 14, 2006</dateObtained>
<bookPrice>2199</bookPrice>
<purchasePrice>500</purchasePrice>
<condition>9</condition>
</cctherm>
```

### XML 분석
XML 클래스가 제공하는 메소드 중에, 특별히 알아둬야 할 메소드가 세 가지 있다. 이들을 사용하면 스칼라가 XML을 내부적으로 어떻게 표현하는가에 대해 그렇게 많이 고민하지 않고도 XML을 분석할 수 있다. 이런 메소드는 XML 처리를 위한 XPath 언어를 기반으로 한다.

#### 텍스트 추출
XML 노드의 text메소드를 호출하면 그 노드 안의 모든 텍스를 가져올 수 있다. 이때 엘리먼트 태그는 제외하고 가져온다.
```scala
scala> <a>Sounds <tag/> good</a>.text
res8: String = Sounds good
```

인코딩한 문자들은 자동으로 디코딩해 가져온다.
```scala
scala> <a> input ---&gt; output </a>.text
res9: String = input ---> output
```

#### 하위 엘리먼트 추출
태그이름으로 하위 엘리먼트를 검색하고 싶다면, \에 태그 이름을 넘기기만 하면 된다.
```scala
scala> <a><b><c>hello</c></b></a> \ "b"
res10: scala.xml.NodeSeq = <b><c>hello</c></b>
```

\ 연산자 대신 \\\\ 연산자를 사용하면 '깊은 검색'을 통해 하위의 하위 엘리먼트 등도 가져올 수 있다.
```scala
scala> <a><b><c>hello</c></b></a> \ "c"
res11: scala.xml.NodeSeq =
scala> <a><b><c>hello</c></b></a> \\ "c"
res12: scala.xml.NodeSeq = <c>hello</c>
scala> <a><b><c>hello</c></b></a> \ "a"
res13: scala.xml.NodeSeq =
scala> <a><b><c>hello</c></b></a> \\ "a"
res14: scala.xml.NodeSeq = <a><b><c>hello</c></b></a>
```

#### 애트리뷰트 추출
태그의 애트리뷰트를 \ 메소드를 사용해 가져올 수 있다. 다만, 애트리뷰트 이름 앞에 @ 를 붙여야 한다.
```scala
scala> val joe = <employee
name="Joe"
rank="code monkey"
serial="123"/>
joe: scala.xml.Elem = <employee rank="code monkey" name="Joe"
serial="123"></employee>
scala> joe \ "@name"
res15: scala.xml.NodeSeq = Joe
scala> joe \ "@serial"
res16: scala.xml.NodeSeq = 123
```

### 역 직렬화
앞에서 설명한 XML 분석 메소드를 가지고, 이제 직렬화기의 반대쪽 짝인 XML을 내부 데이터 구조로 변환하는 파서를 작성 할 수 있다.
```scala
def fromXML(node: scala.xml.Node): CCTherm =
new CCTherm {
val description = (node \ "description").text
val yearMade = (node \ "yearMade").text.toInt
val dateObtained = (node \ "dateObtained").text
val bookPrice = (node \ "bookPrice").text.toInt
val purchasePrice = (node \ "purchasePrice").text.toInt
val condition = (node \ "condition").text.toInt
}
```
이 코드는 입력XML 노드를 검색해서 node 란 이름 붙이고, 그 안에서 CCTherm을 정의하기 위해 필요한 여섯 가지 부분을 찾는다. 텍스트 데이터는 .text를 사용해 추출해서 그대로 넣는다.

```scala
scala> val node = therm.toXML
node: scala.xml.Elem =
<cctherm>
<description>hot dog #5</description>
<yearMade>1952</yearMade>
<dateObtained>March 14, 2006</dateObtained>
<bookPrice>2199</bookPrice>
<purchasePrice>500</purchasePrice>
<condition>9</condition>
</cctherm>
scala> fromXML(node)
res15: CCTherm = hot dog #5
```

### 저장하기와 불러오기
XML을 바이트파일로 저장하려면 save 메소드를 사용하면 된다. 불러올 때는 load 메소드를 사용.

```
scala.xml.XML.save("therm1.xml", node)

<?xml version='1.0' encoding='UTF-8'?>
<cctherm>
<description>hot dog #5</description>
<yearMade>1952</yearMade>
<dateObtained>March 14, 2006</dateObtained>
<bookPrice>2199</bookPrice>
<purchasePrice>500</purchasePrice>
<condition>9</condition>
</cctherm>

scala> val loadnode = xml.XML.loadFile("therm1.xml")
loadnode: scala.xml.Elem =
<cctherm>
<description>hot dog #5</description>
<yearMade>1952</yearMade>
<dateObtained>March 14, 2006</dateObtained>
<bookPrice>2199</bookPrice>
<purchasePrice>500</purchasePrice>
<condition>9</condition>
</cctherm>
scala> fromXML(loadnode)
res14: CCTherm = hot dog #5
```

### XML 에 대해 패턴 매치하기
XML 패턴은 XML 리터럴과 비슷하다. 차이는 {} 이스케이프 안에 식이 아니고 패턴이 들어간다는 점뿐이다. {} 내부에는 스칼라에서 사용 가능한 모든 패턴 언어를 넣을 수 있다 따라서 새 변수를 바인딩하거나, 타입을 검사하거나, _나 _* 패턴을 사용해 내용의 일부를 무시할 수 있다.
```scala
def proc(node: scala.xml.Node): String =
node match {
case <a>{contents}</a> => "It's an a: "+ contents
case <b>{contents}</b> => "It's a b: "+ contents
case _ => "It's something else."
}

scala> proc(<a>apple</a>)
res16: String = It's an a: apple
scala> proc(<b>banana</b>)
res17: String = It's a b: banana
scala> proc(<c>cherry</c>)
res18: String = It's something else.
```

```scala
scala> proc(<a>a <em>red</em> apple</a>)
res19: String = It's something else.
scala> proc(<a/>)
res20: String = It's something else.
```
이와 같은 경우에는 실패하게 된다. 이점을 극복하려면
```scala
def proc(node: scala.xml.Node): String =
node match {
case <a>{contents @ _*}</a> => "It's an a: "+ contents
case <b>{contents @ _*}</b> => "It's a b: "+ contents
case _ => "It's something else."
}
```
15.2절에서 다뤘던 것 같이 _* 의 결과를 contents 변수에 @ 패턴을 사용해 바운드 했다는 사실을 기억하라.
```scala
scala> proc(<a>a <em>red</em> apple</a>)
res21: String = It's an a: ArrayBuffer(a ,
<em>red</em>, apple)
scala> proc(<a/>)
res22: String = It's an a: Array()
```

### 결론
28장에서는 XML로 할수 있는 일 중 극히 일부만을 살펴봤다. 이 밖에도 배울 만한 확장, 라이브럴, 도구가 많다, 그중 일부는 스칼라를 위한 것이고, 일부는 자바를 위한 것이지만 스칼라에서도 쓸 수 있다. 몇몇은 언어 중립적인 것도 있다. 28장을 마무리하면서, 어떻게 데이터 교환을 위해 반 구조화 데이터를 사용하는가와 그런 반 구조화 데이터에 스칼라의  XML 지원을 사용해 어떻게 접근할 수 있는가를 기억하고 넘어가야 한다.