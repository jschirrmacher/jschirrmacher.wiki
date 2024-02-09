# Optional Parameters and Defaults

This time, I have a somewhat longer article, but it kept me busy for quite a while to figure it all out.

In TypeScript, I sometimes write functions that accept optional parameters.

```ts
function test(value = true) {
  if (value === true) {
    // do whatever should be done if value = true
  } else {
    // do whatever should be done if value = false or if value is omitted
  }
}
```

Callers can call this function with or without the parameter value.

The usual way in Java for something like this looks like this, which is called

## Function Overloading

```java
public void test(boolean value) {
  if (value) {
    // do whatever should be done if value = true
  } else {
    // do whatever should be done if value = false or if value is omitted
  }
}

public void test() {
  test(false);
}
```

So I define two functions, one with and one without the parameter.

If I have more parameters, this can be time-consuming, as I have to define all the variants that I need. With a library, I don't necessarily know what is needed, so there can be many variants.

One possibility would be to define a separate option class in which the actual parameters can be set using the setter method and all other parameters can be left at their default value. Sounds complicated. And it is:

```java
public class TestOptions {
  public boolean param1;
  public String param2;
  public int param3;

  public void setParam1(boolean value) {
    param1 = value;
  }

  public void setParam2(String value) {
    param2 = value;
  }

  public void setParam3(int value) {
    param3 = value;
  }
}

public class TestClass {
  public static void test(TestOptions params) {
    if (params.param1) {
      // do whatever should be done if value = true
    } else {
      // do whatever should be done if value = false or if value is omitted
    }
    // use other parameters as well
  }
}
```

The caller needs to instantiate an object of `TestOptions` prior to call the `test` function:

```java
TestOptions params = new TestOptions();
params.setParam1(true);
params.setParam2("Hi");
// and omit param3 in this example
TestClass.test(params);
```

## Fluent interface

By making the setters fluent, this can be simplified. Fluent means, that each setter returns `this` so that the calls can be chained together:

```java
public TestOptions setParam1(boolean value) {
  param1 = value;
  return this;
}

public TestOptions setParam2(String value) {
  param2 = value;
  return this;
}

public TestOptions setParam3(int value) {
  param3 = value;
  return this;
}
```

With these setters, the caller can create the parameters this way:

```java
TestOptions params = new TestOptions().setParam1(true).setParam2("Hi");
```

## Annotations

[Lombok](https://projectlombok.org/) can help to omit to write a lot of boilerplate code by providing annotations. With these, the code for the `TestOptions` shrinks to

```java
@Accessors(fluent = true, chain = true)
@Data
public class TestOptions {
  public boolean param1;
  public String param2;
  public int param3;

  public static TestOptions create() {
    return new TestOptions();
  }
}
```

`@Data` is required to omit writing getters and setters. You would get the same methods, if you would annotate with both, `@Getter` and `@Setter`.

Regrettably, `@Accessors` is only experimental in Lombok, so this might change in future versions. It modifies the getters and setters to be fluent (without `get` and `set` prefixes), and to be chainable, by returning `this` in each setter.

Setting `fluent=true` makes the setters not have a `set` prefix, so creation of the `TestOptions` looks like this:

```java
TestOptions params = new TestOptions().param1(true).param2("Hi");
```

## `Optional` class

Java also brings another class, `Optional`. As the name suggests, it does exactly what it is meant for:

```java
public void test(Optional<boolean> value) {
  if (value.isPresent() && value.get()) {
    // do whatever should be done if value = true
  } else {
    // do whatever should be done if value = false or if value is omitted
  }
}
```

This way I can get by with just one function, but then I have to use `isPresent()` to check whether the parameter is set or not. On the caller side, however, it becomes more complicated because I can no longer simply pass a Boolean value. Instead, the caller needs to use another function to wrap the parameter.

```java
test(Optional.of(true))
```

But I can't leave the parameter out either, I have to specify `Optional.empty()`. If the value you want to use as the parameter might be nullable as well, you also cannot put `null` into the `of()` method. Otherwise, you would get a NullPointerException. You would need to use `Optional.ofNullable(value)`.

So this is not really a viable solution for optional parameters. It can be more helpful, for example, if you create a REST service using Spring Boot framework. In this case, Annotations are used to define Parameters in a MVC controller.

```java
@RestController
@RequiredArgsConstructor
@RequestMapping(value = "/tests")
public class testController {
  private final TestService testService;

  @GetMapping("")
  public ResponseEntity<List<Test>> listTests(@RequestParam Optional<boolean> sortDescending) {
    List<Test> list = testService.getTests();
    if (sortDescending.isPresent() && sortDescending.value) {
      return ResponseEntity.ok(Collections.sort(list, Comparator.comparing(Test::getName));
    } else {
      return ResponseEntity.ok(list);
    }
  }
}
```

However, this also might be easier to be implemented by using method overloading. `Optional` actually seems to be best suited for return values. If you, for example want to access a single value from the database, and this value doesn't exist, an `Optional` return value from a service might be easier to check than a `null` value:

```java
@GetMapping("/{id}")
public ResponseEntity<String> getOptionalValue(@PathVariable String id) {
  return ResponseEntity.ok(demoService.getOptionalValue(id).orElse("Not found"));
}
```

## defaultValue

For the original problem, default values in services, it would be better to use a `defaultValue` property of `@RequestParam` annotaion, which implicitly makes the parameter optional, but also sets a value if it is omitted. The `listTests` method would then look like this:

```java
  @GetMapping("")
  public ResponseEntity<List<Test>> listTests(@RequestParam(defaultValue="true") boolean sortDescending) {
    List<Test> list = testService.getTests();
    if (sortDescending) {
      return ResponseEntity.ok(Collections.sort(list, Comparator.comparing(Test::getName));
    } else {
      return ResponseEntity.ok(list);
    }
  }
```

You should notice, that the boolean value for the parameter is specified as a string (`"true"`) in the `defaultValue`. This is because of HTTP query parameters always are strings. The conversion to a boolean value is - again implicitly - done when calling the controller method with the boolean parameter.

[Next article: Mapping objects](mapping-objects) \
[Back to the Java Journey](A-journey-from-TypeScript-to-Java)
