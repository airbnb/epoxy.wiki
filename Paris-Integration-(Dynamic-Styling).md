If you use [Paris](https://github.com/airbnb/paris), Epoxy will include code on your generated models to allow you to dynamically style your view when you build a model.

## How it works
Epoxy recognizes custom views annotated with Paris's `@Styleable` annotation. If a Styleable view is used to create an Epoxy model then the generated model will additionally contain these methods:

```java
public ModelViewWithParisModel_ style(Style style) {
    assignedAttributes_epoxyGeneratedModel.set(1);
    onMutation();
    this.style = style;
    return this;
  }

  public ModelViewWithParisModel_ styleBuilder(StyleBuilderCallback<ModelViewWithParisStyleApplier.StyleBuilder> builderCallback) {
    ModelViewWithParisStyleApplier.StyleBuilder builder = new ModelViewWithParisStyleApplier.StyleBuilder();
    builderCallback.buildStyle(builder.addDefault());
    return style(builder.build());
  }
```

These methods allow you to either set an existing Paris `Style` object on the model, or provides a style builder that you can use to dynamically specify styling.

For example:
```kotlin
// Your custom view
@Styleable
@ModelView
class MyView : View

// Using the generated model
myViewModel {
  id("my view)
  styleBuilder {
       it.backgroundRes(R.color.white)
          .alpha(0.5f)
          .paddingBottomDp(12)
  }
}
      
```
