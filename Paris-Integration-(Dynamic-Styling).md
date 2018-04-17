If you use [Paris](https://github.com/airbnb/paris), Epoxy will generate additional code in you models to allow dynamically styling your view.

## How it works
Epoxy recognizes custom views annotated with Paris's `@Styleable` annotation. If a Styleable view is used to create an Epoxy model then the generated model will additionally contain these methods:

```java
public ModelViewWithParisModel_ style(Style style)

public ModelViewWithParisModel_ styleBuilder(StyleBuilderCallback builder)
```

These methods allow you to either set an existing Paris `Style` object on the model, or use a style builder to dynamically specify styling.

For example:
```java 
// Your custom view
@Styleable
@ModelView
class MyView extends View {
   // View code ommitted
}

// Using the generated model
new MyViewModel_()
  .id("my view)
  .styleBuilder { builder ->
       builder.backgroundRes(R.color.white)
          .alpha(0.5f)
          .paddingBottomDp(12)
  }
}   
```

Notice that no view holder or layout information needs to be provided to the `@ModelView` annotation. This is because Epoxy creates the view programmatically and styles it completely with Paris.

## Linking Styles
If the view has any [styles linked](https://github.com/airbnb/paris/wiki/Custom-Views#linking-styles-to-custom-views) to it, Epoxy also generates helpers for those.

For example:
```java 
@Styleable
@ModelView
class MyView extends View {
   
   // For styles defined in XML
   @Style static final int RED_STYLE = R.style.MyView_Red;

    // For styles defined programmatically
    @Style
    static void greenStyle(MyViewStyleApplier.StyleBuilder builder) {
        builder.background(R.color.green);
    }
}

// Using the linked red style
new MyViewModel_()
  .withRedStyle()

// Using the linked green style
new MyViewModel_()
  .withGreenStyle()
```