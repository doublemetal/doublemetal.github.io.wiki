# Garbage collection에 대해 알아본다.

- http://www.slideshare.net/novathinker/3-garbage-collection
- GC Algorithm

<br>

## GC Algorithm

<br>

### 메모리 관리

프로그래머가 메모리 관리하는 경우

`(물리적인 메모리 -> 프로그램 메모리) -> 메모리 할당 -> 메모리 해제`

프로그램이 자동으로 관리하는 경우(Garbage collector)

`메모리 할당 -> 쓸모 없어진 혹은 사용하지 않는 객체의 메모리 해제`

<br>

### JVM

```php
Heap storage for objects is reclaimed 
by an automatic storage management system(typically a garbage collector);
objects are never explicitly deallocated.

JVM 은 `가비지 컬렉터` 같은 자동화 시스템으로 객체가 저장되는 heap 메모리의 여유공간을 확보한다.
객체의 메모리 해제는 `절대` 직접 할 수 없다.
```

<br>

### 대상(Garbage) : 현재 사용하고 있지 않는 Object

- Root Set과 어떤 식으로든 Reference 관계가 있다면 Reachable object => 현재 사용하고 있는 Object로 간주

- Root Set ?
 
 - Stack의 참조 정보 : Local variable section, Operand stack에 Object의 Reference 정보가 있는 경우 => 현재의 Thread에서 사용하고 있는 정보들이기 때문.
 - Method area > Constant pool 에 있는 Reference 정보 : Constant pool을 통해 간접적으로 Link된 Reachable object
 - 메모리에 남아 있는 Native method로 넘겨진 Object reference : JNI 형태로 현재 참조관계가 있기 때문

<br>

### 알고리즘
- 어떤 알고리즘이 있는가 : 책에서는 기본적인 6개 알고리즘을 소개하고 있다.


<br>