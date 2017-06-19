_(Added In 2.1.0 Release)_

Epoxy supports Android data binding layouts via the `DataBindingEpoxyModel` class. This class can be subclassed manually or you can let Epoxy automatically create a model for each of your data binding layouts. Data binding models can then be used in an `EpoxyController` like any other model.

To enable data binding support, add the epoxy databinding module as a dependency:
```
dependencies {
  compile 'com.airbnb.android:epoxy-databinding:2.2.0' // (or latest Epoxy version)
}
```

Also make sure to enable Android data binding in your `build.gradle` file.
```
android {
  dataBinding {
    enabled = true
  }
}
```

## Automatic Model Generation

Epoxy can generate a subclass of `DataBindingEpoxyModel` for each of your data binding layouts. Simply declare which layouts you want models created for by creating a `package-info.java` file and annotating it with `EpoxyDataBindingLayouts`. Then include your layout file names in the annotation.

For example,
```java
@EpoxyDataBindingLayouts({R.layout.header_view})
package com.example.package;
```

A model named `HeaderViewBindingModel_` will be created in the same package as the package-info.java file. This model will have a setter for each of the variables in the layout, and each variable will be bound when the model is bound. This model incorporates diffing, so that if the model is changed only the changed variables are rebound. In other aspects the generated model works just like a normal EpoxyModel.

The generated model name is created by camel casing the layout file name and appending `BindingModel_`. The layouts must not specify a custom data binding class name or package via the `class="com.example.CustomClassName"` override in the layout xml.

## Custom Data Binding Models

You may also subclass `DataBindingEpoxyModel` directly if you want to handle binding manually, although this should rarely be needed.

You can create a simple model like this:
```java
@EpoxyModelClass(layout = R.layout.model_button)
public abstract class ButtonModel extends DataBindingEpoxyModel {
  @EpoxyAttribute @StringRes int textRes;
  @EpoxyAttribute(DoNotHash) OnClickListener clickListener;

  @Override
  protected void setDataBindingVariables(ViewDataBinding binding) {
    binding.setVariable(BR.textRes, textRes);
    binding.setVariable(BR.clickListener, clickListener);  }
  }
```

The `setDataBindingVariables` method will be called when the model is bound, giving you a chance to bind your data to the view. Alternatively you can leave the `setDataBindingVariables` method unimplemented and Epoxy will include a default implementation for you that binds each EpoxyAttribute field to a variable of the same name. 

This simplies the model to just:
```java
@EpoxyModelClass(layout = R.layout.model_button)
public abstract class ButtonModel extends DataBindingEpoxyModel {
  @EpoxyAttribute @StringRes int textRes;
  @EpoxyAttribute(DoNotHash) OnClickListener clickListener;
}
```

In this case the generated implementation of `setDataBindingVariables` would be exactly the same as implemented earlier. The generated code will also include a `setDataBindingVariables` implementation that only updates a variable if it changed from the previously bound model.

For example:
```java
@Override
  protected void setDataBindingVariables(ViewDataBinding binding, EpoxyModel previousModel) {
    ButtonModel_ that = (ButtonModel_) previousModel;
    if (textRes != that.textRes) {
      binding.setVariable(BR.textRes, textRes);
    }
    if ((clickListener == null) != (that.clickListener == null)) {
      binding.setVariable(BR.clickListener, clickListener);
    }
  }
```

