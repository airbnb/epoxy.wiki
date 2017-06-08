_Available in upcoming 2.3.0 release_

If you use custom views, an EpoxyModel can be completely generated for each view based on annotations in the view. This removes much of the boilerplate of creating a model manually, and helps make sure you have an accurate, optimized model setup.


To start, first annotate your custom view with `@ModelView`:

```java
@ModelView(defaultLayout = R.layout.my_view)
public class MyView extends FrameLayout {
   ...
}
```

The provided layout file (`R.layout.my_view` in this case) is the layout that will be inflated when Epoxy creates your view for use in the RecyclerView. It should contain only one child, whose type is your custom view.

In this case our layout might look like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<com.example.MyView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

If you have any styling to apply to the view you can do it in this layout.

Once, this annotation is added to the view and the code is compiled, a `MyViewModel_` class will be generated in the same package. The name of this class is always the name of the view suffixed with `Model_` to represent that it is generated.

This generated model can then be used in your EpoxyControllers.

## Adding Properties

The generated model binds data to your view for you. To allow this, annotate setter methods in your view with `@ModelProp`.

```java
@ModelView(defaultLayout = R.layout.my_view)
public class MyView extends FrameLayout {
   ...

   @ModelProp
   public void setImageUrl(String url){
     ...
   }
}
```

This will result in an `imageUrl` method being added to the `MyViewModel_` class that you can use to set the url.

The `MyViewModel_` checks the value of the url string and only updates the view when the url changes. If there are multiple props on the view and only a subset of them change, only the changed properties are updated.

## String Resources

## Setter Comments

## Property Annotations

## Optional and Default Values

## Excluding Props from Model State

## Recycling Views

## Base Models

## Layout Overloads

## Configuration