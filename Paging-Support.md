Epoxy integrates with the [Android Paging Library](https://developer.android.com/topic/libraries/architecture/paging.html) to load large data sets efficiently.

### Usage
Paging support is a separate Epoxy module that you must add with
```
dependencies {
  implementation 'com.airbnb.android:epoxy-paging:2.18.0' // Use latest epoxy version here
}
```

To use it, extend `PagedListEpoxyController<T>` and implement `fun buildItemModel(currentPosition: Int, item: T?): EpoxyModel<*>`. The `T` type parameter represents the  type of the list that is being used. Then, call `submitList` to set a`PagedList` (from the Paging Library) as a data source.

The PagedListEpoxyController listens to the PagedList, and intelligently builds models as more data is loaded, or rebuilds models as data changes.

Just like a normal EpoxyController you can also mix in models of other types (like headers or footers), and request model builds whenever you need.

