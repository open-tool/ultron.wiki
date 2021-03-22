**Ultron** makes UI Automator actions much more stable and simple. It wraps both UiObject and UiObject2.

# How to use?

Compare following code snippets.

_UI Automator_

```kotlin
val device = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation())
device.wait(
    Until.findObject(
        By.res("com.atiurin.sampleapp:id", "button1")
    ), 5_000
).click()
val uiObject2 = device.wait(
    Until.findObject(
        By.res("com.atiurin.sampleapp:id", "last_event_status")
    ), 5_000
)
uiObject2.text = "Ultron"
Assert.assertEquals("Ultron", uiObject2.text)
```
_Ultron_

```kotlin
byResId(R.id.button1).click()
byResId(R.id.last_event_status).replaceText("Ultron").hasText("Ultron")
```

The last one looks a little bit better :)

`byResId(R.id.button1)` actually returns `UltronUiObject2`. It has all methods of standart UiObject2 and also provide a lot of new features.

There is a set of static methods to create `UltronUiObject2`.

```kotlin
byResId(@IntegerRes resourceId: Int) // specify element with target application resourceId
by(bySelector: BySelector) // eg by(By.res("com.android.camera2","shutter_button"))
```

`UltronUiObject2` api

```kotlin
// data providers
getParent(): UltronUiObject2? //return this object's parent, or null if it has no parent
getChildren(): List<UltronUiObject2> // return a collection of the child elements directly under this object. Empty list if no child exist
getChildCount(): Int
findObject(bySelector: BySelector): UltronUiObject2? // searches all elements under this object and returns the first object to match the criteria
findObjects(bySelector: BySelector): List<UltronUiObject2>  // searches all elements under this object and returns all objects that match the criteria
getApplicationPackage(): String? // return the package name of the app that this object belongs to
getText(): String? // return view.text or null if view has no text
getClassName(): String // return the class name of the view represented by this object
getVisibleBounds(): Rect? // return the visible bounds of this object in screen coordinates
getVisibleCenter(): Point? // return a point in the center of the visible bounds of this object
getResourceName(): String? // return the fully qualified resource name for this object's id
getContentDescription(): String? // return the content description for this object

//actions
click(duration: Long = 0) // A basic click is a touch down and touch up over the same point with no delay.
longClick()
clear()  // Clears the text content if object is an editable field
addText(text: String) // Add the text content if object is an editable field
legacySetText(text: String) // Set the text content by sending individual key codes
replaceText(text: String) // Set the text content if object is an editable field
drag(dest: Point, speed: Int = DEFAULT_DRAG_SPEED) // Drags object to the specified location
pinchClose(percent: Float, speed: Int = DEFAULT_PINCH_SPEED) // Performs a pinch close gesture on this object
swipe(direction: Direction, percent: Float, speed: Int = DEFAULT_SWIPE_SPEED) // Performs a swipe gesture on this object
swipeUp()
swipeDown()
swipeLeft()
swipeRight()
scroll(direction: Direction, percent: Float, speed: Int = DEFAULT_SCROLL_SPEED) // Performs a scroll gesture on this object
scrollUp()
scrollDown()
scrollLeft()
scrollRight()
fling(direction: Direction, speed: Int = DEFAULT_FLING_SPEED) // Performs a fling gesture on this object
perform(actionBlock: UiObject2.() -> Unit, actionDescription: String) // custom action on UiObject2

//asserts
hasText(textMatcher: Matcher<String>)
hasText(text: String)
textContains(textSubstring: String)
textIsNullOrEmpty()
textIsNotNullOrEmpty()
hasContentDescription(contentDescMatcher: Matcher<String>)
hasContentDescription(contentDesc: String)
contentDescriptionContains(contentDescSubstring: String)
contentDescriptionIsNullOrEmpty()
contentDescriptionIsNotNullOrEmpty()
isCheckable()
isNotCheckable()
isChecked()
isNotChecked()
isClickable()
isNotClickable()
isEnabled()
isNotEnabled()
isFocusable()
isNotFocusable()
isFocused()
isNotFocused()
isLongClickable()
isNotLongClickable()
isScrollable()
isNotScrollable()
isSelected()
isNotSelected()
isDisplayed()
isNotDisplayed()
assertThat(assertBlock: UiObject2.() -> Boolean, assertionDescription: String) // custom assertion of UiObject2
```

# Speed up all operations

**Ultron** operation could be significantly faster then UI Automator one. To accelerate all operations add only one line of code in tests precondition.

```kotlin
@BeforeClass
@JvmStatic
fun speedUpAutomator() {
    UltronConfig.UiAutomator.speedUp()
}
```

