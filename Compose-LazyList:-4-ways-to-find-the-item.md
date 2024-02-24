Let's start with approaches that you can use without additional efforts. For example, you have identified `LazyList` in your tests code like

```kotlin
val lazyList = composeList(listMatcher = hasTestTag("listTestTag"))

class ComposeListItem : UltronComposeListItem() {
    val name by lazy { getChild(hasTestTag(contactNameTestTag)) }
    val status by lazy { getChild(hasTestTag(contactStatusTestTag)) }
}
```

1. `..visibleItem`

This is probably most unstable approach. It's only suitable in case you didn't interact with `LazyList` and would like to reach an item that is on the screen.

Use following methods:

```kotlin
lazyList.firstVisibleItem()
lazyList.visibleItem(index = 3)
lazyList.lastVisibleItem()

lazyList.getFirstVisibleItem<ComposeListItem>()
lazyList.getVisibleItem<ComposeListItem>(index = 3)
lazyList.getLastVisibleItem<ComposeListItem>()
```

2. Item by unique `SemanticsMatcher`

More stable way to find the item is to useSemanticsMatcher. It allows you to find item not only on the screen.

```kotlin
lazyList.item(hasAnyDescendant(hasText("Some unique text")) 
lazyList.getItem<ComposeListItem>(hasAnyDescendant(hasText("Some unique text")) 
```

Next 2 approaches require additional code in application. These are most stable and preferable ways.

3. Set up `positionPropertyKey`

By default compose list item haven't property that stores it's position in list. We can add this property in a really simple way

Here is application code:
```kotlin
// create custom SemanticsPropertyKey
val ListItemPositionPropertyKey = SemanticsPropertyKey<Int>("ListItemPosition")
var SemanticsPropertyReceiver.listItemPosition by ListItemPositionPropertyKey

// specify it for item and store item index in this property
@Composable
fun ContactsListWithPosition(contacts: List<Contact>
) {
    LazyColumn(
        modifier = Modifier.semantics { testTag = "listTestTag" }
    ) {
        itemsIndexed(contacts, key = { _, c -> c.name }) { index, contact ->
            Column(
                modifier = Modifier.semantics {
                    listItemPosition = index
                }
            ) {
                // item content
            }
        }
    }
}




