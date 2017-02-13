# Garbage collection에 대해 알아본다.

- http://www.slideshare.net/novathinker/3-garbage-collection
- GC Algorithm
- Hotspot JVM GC
- IBM JVM GC(?)

## GC Algorithm

<br>

### 메모리 관리

프로그래머가 메모리 관리하는 경우

`(물리적인 메모리 -> 프로그램 메모리) -> 메모리 할당 -> 메모리 해제`

프로그램이 자동으로 관리하는 경우(Garbage collector)

`메모리 할당 -> 쓸모 없어진 혹은 사용하지 않는 객체의 메모리 해제`

### JVM

```php
Heap storage for objects is reclaimed by an automatic storage management system(typically a garbage collector);
objects are never explicitly deallocated.

JVM 은 `가비지 컬렉터` 같은 자동화 시스템으로 객체가 저장되는 heap 메모리의 여유공간을 확보한다.
객체의 메모리 해제는 `절대` 직접 할 수 없다.
```

- 대상(Garbage) : Heap과 Method Area에서 사용되지 않는 Object

### 알고리즘
- 어떤 알고리즘이 있는가 : 책에서는 기본적인 6개 알고리즘을 소개하고 있다.

<br>

## Hotspot JVM GC
- 어떤 알고리즘을 사용하는가

<br>

## IBM JVM GC
- 특이한 기술 / 구현?

<br>



