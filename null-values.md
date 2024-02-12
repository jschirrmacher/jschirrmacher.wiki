# Fun with null values

Typescript inherits the sometimes difficult distinction between `undefined` and `null` from Javascript. Some people might think, this is not really necessary, but the two actually have a slightly different meaning: while `null` means that I actually assigned a kind of `empty value` to a variable or parameter, `undefined` means 'not set'. `null` is rather empty on purpose.

Java doesn't make such a distinction, it only has `null` - which might be sufficient for most use cases.

But how does the both languages handle such values?

Let's say, you have a variable `myObject` which might be an object having a function `value()` but also may be `undefined`.
The function might return a Date or again `undefined`. How can I compare this with the current time?

In Typescript this can be done with the so called 'Optional Chaining' like this:

```ts
if (myObject?.value()?.getTime() > Date.now()) {
  // ...
}
```

The `?` means that when we get an `undefined`, just stop evaluating, returning `undefined` (which is falsy) to be used as the result of the expression. This is a very compact and, if you understand the syntax, readable form.

In Java, there is no such thing as a optional chaining `?.` operator, we have to check every possible null value. Also, Java uses different types for numbers, `int` or `long`, so we need to decide, what `value()` should return. If we want to use `null` as well, both types won't allow that. To make things even more difficult, there is no such thing as Union Types in Java. But there is an alternative: instead of using the native `int` or `long` types, use the classes `Int` or `Long` (with capital first letter) for the return value of `value()` instead! They may be null (as all objects).

```java
if (myObject != null
  && myObject.value() != null
  && myObject.value() > Long.valueOf(Instant.now().getEpochSecond())) {
    // ...
}
```

[Next article: Type specifications](type-specifications)\
[Back to the Java Journey](A-journey-from-TypeScript-to-Java)
