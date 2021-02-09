Simple espresso operation looks like this

```kotlin
onView(withId(R.id.send_button)).check(isDisplayed()).perform(click())
```
the same with **Ultron** 

```kotlin
withId(R.id.send_button).isDisplayed().click()
```
Moreover, all Ultron actions and assertions are much more stable. The framework catches a list of specified exceptions and tries to repeat operation during timeout (5 sec by default). You can specify custom timeout for any operation.
```kotlin
withId(R.id.send_button).withTimeout(10_000).isDisplayed().click()
```