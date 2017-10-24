_Released in 2.6.0 as a Beta component. Please leave feedback by opening an issue!_

Epoxy integrates with the [Android Paging Library](https://developer.android.com/topic/libraries/architecture/paging.html) to load large data sets efficiently.

Additionally, if your RecyclerView has many items (greater than ~200), or if your models are expensive to build, you can improve performance by only building a subset of models around the current scroll position. This works with either the Paging Library or a normal Java List.

### Usage
Paging support is a separate Epoxy module that you must add with
```
dependencies {
  compile 'com.airbnb.android:epoxy-paging:2.6.0' // Use latest epoxy version here
}
```

To use it, extend `PagingEpoxyController<T>` and implement `buildModels(List<T> list)`. The `T` type parameter represents the  type of the list that is being used. Then, call `setList` with either a `PagedList` (from the Paging Library) or a normal Java List.

The PagingEpoxyController tracks which list indices are currently bound on screen, and only builds models for the items surrounding those indices. This prevents too many models from being built - saving time on both diffing and model building. As the user scrolls Epoxy will call `buildModels(List<T> list)` as needed to update which models are built.

The list passed to `buildModels(List<T> list)` includes just a subset of the total list set on the controller. This subset represents a window around the items currently displayed in the RecyclerView. You should build items to represent this subset list, not the entire list that is set on the controller.

You can control the size of this subset by setting `setPageSizeHint` and `setNumPagesToLoad`.

Just like a normal EpoxyController you can also mix in models of other types (like headers or footers), and request model builds whenever you need.

#### PagedList
It is recommended to set `setEnablePlaceholders(false)` on the PagedList Config so that there are no null items in the list passed to `buildModels`. This way you do not need to null check list items before building a model with them

As the user scrolls Epoxy will notify the PagedList to load more data. Models will be rebuilt as data is loaded from the PagedList.

#### SimplePagingEpoxyController
If you don't have any other model types besides the one representing your data you can use `SimplePagingEpoxyController` and implement `buildModel(T item)` to build a model for each list item.

### Notes

- The paging library is in alpha and is subject to change; PagingEpoxyController will have to be updated accordingly. Additionally, we are still gathering feedback on PagingEpoxyController and will make changes as requested

- Since only a subset of models is built at a time it is impossible to use `RecyclerView#scrollToPosition` to scroll to any position in the list. We may be able to address this in the future by supporting efficient placeholders.

- The indices of the model subset are not currently saved. This means scroll position of the RecyclerView cannot be accurately saved in saved state at the moment. We should be able to support this soon.

- It is not currently supported to insert or remove items at the beginning of the list. However, you can insert new items at the end of the list. In general this class is for representing a fixed data set, and is not yet meant to support a changing data set (beyond items being loaded or appended to the end).

- We would love to hear feedback and feature requests so we can refine this to meet everybody's needs! Open an issue to report anything.