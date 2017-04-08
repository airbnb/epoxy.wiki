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

## Filtering Duplicates

## Interceptors

## Swallowed Exceptions
If Epoxy encounters a recoverable error it will call `onExceptionSwallowed` with the exception and then continue on as best as possible. A common case for this might be when a duplicate is found when `setFilterDuplicates` is enabled.

By default `onExceptionSwallowed` does nothing, but your subclass can override it to alert you of any issues. A good pattern is to have a base EpoxyController in your app that all your other controllers extend. In the base controller you can override `onExceptionSwallowed` and throw in debug builds or log to a crash reporting service in production. It is recommended that you don't ignore `onExceptionSwallowed` since it reports actual problems in your controller.




