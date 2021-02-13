## Terms
Before we go forward we need to define some terms:
- RecyclerView - list of some items (a standard Android framework class). Ultron has a class that wraps an interaction with RecyclerView - `UltronRecyclerView`. 
- RecyclerViewItem - single item of RecyclerView list (there is a class `UltronRecyclerViewItem`)
- RecyclerViewItem.child - child element of RecyclerViewItem (just a term, there is no special class to work with child elements). So _RecyclerViewItem.child_ could be considered as a simple android View.

![Screenshot 2021-02-13 at 21 16 05](https://user-images.githubusercontent.com/12834123/107857827-e642d000-6e41-11eb-8699-04feca86b948.png)

## UltronRecyclerView

Create an instance of `UltronRecyclerView` by calling a method `withRecyclerView(..)`

```kotlin
withRecyclerView(R.id.recycler_friends).assertSize(CONTACTS.size)
```
There is a list of methods to interact with RecyclerView and it could be extended.  

## UltronRecyclerViewItem

`UltronRecyclerView` provides an access to `UltronRecyclerViewItem`