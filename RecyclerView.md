## Terms
Before we go forward we need to define some terms:
- RecyclerView - list of some items (a standard Android framework class). Ultron has a class that wraps an interaction with RecyclerView - `UltronRecyclerView`. 
- RecyclerViewItem - single item of RecyclerView list (there is a class `UltronRecyclerViewItem`)
- RecyclerViewItem.child - child element of RecyclerViewItem (just a term, there is no special class to work with child elements). So _RecyclerViewItem.child_ could be considered as a simple android View.

![Screenshot 2021-02-14 at 19 43 50](https://user-images.githubusercontent.com/12834123/107883156-4008d000-6efe-11eb-9764-8c57e767e5e2.png)

## UltronRecyclerView

Create an instance of `UltronRecyclerView` by calling a method `withRecyclerView(..)`

```kotlin
withRecyclerView(R.id.recycler_friends).assertSize(CONTACTS.size)
```
There is a list of methods to interact with RecyclerView and it could be extended.

### _Best practice_ - save `UltronRecyclerView` as page class properties   

```kotlin
object FriendsListPage : Page<FriendsListPage>() {
    val recycler = withRecyclerView(R.id.recycler_friends)
}
```

## UltronRecyclerViewItem

`UltronRecyclerView` provides an access to `UltronRecyclerViewItem`. 

### Simple Item

If you don't need to interact with item child just use an `item` method

```kotlin
recycler.item(hasDescendant(withText("Gunther"))).isDisplayed()
```
It's also possible to find an item with position

```kotlin
recycler.item(3).click()
```

### Complex item with children

It's often required to interact with item child. The best solution will be to describe children as properties of `UltronRecyclerViewItem` subclass.

```kotlin
class FriendRecyclerItem : UltronRecyclerViewItem() {
    val avatar by lazy { getChild(withId(R.id.avatar)) }
    val name by lazy { getChild(withId(R.id.tv_name)) }
    val status by lazy { getChild(withId(R.id.tv_status)) }
}
```
**Note: you have to use lazy initialisation here.**

Now you're able to get `FriendRecyclerItem` object using `getItem` method of `UltronRecyclerView`

```kotlin
//with matcher
recycler.getItem<FriendRecyclerItem>(hasDescendant(withText("Ross Geller"))).status.hasText("UNAGI")
//with position
recycler.getItem<FriendRecyclerItem>(1).status.hasText("UNAGI")
```
### _Best practice_ - add a method to Page class that returns `FriendRecyclerItem` 

```kotlin
object FriendsListPage : Page<FriendsListPage>() {
    val recycler = withRecyclerView(R.id.recycler_friends)
    fun getListItem(contactName: String): FriendRecyclerItem {
        return recycler.getItem(hasDescendant(allOf(withId(R.id.tv_name), withText(contactName))))
    }
    fun getListItem(positions: Int): FriendRecyclerItem {
        return recycler.getItem(positions)
    }
}
```
use `getListItem` inside `FriendsListPage` steps
```kotlin
object FriendsListPage : Page<FriendsListPage>() {
    ...
    fun assertStatus(name: String, status: String) = apply {
        getListItem(name).status.hasText(status).isDisplayed()
    }
}
```