#for 표현식 다시보기

* for 을 이용하면 map, flatMap, filter 를 쉽게 구현
* for문 형식 (seq : generator, definition, filter의 나열)

```
for ( seq ) yield expr

for (p <- persons; n = p.name; if (n startsWith "To")) yield n
```

* generator의 형식(expr은 보통 리스트를 리턴한다. pat은 패턴으로 리스트에 하나씩 대응된다.) : pat <- expr
* definition의 형식 (패턴 pat에 expr의 값이 바인드된다.) : pat = expr
* filter의 형식 (expr은 Boolean타입의 표현식으로 expr이 false인 모든 아이템은 버린다.) : if expr



# for 표현식의 변환

* for문은 higher-order 함수인 map, flatmap, withFilter로 변환할 수 있다.

```
// 제너레이터가 하나밖에 없는 for 표현식의 변환  
for ( x <- expr1) yield expr2
expr1.map(x => expr2)

// 제너레이터가 시작하고 필터가 하나 있는 for 표현식의 변환 
for (x <- expr1 if expr2) yield expr3
for (x <- expr1 withFilter (x => expr2)) yield expr3
expr1 withFilter (x => expr2) map (x => expr3)

// 제너레이터 2개로 시작하는 for 표현식의 변환 
for ( x <- expr1; y <- expr2; seq) yield expr3
expr1.flatMap(x => for (y <- expr2; seq) yield expr3)

// 제너레이터에 있는 패턴의 변환
for ((x1, ..., xn) <- expr1) yield expr2
expr1.map { case (x1, ..., xn) => expr2 }

for (pat <- expr1) yield expr2)
expr1 withFilter {
    case pat => true
    case _ => false
} map {
    case pat => expr2
}

// 정의 변환 
for (x <- expr1; y = expr2; seq) yield expr3
for ((x, y) <- for (x <- expr1) yield (x, expr2); seq) yield expr3

// for 루프 변환 
for (x <- expr1) body
expr1 foreach (x => body)

for (x <- expr1; if expr2; y <- expr3) body
expr1 eithFilter (x => expr2) foreach (x => expr3 foreach (y => body))


```


# 결론
* for 는 다양한 컬렉션에도 적용할 수 있는데 이는 for 가 map, flatMap, withFilter 이 3개의 함수를 기반으로 만들어졌기 때문이다. 따라서 커스텀 타입에도 이 3개의 함수를 만들면 for 를 사용할 수 있다.


```scala 
case class Book(title: String, authors: List[String])  

for {  
  b <- books
  a <- b.authros
  if a startWith "Bird")
} yield b.title

for {  
  b <- books
  if b.title indexOf "Programming" >= 0
} yield b.title

for {  
  b1 <- books
  b2 <- books
  if b1 != b2
  a1 <- b1.authors
  a2 <- b2.authors
  if a1 == a2
} yield a1

for {  
  b1 <- books
  b2 <- books
  if b1.title < b2.title
  a1 <- b1.authors
  a2 <- b2.authors
  if a1 == a2
} yield a1

for (b <- books; a <- b.authros if a startsWith "Bird") yield b.title  

b.flatMap(b => b.authors.withFilter(a => a.startsWith "Bird").map(x => x.title)  

```