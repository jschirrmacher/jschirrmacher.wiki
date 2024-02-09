# Type specifications

As you see in my previous examples, in Java it is necessary to use the data type in the definition of a variable. So, in Typescript, a definition with a value that looks like

```ts
const string = functionThatReturnsAString();
```

This needs to be like this in Java:

```java
String string = functionThatReturnsAString();
```

This gets particularly strange, if you have a value that needs to be explicitly converted to a string:

```java
String string = functionThatReturnsAnObject().toString();
```

When the function is already specifying a return type, specifying the type of the variable seems to be just overhead. The compiler could just infer the type automatically!

But, to the rescue, at least with Java 10 or higher, instead of the data type, one can use the `var` keyword (which is rather a reserved type name, to be exact), so that it looks similar to TypeScript:

```java
var string = functionThatReturnsAnObject().toString();
```

The Java compiler computes the actual type automatically then ('inference').

In fact, TypeScript also has a `var` keyword, though I never would use it, but instead only use `const` or - in rare cases - `let`. Differencing between variables that can change (`let`) later and those which may not be changed (`const` - an immutable value) is a very useful feature to avoid unwanted changes.

## Union types

A nice feature of TypeScript is Union Types. They allow to combine multiple types to be used in a clear way:

```ts
type Fruit = "apple" | "oramge" | "banana";
type DairyProducts = "milk" | "butter";

type Food = Fruit | DairyProducts;
```

In Java, you would use `enum`s for defining `Fruit` and `DairyProducts`.

```java
@AllArgsConstructor
public enum Fruit {
  APPLE("apple"),
  ORANGE("orange"),
  BANANA("banana");

  String name;
}
```

The upper case identifiers work as constants, the string literals in the braces the values of these constants. The field `name` is needed to hold the value in each of the three instances of `Fruit`. Fruit values can be accessed like this:

```java
Fruit fruit = Fruit.BANANA;
```

However, it is not easily possible to combine such enums, because they are compiled to constants.

Instead, you would use interfaces:

```java
public interface Food {}
```

and let the `Fruit` and the `DairyProduct` enums implement this interface. Now you can use the new `Food` interface as the type to collect both, `Fruit`s and `DairyProduct`s together:

```java
List<Food> food = List.of(Fruit.BANANA, DairyProduct.CHEESE);
```

## Combine object structures

To combine object structures in TypeScript you would use the `&`:

```ts
type Person = {
  name: string;
  email: string;
};

type AuthDetails = {
  username: string;
  password: string;
};

type User = Person & AuthDetails;
```

In Java, you would rather define two interfaces, and define a class implementing both. This would work in Typescript as well. However, interfaces in TypeScript can only be used to describe object strucures, not primitives. Read more about the differences of type aliases and interfaces [in the official TypeScript documentation](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces).

[Next article: Optional parameters and defaults](optional-and-default)\
[Back to the Java Journey](A-journey-from-TypeScript-to-Java)
