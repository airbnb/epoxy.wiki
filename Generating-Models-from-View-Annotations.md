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