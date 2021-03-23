**Ultron** allows you to listen all stages of operation execution. 

```kotlin
abstract class UltronLifecycleListener {
    /**
     * executed before any action or assertion
     */
    override fun before(operation: Operation) = Unit

    /**
     * called when action or assertion failed
     */
    override fun afterFailure(operationResult: OperationResult<Operation>) = Unit
    /**
     * called when action or assertion has been executed successfully
     */
    override fun afterSuccess(operationResult: OperationResult<Operation>) = Unit
    /**
     * called in any case of action or assertion result
     */
    override fun after(operationResult: OperationResult<Operation>) = Unit    
}
```
`Operation` object contains all info about operation (name, description, type, timeout)

`OperationResult` object contains all info about operation result (success, exception, description etc) and also has a reference to `Operation`.

All listener methods will be executed before an exception will be thrown. It gives you a guarantee that all exceptions in your tests will be processed  as you want.

## ScreenshotListener example

Let's create screenshot listener which will make a screenshot in case of any operation failure and attach it to allure report.
```kotlin
class ScreenshotLifecycleListener : UltronLifecycleListener() {
    override fun afterFailure(operationResult: OperationResult<Operation>) {
        val file = createAttachmentFile()
        UltronConfig.UiAutomator.uiDevice.takeScreenshot(file, 1f, 10)
        AllureAndroidLifecycle.addAttachment(operationResult.operation.name, "image/png", ".png", file)
    }
}
```
Add new listener to all Ultron lyfecycles. 
```kotlin
abstract class BaseTest {
    companion object {
        @BeforeClass @JvmStatic
        fun configureUltron() {
            UltronConfig.addGlobalListener(ScreenshotLifecycleListener())
        }
    }
}
```

# Configuration

Basically we already know how to add new listener. But there are other options to configure Ultron listeners.

First of all Ultron by default already has [LogLifecycleListener](https://github.com/alex-tiurin/ultron/blob/master/ultron/src/main/java/com/atiurin/ultron/listeners/LogLifecycleListener.kt) that writes some usable info to logcat.

## Lifecycles

Ultron has 3 different lifecycles that watch for different operations.
- UltronEspressoOperationLifecycle
- UltronWebLifecycle (WebView operations)
- UltronUiAutomatorLifecycle

It is possible to add listener for any of these lifecycles.

`UltronUiAutomatorLifecycle.addListener(ScreenshotLifecycleListener())`

In this case _ScreenshotLifecycleListener_ will be applied only for UI Automator operations.

## Global listeners

It possible to add or delete global listener. The changes will be applied for all lifecycles.

```kotlin
abstract class BaseTest {
    companion object {
        @BeforeClass @JvmStatic
        fun configureUltron() {
            UltronConfig.addGlobalListener(ScreenshotLifecycleListener())
            UltronConfig.removeGlobalListener(LogLifecycleListener::class.java)
        }
    }
}
```
## Exclude operation from listeners monitor

Ultron allows it to exclude operation from all listeners. This option is based on operation type.

For example, you've created a new operation

```kotlin
enum class CustomUltronOperations : UltronOperationType {
   ASSERT_HAS_ANY_CHILD
}
fun UltronUiObject2.assertHasAnyChild() = apply {
    executeAssertion(
            assertionBlock = { uiObject2ProviderBlock()!!.childCount > 0 },
            name = "Assert $selectorDesc has any child",
            type = CustomUltronOperations.ASSERT_HAS_ANY_CHILD,
            description = "UiObject2 assertion '${CustomUltronOperations.ASSERT_HAS_ANY_CHILD}' of $selectorDesc during $timeoutMs ms",
            timeoutMs = timeoutMs,
            resultHandler = resultHandler
    )
}
```
And you would like to exclude it from listeners for any reason no matter why.

Add single line to Ultron configuration function.

```kotlin
abstract class BaseTest {
    companion object {
        @BeforeClass @JvmStatic
        fun configureUltron() {
            ... 
            UltronConfig.operationsExcludedFromListeners.add(CustomUltronOperations.ASSERT_HAS_ANY_CHILD)
        }
    }
}
```
