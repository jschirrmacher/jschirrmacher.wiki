## ~~No~~ some objects are equal

The first thing I stumbled upon might be a real beginner problem. I expected that I could compare strings very similar to TypeScript with the equality operator. Sure, the `===` operator in TypeScript is very special, and the IDE stops you from using it in Java. However, it doesn't stops you to use the 'normal' `==` equality operator for strings. But

```java
String param = "expected";
if (param == "expected") { ... }
```

doesn't work! Since `String` is a class, the value of `param` and "expected" represent different objects. And equality in Java means that the _same_ object is referenced, so the comparison returns `false`. You might already know this behavior from TypeScript when, e.g. comparing `Date`s. Comparing them can best be implemented with the `getTime()` function, which returns the milliseconds since the UNIX epoch.

In Java, comparing is done with an `equals()` method:

```java
if (param.equals("expected")) { ... }
```

However, on primitive types, equality is implemented just like I would expect. So `a == 5` works if `a` is an `int`. And, surprisingly, if you see a variable defined as `Integer a`, you can use `a == 5`, though `Integer` is a class and `a` therefore is an object of this class. Actually, the `==` operator defined here overloads the standard one, so the 'normal' rule of non-equality of objects if they are not the same is not applicable.

Try it out yourself:

```java
class Test {
  public static void main(String[] args) {
    Integer a = Integer.parseInt(args[0]);

    if (a == 5) {
      System.out.println("a is 5");
    } else {
      System.out.println("a is not 5");
    }
  }
}
```

In my opinion, this is not very intuitive, but that might be due to my past in TypeScript. Regrettably, Java implements function overloading only in a few cases (like the above) and doesn't give us the opportunity to define them ourselves. Else, I would create a `MyString` class and define a `==` method to compare strings like numbers.

[Next article: Fun with null values](Fun-with-null-values)\
[Back to the Java Journey](A-journey-from-TypeScript-to-Java)
