* [Philosophy](#philosophy)
* [Automatic Diffing](#automatic-diffing)
* [Auto Models](#auto-models)
* [Typed Controllers](#typed-controllers)
* [Debug Logs](#debug-logs)
* [Filtering Duplicates](#filtering-duplicates)
* [Interceptors](#interceptors)
* [Swallowed Exceptions](#swallowed-exceptions)

## Philosophy

## Automatic Diffing

## Auto Models

### Usage with Kotlin

## Typed Controllers

## Debug Logs
Call `setDebugLoggingEnabled(true)` to enable printing debug messages to Logcat. The tag will be the name of your controller class.

These debug messages will include:
* **Diffing results**, saying what item changes were detected and notified. Checking this is useful for validating that your data changes are having the expected recycler view updates. Discrepancies may indicate incorrect set up with your model state, problems with model ids, or other general bugs in your `buildModels` implementation.

* **Timing** output to report how much time it took to build and diff models. This can be useful to profile performance and keep an eye on regressions or slowdowns.

## Filtering Duplicates
By default the diffing algorithm will throw an error if an id is used on more than one model. This follows the RecyclerView stable id contract which EpoxyController requires to work properly. However, in complicated controllers it can be hard to guarantee there are no stable id regressions, and if there are we should recover gracefully in production.

To do this, call `setFilterDuplicates(true)`. When enabled, Epoxy will search for models with duplicate ids added during `buildModels` and remove any duplicates found. If models with the same id are found, the first model is left in the adapter and subsequent models are removed. `onExceptionSwallowed` will be called for each duplicate removed.

This may be useful if your models are created via server supplied data, in which case the server may erroneously send duplicate items. Alternatively, if your model id's rely on hashing (eg any string ids, or multiple number ids) there is an (extremely) small chance of hash collisions which you may want to protect against.

## Interceptors
In general it is not possible to modify EpoxyModels after they are added to a controller in `buildModels`. The one exception is if an `Interceptor` is used. Interceptors are run after `buildModels` is called, but before the models are diffed and set on the adapter. At that time, each interceptor's `intercept` method is called with the list of models added during `buildModels`, and the interceptor is free to modify the list, and each model in the list, however it likes.

This can be useful for cases where the models must be acted upon in aggregate, such as toggling dividers. Another useful case is modifying models for an A/B experiment.

Add interceptors with `addInterceptor`. Interceptors are run in the order they are added, with each subsequent interceptor receiving the modified list produced by the previous interceptor.

It is an error for interceptors to modify the list, or any models in it, after the `intercept` method has returned.

## Swallowed Exceptions
If Epoxy encounters a recoverable error it will call `onExceptionSwallowed` with the exception and then continue on as best as possible. A common case for this might be when a duplicate is found when `setFilterDuplicates` is enabled.

By default `onExceptionSwallowed` does nothing, but your subclass can override it to alert you of any issues. A good pattern is to have a base EpoxyController in your app that all your other controllers extend. In the base controller you can override `onExceptionSwallowed` and throw in debug builds or log to a crash reporting service in production. It is recommended that you don't ignore `onExceptionSwallowed` since it reports actual problems in your controller.




