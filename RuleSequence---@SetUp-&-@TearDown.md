# RuleSequence + SetUps & TearDowns for tests = full control under your tests

- control the execution of pre- and postconditions of each test
- control the moment of activity launching. It is one of the most  important point in android automation.
- don't write @Before and @After methods by changing it to the lambdas of SetUpRule or TearDownRule object
- combine conditions of your test using annotations

## RuleSequence

This rule is a modern replacement of JUnit 4 *RuleChain*. It allows to control an order of rules execution.

The RuleChain is not flexible. It is unpleasant to use RuleChain especially with class inheritance. That's why
[RuleSequence](https://github.com/alex-tiurin/ultron/blob/master/ultron/src/main/java/com/atiurin/ultron/testlifecycle/rulesequence/RuleSequence.kt)
has been created.

The order of rules execution depends on its addition order. 
RuleSequence contains three rules lists with their own priority.
- first - rules from this list will be executed first of all
- normal - rules will be added to this list by default
- last - rules from this list will be executed last

It is recommended to create `RuleSequence` in `BaseTest`. You will be able to add rules to `RuleSequence` in `BaseTest` and in `BaseTest` subclasses.

```kotlin
abstract class BaseTest {
    val setupRule = SetUpRule().add {
            // some resonable precondition for all tests, eg login or smth like that
        }

    @get:Rule
    open val ruleSequence = RuleSequence(setupRule)
}
```

Full code sample:
- [BaseTest](https://github.com/alex-tiurin/ultron/blob/master/sample-app/src/androidTest/java/com/atiurin/sampleapp/tests/BaseTest.kt)
- [DemoEspressoTest](https://github.com/alex-tiurin/ultron/blob/master/sample-app/src/androidTest/java/com/atiurin/sampleapp/tests/espresso/DemoEspressoTest.kt)

## SetUpRule 

This rule allows you to specify lambdas which will be definitely invoked before a test is started.
Moreover in combination with **RuleSequence** setup lambdas could be invoked before an activity is launched.

### Precondition for all tests

Add lambda to `SetUpRule` without any string key

```kotlin
open val setupRule = SetUpRule()
    .add {
        Log.info("Login valid user will be executed before any test is started")
        AccountManager(InstrumentationRegistry.getInstrumentation().targetContext).login(
            CURRENT_USER.login, CURRENT_USER.password
        )
    }
```
### Precondition for specific test

1. add lambda with string key to `SetUpRule`
2. add setup annotation with specified key to desired test

```kotlin
setupRule.addSetUp (FIRST_CONDITION){ Log.info("$FIRST_CONDITION setup, executed for test with annotation @SetUp(FIRST_CONDITION)")  }

@SetUp(FIRST_CONDITION)
@Test
fun friendsItemCheck() {
    FriendsListPage.assertStatus("Janice", "Oh. My. God")
}
```

**Attention** dont forget to add `SetUpRule` to `RuleSequence`

```kotlin
ruleSequence.add(setupRule)
```