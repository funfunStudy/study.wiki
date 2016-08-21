# 2장. 제어문과 함수형 변환 (작성중)

## 논리에 따라 흐름 제어하기
* 데이터의 흐름을 제어하기 위해서는 논리연산이 필요하다.
* Boolean 데이터 타입인 `true`와 `false` 값의 클래스를 확인해 보면,
* 단지 자바의 java.lang.Boolean이라는 것을 알게 된다.

```clojure
(class true)
;=> java.lang.Boolean
```

* 함수의 결과가 Boolean 값인지 확인하는 함수는 `true?`, `false?`이다.
* 클로저에서는 함수 이름 맨 끝에 물음표를 붙이면 결과가 Boolean값이라는 걸 관례로 표시한다.

```clojure
(true? true)
;=> true

(true? false)
;=> false

(false? false)
;=> true

(false? true)
;=> false
```

* 값이 없음을 검사하는 경우 `nil?`을 사용한다.

```clojure
(nil? nil)
;=> true

(nil? 1)
;=> false
```

* 부정(`negation`)은 `ㅜnot`을 사용한다.
* `nil`과 `false`만 논리적 거짓이고, 나머지는 모두 논리적 참이다.

```clojure
(not true)
;=> false

(not false)
;=> true

(not nil)
;=> true

(not "hi")
;=> false
```

* 비교는 등호 기호(`=`)를 사용한다.
* `=`함수는 자바의 equals 메서드와 같다.

```clojure
(= :drinkme :drinkme)
;=> true

(= :drinkme 4)
;=> false

(= `(:drinkme :bottle) [:drinkme :bottle])
;=> true

;; (not (= x y))의 단축형은 not=
(not= :drinkme :4)
;=> true
```

* 기본적인 논리 검사 정리
  * `true?`는 `true`값인지 검사한다.
  * `false?`는 `false`값인지 검사한다.
  * `nil`은 논리적 거짓으로 취급된다.
  * `nil?`은 값이 없음을 검사한다.
  * `not`은 값의 부정을 반환한다.
  * `=`은 동등임을 검사한다.
  * `not=`은 동등이 아님을 검사한다.

### - 컬렉션에 사용하는 논리 검사

### - 흐름 제어 이용하기

## 함수를 만드는 함수

## 구조분해(`destructuring`)

## 지연(`laziness`)의 힘

## 재귀

## 함수형 프로그래밍에서의 데이터 변환

### - 궁극의 map

### - 궁극의 reduce

### - 다른 유용한 데이터 처리 함수들
