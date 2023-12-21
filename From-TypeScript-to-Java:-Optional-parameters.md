# Optional Parameters

In Typescript, I sometimes write functions that accept optional parameters.

```ts
function test(value = true) {
  if (value === true) {
    // do whatever should be done if value = true
  } else {
    // do whatever should be done if value = false or if value is omitted
  }
}
```

The usual way in Java for something like this looks like this, which is called 'Function Overloading':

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
    return this;
  }

  public void setParam2(String value) {
    param2 = value;
    return this;
  }

  public void setParam3(int value) {
    param3 = value;
    return this;
  }
}

public class TestClass {
  public void test(TestOptions params) {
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
TestParams params = new TestOptions();
params.setParam1(true).setParam2("Hi"); // and omit param3 in this example
test(params);
```

## `Optional` class

Another possibility would be optional parameters:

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

So this is not really a viable solution for optional parameters. Nevertheless, it can be helpful, for example, if you create a REST service using Spring Boot framework. In this case, Annotations are used to define Parameters in a MVC controller.

```java
@RestController
@RequiredArgsConstructor
@RequestMapping(value = "/tests")
public class testController {
  private final TestService testService;

  @GetMapping("")
  public listTests(@RequestParam Optional<boolean> sortDescending) {
    List<Test> list = testService.getTests();
    if (sortDescending.isPresent() && sortDescending.value) {
      return ResponseEntity.ok(Collections.sort(list, Comparator.comparing(Test::getName));
    } else {
      return ResponseEntity.ok(list);
    }
  }
}
```
