# JUnit Jupiter Generate Parameters

Welcome to the junit-jupiter-params-generated wiki!

## Examples
```java
public class TestClass {

}
```

```kotlin

class TestClass {

  @ParamterizedTest
  @ParameterSource
  fun testMethod(scenario: Scenario, enabled: Boolean) {

  }
}

enum Scenario {
  ONE, TWO, THREE
}

```