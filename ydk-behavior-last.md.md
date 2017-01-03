# [Behavior Delegation](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch6.md) / [Nicer Syntax](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch6.md#nicer-syntax) / [Introspection](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch6.md#introspection)
original document link : https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch6.md

<br>

## Nicer Syntax

- deceptively attractive을 피하라
```javascript
class Foo {
    methodName() { /* .. */ }
}
```

<br>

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

- 콤마(,)로 구분된 object literals

<br>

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




```javascript
```