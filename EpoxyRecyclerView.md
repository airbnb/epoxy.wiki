_Since 2.6.0. This is in Beta, please leave feedback by opening an issue!_

Epoxy provides the `EpoxyRecyclerView` class to enable easy integration between Epoxy and RecyclerView. The goal of this class is to reduce boilerplate in setting up a RecyclerView by applying common defaults. Additionally, several performance optimizations are made.

#### Improvements in this class are:
1. [Better Recycling](#Shared-View-Pool) - A single view pool is automatically shared between all `EpoxyRecyclerView` instances.

2. A layout manager is automatically added with [sane defaults](#Default-Layout-Manager).

3. Fixed size is enabled if this view's size is MATCH_PARENT

4. [Grid](#grid-integration) - If a GridLayoutManager is used this will automatically sync the span count with the EpoxyController. 

5. [Helper methods](#Build-Models-Without-a-Controller) to set models without needing to create a EpoxyController class.

6. Set an EpoxyController and build models in [one step](#Easily-Add-Controllers) with `setEpoxyControllerAndBuildModels`

7. Defaults for usage as a nested recyclerview are provided in [Carousel](https://github.com/airbnb/epoxy/wiki/Carousel).

### Shared View Pool
To maximize view recycling we share the same view pool across all `EpoxyRecyclerView` instances in the same Activity. 

Also, we do not limit the number of views in the view pool. RecyclerView by default limits the pool to 5 views of each type, but this often does not work for nested RecyclerViews or grids that show more than 5 items in a row, and new views will constantly be created. We prevent this by making the pool size as large as needed for the number of views you need at once.

### Default Layout Manager
Normally you have to manually add a LayoutManager to your RecyclerView. This class automatically adds one based on layout param settings.

By default a `LinearLayoutManager` is used, and a reasonable default is chosen for scrolling direction based on layout params.

If the RecyclerView is set to match_parent size then the scrolling orientation is set to vertical and `setHasFixedSize` is set to true.

If the height is set to wrap_content then the scrolling orientation is set to horizontal, and `setClipToPadding` is set to false for carousel usage.

You can subclass EpoxyRecyclerView and override `createLayoutManager` to establish your own default.

### Easily Add Controllers

### Build Models Without a Controller

### Grid Integration
If you are using a GridLayoutManager you normally have to let Epoxy know what the grid span count is and set up the grid span size look up (as detailed [here](https://github.com/airbnb/epoxy/wiki/Grid-Support)). With EpoxyRecyclerView this span size synchronization is done automatically when you add a GridLayoutManager to the RecyclerView.

