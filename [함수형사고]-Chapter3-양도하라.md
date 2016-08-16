이 장에서는 함수형 언어를 사용하는 개발자가 언어나 런타임에 제어를 양도하는 다섯가지 방식을 살펴본다.

## 3.1 반복 처리에서 고계함수로
고계함수 내에서 어떤 연산을 할 것인지를 표현 하기만 하면, 언어가 그것을 능률적으로 처리한다.
## 3.2 클로저

모든 함수형 언어는 클로저를 포함한다.  
클로저란 그 내부에서 참조되는 모든 인수에 대한 묵시적 바인딩을 지닌 함수를 지칭한다.  

예제3-1. 그루비에서의 간단한 클로저 바인딩
```closure
class Employee {
  def name, salary
}

def paidMore(amount) {
   return {Employee e -> e.salary > amount}
}

isHighPaid = paidMore(100000)
```

두개의 필드가 있는 Employee 클래스가 정의된다. 그리고 amount 매개변수를 받는 paidMore 함수가 정의된다. 이 함수의 리턴 값은 클로저라는 코드 블록이다. 이 코드 블록에 1000000을 매개변수로 주고 isHighPaid란 인수에 할당한다. 이렇게 하면 1000000의 값은 이 코드 블록에 영원히 바인딩된다.

예제3-2 클로저 블록의 실행
```closure
def Smithers = new Employee(name:"Fred", salary:120000)

def Homer = new Employee(name:"Homer", salary:80000)

println isHighPaid(Smithers)

println isHighPaid(Homer)
```
클로저가 생성될때에, 이 코드 블록의 스코프에 포함된 인수들을 둘러싼 상자가 같이 만들어진다. 그래서 이름도 클로저이다.

예제3-3 또 다른 클로저 바인딩
```closure
isHighPaid = paidMore(200000)

println isHighPaid(Smithers)

println isHighPaid(Homer)

def Burns= new Employee(name:"Monty", salary:100000)

println isHighPaid(Burns)
```

다른 값을 바인딩해서 paidMore클로저를 하나 더 만들수 있다.  
클로저는 함수형 언어나 프레임워크에서 코드 블록을 다양한 상황에서 실행하게 해주는 메커니즘으로 많이 쓰인다.  

예제3-4 그루비에서 클로저의 작동 원리
```closure
def Closure makeCounter() {
  def local_variable = 0
  return { return local_variable + =1} //이 함수의 리턴값은 값이 아니라 코드블록이다.
}

c1=makeCounter() //c1은 이 코드블로긔 인스턴스를 가리킨다.
c1() //내부 인수가 증가한다.
c1()
c1()

c2 =makeCounter() //새로운 인스턴스를 가리킨ㄴ다.

println "c1=${c1()},  c2=${c2()}"
//c1 =4, c2=1  //각각의 인스턴스는 local_variabl에 다른 내부 상태를 지니고 있다.
```

예제 3-5 자바로 구현한 makeCounter()
```closure
class Counter {
  public int varField;

  Counter(int var){
      varField = var;
  }

  public static Counter makeCounter() {
     return new Counter(0);
  }

  public int excute() {
    return ++varField;
  }
}
```
개발자가 직접 내부 상태를 관리 해야한다. 런타임에 내부 상태의 관리를 맡겨버린다. 직접 필드를 생성하고 그 상태를 관리하기보다는 언어나 프레임워크가 보이지 않게 그 상태를 관리할 수 있도록 놔두라.  
  
클로저는 지연 실행의 좋은 예이다.  클로저 블록에 코드를 바인딩함으로써 그 블록의 실행을 나중으로 연기할수 있다.   
명령형 언어는 상태로 프로그래밍 모델은 만든다. 그 좋은 예가 매개변수를 주고 받는것.     
클로저는 코드와 문맥을 한 구조로 캡슐화해서 행위의 모델을 만들 수 있게 해준다.

//////////////////////////////////////////////////////////////  
## 3.3 커링과 부분 적용

여러 종류의 언어에서 볼수 있고 특히 모든 함수형 언어에 포함되어있다.

