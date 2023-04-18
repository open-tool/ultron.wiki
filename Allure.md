Ultron can generate artifacts for Allure report. Just apply recommended config.


```kotlin
@BeforeClass @JvmStatic
fun setConfig() {
    UltronConfig.applyRecommended()
    UltronAllureConfig.applyRecommended()
}
```
You receive detailed report about all operations in your test. In case of failure report contains ultron log and screenshot.

You also can add any artifact you need. Read about it further.

![uiautomator](https://user-images.githubusercontent.com/12834123/232770278-33476a71-4578-4a91-bc15-b5e640f771e9.png)

***
## Ultron `step`
Ultron wraps Allure `step` method into it's own one. ([step](https://github.com/open-tool/ultron/blob/master/ultron-allure/src/main/java/com/atiurin/ultron/allure/step/UltronStep.kt)) 

It's recommended to use Ultron method cause it will provide more info to report in future releases.

### Best practice

Wraps all steps with Ultron `step` method e.g.

```kotlin
object ChatPage: Page<ChatPage>(){
    ...
    fun sendMessage(text: String) = apply {
        step("Send message with text '$text") {
            inputMessageText.typeText(text)
            sendMessageBtn.click()
            this.getMessageListItem(text).text
                .isDisplayed()
                .hasText(text)
        }
    }

    fun assertMessageTextAtPosition(position: Int, text: String) = apply {
        step("Assert item at position $position has text '$text'"){
            this.getListItemAtPosition(position).text.isDisplayed().hasText(text)
        }
    }
}
```
![allure report](https://user-images.githubusercontent.com/12834123/232760384-6a873837-cf4b-47bf-b8f9-c60ed204ac75.png)

## Allure for Compose 

add 3 lines more for your config initialisation method

```kotlin
@BeforeClass @JvmStatic
fun setConfig() {
    ...
    UltronComposeConfig.applyRecommended() 
    UltronComposeConfig.addListener(ScreenshotAttachListener())
    UltronComposeConfig.addListener(DetailedOperationAllureListener())
}
```
![compose allure](https://user-images.githubusercontent.com/12834123/232760630-d835e8ce-7190-4de7-8b69-67ae8574af23.png)

## Custom config

```kotlin
UltronConfig.apply {
    this.operationTimeoutMs = 10_000
    this.logToFile = false
    this.accelerateUiAutomator = false
}
UltronAllureConfig.apply {
    this.attachUltronLog = false
    this.detailedAllureReport = false
    this.addConditionsToReport = false
    this.addScreenshotPolicy = mutableSetOf(
        AllureAttachStrategy.TEST_FAILURE,      // attach screenshot at the end of failed test
        AllureAttachStrategy.OPERATION_FAILURE, // attach screenshot once operation failed
        AllureAttachStrategy.OPERATION_SUCCESS  // attach screenshot for each operation
    )
}
UltronComposeConfig.apply {
    this.operationTimeoutMs = 7_000
}
```
## Add detailed info about your conditions to report

Ultron provides cool feature called **Test condition management** (https://github.com/open-tool/ultron/wiki/Full-control-of-your-tests)

With recommended config all conditions will be added to Allure report automatically. The `name` of rule and condition is used as Allure `step` name.

For example this code 

```kotlin
    val setupRule = SetUpRule("Login user rule")
        .add(name = "Login valid user $CURRENT_USER") {
            Log.info("Login valid user")
            AccountManager(InstrumentationRegistry.getInstrumentation().targetContext).login(
                CURRENT_USER.login, CURRENT_USER.password
            )
        }
```

generate following marked steps 

![conditions](https://user-images.githubusercontent.com/12834123/232789449-1b6a0bc8-5c68-4dd3-836c-8d39696ce8dd.png)

