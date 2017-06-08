_Available in upcoming 2.3.0 release_

If you use custom views, an EpoxyModel can be completely generated for each view based on annotations in the view. This removes much of the boilerplate of creating a model manually, and helps make sure you have an accurate, optimized model setup.

## ModelView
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

Setters must have exactly one parameter, should have a `void` return type, and cannot be static or private.

If there is demand we may support setters with multiple parameters (open an issue if you are interested in this).

## String Resources
Epoxy will generate methods to use Android String and Plural resources if the `GenerateStringOverloads` option is included in the `@ModelProp` annotation. For example:

```java
@ModelProp(options = Option.GenerateStringOverloads)
public void setTitle(CharSequence text) {

}
```

If this is used the parameter type _must_ be `CharSequence`.

The generated model will have the following convenience methods for getting and setting the text:
```java 
  // The getter requires a context to resolve string resources
  public CharSequence getTitle(Context context) {
    ...
  }

  public TestViewModel_ title(CharSequence title) {
    ...
  }

  public TestViewModel_ title(@StringRes int stringRes) {
    ...
  }

  public TestViewModel_ title(@StringRes int stringRes, Object... formatArgs) {
    ...
  }

  public TestViewModel_ titleQuantityRes(@PluralsRes int pluralRes, int quantity,
      Object... formatArgs) {
    ...
  }
```

## Setter Comments
Any javadoc on a ModelProp method will be included on the generated setter on the view's model. Additionally, the model's setter will have javadoc that specifies whether the prop is required or optional, what the default value is, and a link to the view's setter method.

## Property Annotations
Any annotations included on a ModelProp setter will be included on the generated model's method. This may be helpful for annotations such as `@Nullable,` @DimenRes`, @FloatRange`, and other Android support library annotations.

## Optional and Default Values

## Excluding Props from Model State

## Recycling Views

## Base Models

## Layout Overloads

## Configuration