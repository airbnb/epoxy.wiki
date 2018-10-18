Epoxy integrates with the [Android Paging Library](https://developer.android.com/topic/libraries/architecture/paging.html) to load large data sets efficiently.

### Usage
Paging support is a separate Epoxy module that you must add with
```
dependencies {
  implementation 'com.airbnb.android:epoxy-paging:2.18.0' // Use latest epoxy version here
}
```

To use it, extend `PagedListEpoxyController<T>` and implement `fun buildItemModel(currentPosition: Int, item: T?): EpoxyModel<*>`. The `T` type parameter represents the  type of the list that is being used. Then, call `submitList` to set a`PagedList` (from the Paging Library) as a data source.

**It is important that the notify thread of your PagedList (set with `setNotifyExecutor` in the PagedList Builder) is the same as the `buildModels` thread of your PagedListEpoxyController. Otherwise Epoxy will crash.**

`PagedListEpoxyController` is written in Kotlin, and works best if used with Kotlin.

The PagedListEpoxyController listens to the PagedList, and intelligently builds models as more data is loaded, or rebuilds models as data changes. Previously built models are cached, so they do not need to be rebuilt when more data pages are loaded.

Epoxy tells the PagedList to load more pages as you scroll. Models can be built and diffed asynchronously be passing `EpoxyAsyncUtil#getAsyncBackgroundHandler` when instantiating the controller.

If you would like to mix in other view types, such as headers, you can override `addModels`. You can call `requestModelBuild` to rebuild these mixed in views whenever you liked (the paged item models are cached and not rebuilt).

