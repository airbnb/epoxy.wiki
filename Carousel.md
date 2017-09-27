_Since 2.6.0. This is in Beta, please leave feedback by opening an issue!_

This is intended as a plug and play "Carousel" view - a RecyclerView with horizontal scrolling. It comes with common defaults and performance optimizations and can be either used as a top level RecyclerView, or nested within a vertical RecyclerView.

This class provides:
1. Automatic integration with Epoxy. The `CarouselModel_` class is generated from this view, which you can use in your EpoxyController.

2. Default horizontal padding for carousel peeking, and an easy way to change this padding - `setCarouselPadding`

3. Easily control how many items are shown on screen in the carousel at a time - `setNumViewsToShowOnScreen`

4. All of the benefits of [EpoxyRecyclerView](https://github.com/airbnb/epoxy/wiki/EpoxyRecyclerView)

If you need further flexibility you can subclass this view to change its width, height, scrolling direction, etc. You can annotate a subclass with `@ModelView` to generate a new EpoxyModel.

