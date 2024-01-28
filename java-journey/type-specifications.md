# Type specifications

As you see in my previous examples, in Java it is necessary to use the data type in the definition of a variable. So, in Typescript, a definition with a value that looks like

```ts
const string = functionThatReturnsAString()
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

The Java compiler computes the actual type automatically then ('inference'). I just learned that recently, because my team members in my previous team seems to keep the 'old' spelling, I don't know why.

In fact, TypeScript also has a `var` keyword, though I never would use it, but instead only use `const` or - in rare cases - `let`. Differencing between variables that can change (`let`) later and those which may not be changed (`const` - an immutable value) is a very useful feature to avoid unwanted changes.

[Next article: Optional parameters and defaults](optional-and-default.md)\
[Back to the Java Journey](../A-journey-from-TypeScript-to-Java.md)
