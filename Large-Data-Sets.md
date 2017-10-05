If your RecyclerView has many items (greater than a ~200), or if your models are expensive to build, you can improve performance by only building a subset of models around the current scroll position.

Epoxy also integrates with the [Android Paging Architecture Component](https://developer.android.com/topic/libraries/architecture/paging.html) to support PagedLists.