커링이나 부분 적용은 함수나 메서드의 인수의 개수를 조작할 수 있게 해준다. 주로 인수 일부에 기본값을 주는 방법을 사용한다. 이를 인수 고정이라 한다.


3.3.1 정의와 차이점

몇몇 인수를 이미 주어진 값으로 고정한 함수를 만드는데 사용된다.

커링: 다인수 함수를 일인수 함수들의 체인으로 바꿔주는 방법. 이것은 그변형 과정이지 변형된 함수를 실행하는것을 지칭하는것은 아니다. 함수의 호출자가 몇 개의 인수를 고정할지를 결정하며 적은 수의 인수를 가지는 함수를 유도해낸다.


부분적용: 주어진 다인수 함수를 생략될 인수의 값을 미리 정해서 더 적은 수의 인수를 받는 하나의 함수로 변형하는 방법니다. 몇몇 인수에 값을 미리 적용하고 나머지 인수만 받는 함수를 리턴한다.


커링이나 부분 적용 모두 몇몇 인수의 값만 주면 인수가 몇 개 빠져도 호출할 수 있는 함수를 리턴해준다. 커링은 체인의 다음 함수를 리턴하는 반면, 부분 적용은 주어진 값을 인수에 바인딩시켜서 인수가 더 적은 하나의 함수를 만들어준다.


그루비

그루비는 커링은 Closure클래스의 curry()함수를 사용하여 구현한다.

예제3-6 그루비에서의 커링

def product = {x,y -> x*y}

def quadrate = product.curry(4) //매개변수 하나를 고정하고 일인수 함수를 리턴

def octate = product.curry(8)


println "4x4: ${quadrate.call(4)}" //그루비에서는 호출을 간편하게 해주는 문법적 설탕이 있다.

println "8x5: ${octate .call(5)}"


product는 매개변수를 두개 받는 코드 블록으로 정의된다. 그루비에 내장된 curry()메서드를 사용하며 두개의 코드블록(quadrate, octate)을 만든다.

이름과 달리 curry()는 밑에 깔린 클로저 블록을 조작하는 부분적용으로 구현이 되어있다.


클로저

클로저에는(partial f a1 a2 ... ) 함수가 있다. 이 함수는 함수 f와 필요한 인수보다 적은 수의 인수를 받아서 부분적용 함수를 리턴한다.

예제 3-9 클로저의 부분 적용

(def subtract-from-hundred(partial -100))

(subtract-from-hundred 10) ;(- 100 10)과 동일

;90

(subtract-from-hundred 10 20) ;(-100 10 20)과 동일

;70
100에서 빼는 함수를 부분 적용 연산자로 적용 100을 인수로 부분 적용한다.


스칼라

스칼라는 제약이 있는 함수를 정의할 수 있는 트레이트와 함게 커링과 부분 적용을 모두 지원한다.


[커링]







## 3.4 스트림과 작업 재정렬
명령형에서 함수형 스타일로 바꾸면 얻는 것 중의 하나가 런타임이 효율적인 결정을 할 수 있게 된다는 점이다.   
```java
public String cleanNames(List<String> names) {
if (names == null) return "";
return names
.stream()    
.map(e->capitalize(e))
.filter(n-> n.length()>1)
.collect(Collectors.joining(","));
}
```
여기서는 map()작업이 filter()보다 먼저 실행된다. 명령형 사고로는 당연히 필터 작업이 맵 작업보다 먼저 와야한다.

그래야 맵 작업의 양이 줄어든다. 하지만 함수형 언어에는 Stream이란 추상 개념이 정의되어 있다. Stream은 여러모로 컬렉션과 흡사하지만 바탕 값이 없다. 하지만 원천에서 목적지까지 값들이 흐르게끔 한다. 

원천은 names컬렉션이고 목적지는 collect()함수이다. 이 두 작업 사이에서 map()과 filter()는 게으른 함수이다. 이들은 실행을 가능하면 미룬다. 이들은 목적지에서 요구하지 않으면 결과를 내려고 시도하지도 않는다.  

런타임은 필터를 맵 작업전에 실행하여 게으른 작업을 효율적으로 재정렬할 수도 있다.   
런타임에 최적화를 맡기는 것이 양도의 중요한 예이다. 