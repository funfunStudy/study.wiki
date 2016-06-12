# 우명인 3번째 리뷰

### Scala Lazy Evalution
```scala
scala> object Demo {
           lazy val x = { println("initializing x"); "done" }
}
  defined module Demo
  scala> Demo
  res5: Demo.type = Demo$@11dda2d
  scala> Demo.x
  initializing x
  res6: java.lang.String = done
```
lazy는 두번 계산하지 않는다. 실제로 재 호출 된다면 이전에 저장 했던 값을 재 사용한다.

```scala
scala> val x = { println("x"); 15 }
x
x: Int = 15

scala> lazy val y = { println("y"); 13 }
y: Int = <lazy>

scala> x
res2: Int = 15

scala> y
y
res3: Int = 13

scala> y
res4: Int = 13
```