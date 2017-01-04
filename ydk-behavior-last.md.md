# [Behavior Delegation](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch6.md) / [Nicer Syntax](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch6.md#nicer-syntax) / [Introspection](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch6.md#introspection)
original document link : https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch6.md

<br>

## Nicer Syntax

ES6의 클래스를 그렇게 믿을 수없이 매력적으로 만드는 더 좋은 것들 중 하나는 (왜 이것을 피하기 위해 부록 A를보십시오!) 클래스 메소드 선언을 위한 간단한 구문입니다 :
```javascript
class Foo {
    methodName() { /* .. */ }
}
```

ES6에서는 모든 객체 리터럴에서 간결한 메소드 선언을 사용할 수 있습니다. (콤마(,)로 구분된 object literals)

```javascript
var LoginController = {
    errors: [],
    getUser() { // Look ma, no `function`!
        // ...
    },
    getPassword() {
        // ...
    }
    // ...
};
```

Use object literals & Object.setPrototype(...)

```javascript
// use nicer object literal syntax w/ concise methods!
var AuthController = {
    errors: [],
    checkAuth() {
        // ...
    },
    server(url,data) {
        // ...
    }
    // ...
};

// NOW, link `AuthController` to delegate to `LoginController`
Object.setPrototypeOf( AuthController, LoginController );
```

### Unlexical
```javascript
var Foo = {
    bar() { /*..*/ },
    baz: function baz() { /*..*/ }
};

var Foo2 = {
    bar: function() { /*..*/ },
    baz: function baz() { /*..*/ }
};
```

- anonymous function expressions -> three main downsides

1. 디버깅 시 stack-traces를 더 어렵게 한다.
2. self-refenrencing(recursion, event (un)binding, etc)을 더 어렵게 한다.
3.  이해하기 더 어렵게 한다.

- consice-methods는 1, 3 문제가 없다.

1번 문제는 내부적으로 name property를 가지고 있어 상관 없다. (브라우저의 구현에 따라 다를 수 있다)

```javascript
var Foo = {
    bar: function(x) {
        if (x < 10) {
            return Foo.bar( x * 2 );
        }
        return x;
    },
    baz: function baz(x) {
        if (x < 10) {
            return baz( x * 2 );
        }
        return x;
    }
};
```

위 코드에서는 `Foo.bar(x*2)` 로 해결하였지만, 그렇게 할 수 없는 경우가 많이 있다.(다른 객체에 위임될 때 함수가 공유되는 경우. this binding, etc. 음..?) 진짜 self-reference를 사용하려면 function의 name identifier 사용하는 것이 가장 좋다.

consice methods를 사용하다가 위와 같은 이슈를 겪는 경우 그냥 manual named function expression을 사용하는 것이 낫다...

<br>

## Introspection

객체가 어떤 클래스로부터 생성된 걸까요? instansOf는 뭐하는 놈일까요?
아래 코드는 잘 실행 될 것입니다.

```javascript
function Foo() {
    // ...
}
Foo.prototype.something = function(){
    // ...
}

var a1 = new Foo();

// later

if (a1 instanceof Foo) {
    a1.something();
}
```

`a1 instanceOf Foo` 는 a1이 Foo클래스의 인스턴스인지 확인하는 걸까요?
Foo는 그냥 function 아닌가요? 실제로는 prototype 참조와 관련이 있습니다.

<br>

sample codes:

```javascript
function Foo() { /* .. */ }
Foo.prototype...

function Bar() { /* .. */ }
Bar.prototype = Object.create( Foo.prototype );

var b1 = new Bar( "b1" );

// relating `Foo` and `Bar` to each other
Bar.prototype instanceof Foo; // true
Object.getPrototypeOf( Bar.prototype ) === Foo.prototype; // true
Foo.prototype.isPrototypeOf( Bar.prototype ); // true

// relating `b1` to both `Foo` and `Bar`
b1 instanceof Foo; // true
b1 instanceof Bar; // true
Object.getPrototypeOf( b1 ) === Bar.prototype; // true
Foo.prototype.isPrototypeOf( b1 ); // true
Bar.prototype.isPrototypeOf( b1 ); // true
```

`Bar.prototype instanceof Foo`

<br>

Introspection을 하는 방법 중에는 Duck typing라는 것도 있습니다.
때로는 위험할 수 있지만, 효과적인 방법인 것 같습니다.

like this:
```javascript
if (a1.something) {
    a1.something();
}
```