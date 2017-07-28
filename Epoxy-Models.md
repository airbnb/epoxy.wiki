* [Overview](#overview)
* [Model IDs](#model-ids)
* [Model State](#model-state)
* [Binding Models](#binding-models)
* [Change Payloads](#payloads)
* [Specifying Layouts](#specifying-layouts)
* [Generating Models via Annotations](#annotations)
* [Using Kotlin](#using-kotlin)
* [Using View Holders](#view-holders)
* [Programmatic Views](#programmatic-views)
* [Click Listeners](#click-listeners)
* [Grouping Models](#grouping-models)

## Overview
Epoxy uses `EpoxyModel` objects to know which views to display and how to bind data to them. This is similar to the popular ViewModel pattern. You should subclass `EpoxyModel` to specify what layout your model uses and how to bind data to that view.

For example, the `PhotoModel` from the [Basic Usage](https://github.com/airbnb/epoxy/wiki#basic-usage) example might look like this:

```java
public class PhotoModel extends EpoxyModel<PhotoView> {
  private final Photo photo;

  public PhotoModel(Photo photo) {
    this.photo = photo;
    id(photo.getId());
  }

  @LayoutRes
  public int getDefaultLayout() {
    return R.layout.view_model_photo;
  }

  @Override
  public void bind(PhotoView photoView) {
    photoView.setUrl(photo.getUrl());
  }

  @Override
  public void unbind(PhotoView photoView) {
    photoView.clear();
  }
}
```

In this case the `PhotoModel` is typed with `PhotoView`, so the `getDefaultLayout()` method must return a layout resource that will inflate into a `PhotoView`. The file `R.layout.view_model_photo` might look like this

```xml
<?xml version="1.0" encoding="utf-8"?>
<PhotoView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="120dp"
    android:padding="16dp" />
```

Epoxy works well with custom views - in this pattern the model holds the data and passes it to the view, the layout file describes which view to use and how to style it, and the view itself handles displaying the data. Alternatively, you can opt to [use the view holder pattern](#view-holders).

Models also allow you to control other aspects of the view, such as the span size, id, saved state, and whether the view should be shown. Those aspects of models are described in detail below.

## Model IDs

The RecyclerView concept of stable ideas is built into Epoxy, meaning each EpoxyModel should have a unique id to identify it. This allows features such as diffing and saved state.

Models are assigned ids via the `EpoxyModel#id(long)` method. This id value would generally come from a POJO's database entry.

However, there are many cases where an EpoxyModel is not backed by a database object and doesn't have a clearly assignable id. In these cases you may use a string as a model's id via `EpoxyModel#id(String)`. Alternatively, if you have EpoxyModel's represented by POJO's from different database tables there is a risk of colliding ids. If that is a concern you may use a string to namespace the id with `EpoxyModel#id(String, long)`. A last option is using multiple numbers to identify your model with `EpoxyModel#id(long, long)` or `EpoxyModel#id(Number...)`. 

These alternative options are hashed into a 64 bit long to create an id for you. The downside to this approach is that, since the id is computed via a hash, there is the chance for id collisions which will cause an error. However, since a 64 bit hash is used the chance of a collision is extremely small. Assuming an even spread of hashcodes, and several hundred models in the adapter, there would be roughly [1 in 100 trillion chance of a collision](http://preshing.com/20110504/hash-collision-probabilities/). To protected against collisions, EpoxyController supports fallback behavior when [duplicates are detected](https://github.com/airbnb/epoxy/wiki/Epoxy-Controller#filtering-duplicates).

### Automatic ids in EpoxyController
For models that represent static content (such as a header or loader) you can use the [AutoModel annotation](https://github.com/airbnb/epoxy/wiki/Epoxy-Controller#automodels) with the EpoxyController to automatically generate a unique id for you.

## Model State
A model's state is determined by its `equals` and `hashCode` implementations. This state is used to determine when a model has changed so Epoxy can rebind the model and update the view. Each model should correctly implement `equals` and `hashCode` so changes in its data can be detected. To avoid implementing these manually you can use [generated models](https://github.com/airbnb/epoxy/wiki/Epoxy-Models#annotations). 

## Binding Models
Epoxy uses the layout resource id provided by `EpoxyModel#getLayout()` to create a view for that model. When `RecyclerView.Adapter#onBindViewHolder(ViewHolder holder, int position)` is called, Epoxy looks up the model at the given position and calls `EpoxyModel#bind(View)` with the inflated view. You may override this bind call in your model to update the view with whatever data you have set in your model.

Note, if you are [using view holders](#view-holders) then this process is slightly different. Instead, the adapter will pass the inflated view to your view holder and the view holder will be bound to the model.

When the view is recycled, Epoxy will call `EpoxyModel#unbind(View)`, giving you a chance to release any resources associated with the view. This is a good opportunity to clear the view of large or expensive data such as bitmaps.

Since RecyclerView reuses views when possible, a view may be bound multiple times, without `unbind` necessarily being called in between. You should make sure that your usage of `EpoxyModel#bind(View)` completely updates the view according to the data in your model.

Generated models have an `onBind` method added to them, which you can use when building your models to register a callback for when the model is bound to a view. Similarly, `onUnbind` can be used for an unbind callback.

### Change Payloads
RecyclerView uses payloads to describe partial updates to a ViewHolder, so if the view is already on screen it can efficiently update itself if only part of it changed.

If you are using automatically generated models from `@ModelView` annotations on views, or from databinding, then payloads are automatically handled for you (but only if you use them with EpoxyController). Any time a property on a model changes Epoxy will generate a payload for it and update only that prop on the view.

If you have manually created models you can parse payloads manually. The process differs for controllers and adapters.

**Epoxy Controller**
If the model is used in an EpoxyController, the diffing algorithm will automatically include a payload when a model changes. This payload will be handled by Epoxy and passed to the new model in the `EpoxyModel#bind(T view, EpoxyModel<?> previouslyBoundModel)` method. This allows a model to see the state of the previously bound model so it knows exactly what data changed and can update the view more efficiently.

**Epoxy Adapter**
If the recycler view provided a non empty list of payloads with `onBindViewHolder(ViewHolder holder, int position, List<Object> payloads)`, then `EpoxyModel#bind(View, List<Object>)` will be called instead so that the model can be optimized to rebind according to what changed. This can help you prevent unnecessary layout changes if only part of the view changed. This will only happen in the EpoxyAdapter.

## Specifying Layouts

The only method that an `EpoxyModel` must implement is `getDefaultLayout`. This method specifies what layout resource should be used by the adapter when creating a view holder for that model. The layout resource id also acts as the view type for the `EpoxyModel`, so that views sharing a layout can be recycled. The type of View inflated by the layout resource should be the parameterized type of the `EpoxyModel`, so that the proper View type is passed to the model's `bind` method.

If you want to dynamically change which layout is used for your model you can call `EpoxyModel#layout(layoutRes)` with the new layout id. This allows you to easily change the style of the view, such as size, padding, etc.

## <a name="annotations"/>Generating Models via Annotations

You can reduce boilerplate in your model classes by using the `EpoxyModelClass` and `EpoxyAttribute` annotations to generate a subclass of your model.

For example, you may set up a model like this:

```java
@EpoxyModelClass(layout = R.layout.view_model_header)
public abstract class HeaderModel extends EpoxyModel<HeaderView> {
  @EpoxyAttribute String title;
  @EpoxyAttribute String subtitle;
  @EpoxyAttribute(DoNotHash) View.OnClickListener clickListener;

  @Override
  public void bind(HeaderView view) {
    view.setTitle(title);
    view.setSubtitle(subtitle);
    view.setOnClickListener(clickListener);
  }
}
```

A `HeaderModel_.java` class will be generated that subclasses HeaderModel, and you would use the generated class directly.

```java
models.add(new HeaderModel_()
    .title("My title")
    .subtitle("My subtitle")
    .clickListener(headerClickListener);
```

The generated class will always be the name of the original class with an underscore appended at the end.

A class will be generated if a model class has either a `EpoxyModelClass` annotation, and/or at least one field annotated with `EpoxyAttribute`. There are cases where you may want only one of these annotations, or both.

These annotations are optional, but are highly recommended for simplifying your models.

#### EpoxyAttribute

Annotate fields in your model with `EpoxyAttribute` to have a getter and setter generated for them. In addition, all fields annotated with `EpoxyAttribute` will be aggregated to create the following methods:

1. equals
2. hashCode
3. toString
4. reset (resets each annotated field to its default value)

This is especially useful when using [automatic diffing](https://github.com/airbnb/epoxy/wiki/Diffing) so you don't have to manually write a `hashCode` implementation.

The setters return the model so that they can be chained in a builder style.

Sometimes, you may not want an annotated field to be included in your hashCode method. A common case is a callback as an anonymous class that changes each time the model is created; in this situation its function is the same and does not represent a state change in the model. Add `hash=false` to the annotation to tell Epoxy to not use that field's value when calculating hashCode. Instead, hashCode will use a boolean value of true or false depending on whether the field is null or non null. This way the field will only change the model's state if it changes between set and unset.

If a model class is subclassed from other models that also have EpoxyAttributes, the generated class will include all of the super classes' attributes.

The generated class will duplicate any constructors on the original model class.

The generated class will also duplicate any methods on super classes that have a return type of the model class. This allows those method calls to be chained along with methods on the generated class. `super` will be called in all of these generated methods, and the return type is changed to be the generated class.

If the model class is abstract, and only has `EpoxyAttribute` annotations, a generated class will not be created for it. In this case `EpoxyModelClass` will have to be used as well.

#### EpoxyModelClass

A model class annotated with `@EpoxyModelClass` will always have a subclass generated. There are several cases where it may be useful to use this alongside, or instead of, `EpoxyAttribute`.

1. `getDefaultLayout` may be left unimplemented and the default layout resource can instead be specified as a parameter to the `EpoxyModelClass` annotation. The generated model will include a `getDefaultLayout` implementation that returns that value.
  * **Note**: This works with library projects, but you'll need to use final layout values in the annotation. I recommend using Butterknife's gradle plugin to generate an R2 class to do this easily.

2. If you are using `EpoxyModelWithHolder` (see [Using View Holders](#view-holders)) you can leave the `createNewHolder` method unimplemented and the generated class will contain a default implementation that creates a new holder by calling a no argument constructor of the holder class.

3. Having your model class be abstract signals to other developers that the class should not be instantiated directly, and that the generated model should be used instead. This may prevent accidentally instantiating the base class instead of the generated class. For larger projects this can be a good pattern to establish for all models.

4. If a class does not have any `@EpoxyAttribute` annotations itself, but one of its super classes does, it would not normally have a class generated for it. Using `@EpoxyModelClass` on the subclass is the only way to generate a model in that case.

## Using Kotlin

You can write EpoxyModel classes in Kotlin very similarly to Java. Since Kotlin automatically creates a setter method for each `var`, the generated EpoxyModel code  will use the generated setter instead of trying to access the `var` directly.

```kotlin
@EpoxyModelClass(layout = R.layout.layout_foo)
abstract class BookModel : EpoxyModel<FooView>() {
    @EpoxyAttribute var stringValue: String = ""
    @EpoxyAttribute var boolValue: Boolean = false
}
```

Also make sure to add `apply plugin: 'kotlin-kapt'` to your build.gradle file.

## <a name="view-holders"/>Using View Holders

The [overview](#overview) describes how views are bound to a model. This works well if you use custom views, but for simpler views it can be more convenient to use the traditional view holder pattern.

To get started, first create a view holder class that extends `EpoxyHolder`.

Then, have your model extend `EpoxyModelWithHolder` instead of the normal `EpoxyModel`. Your model class should be typed with your view holder type instead of the view type.

Your model must implement `createNewHolder()` to create a new view holder. This will be called by the adapter when a new view holder is needed. The layout resource provided by your model's `getDefaultLayout()` method will be inflated and passed to your view holder when it is created.

Here is an example from the [sample app](https://github.com/airbnb/epoxy/tree/master/epoxy-sample/src/main/java/com/airbnb/epoxy):

```java
public class ButtonModel extends EpoxyModelWithHolder<ButtonHolder> {
  @EpoxyAttribute @StringRes int text;
  @EpoxyAttribute OnClickListener clickListener;

  @Override
  protected int getDefaultLayout() {
    return R.layout.model_button;
  }

  @Override
  public void bind(ButtonHolder holder) {
    holder.button.setText(text);
    holder.button.setOnClickListener(clickListener);
  }

  @Override
  protected ButtonHolder createNewHolder() {
    return new ButtonHolder();
  }

  static class ButtonHolder extends EpoxyHolder {
    @BindView(R.id.button) Button button;

    @Override
    protected void bindView(View itemView) {
      ButterKnife.bind(this, itemView);
    }
  }
}
```

Alternatively you can allow Epoxy's annotation processor to generate the `createNewHolder` method for you, reducing the boilerplate in your model.

Just leave your model class abstract, annotate it with `@EpoxyClassModel` (see [Generating Helper Classes For Models](#annotations)), and don't implement `createNewHolder`. A subclass will be generated that implements the method for you. This implementation will create a new instance of your Holder class by calling the no argument constructor, which is the same as what is implemented manually in the example above.

Another helpful pattern is to create a base Holder class that all view holders in your app can extend. Your base class can use [ButterKnife](https://github.com/JakeWharton/butterknife) to bind its view so that subclasses don't explicitly need to.

For example your base class may look like this:

```java
public abstract class BaseEpoxyHolder extends EpoxyHolder {
  @CallSuper
  @Override
  protected void bindView(View itemView) {
    ButterKnife.bind(this, itemView);
  }
}
```

Applying these two patterns helps shorten our example model to just:

```java
@EpoxyModelClass(layout = R.layout.model_button)
public abstract class ButtonModel extends EpoxyModelWithHolder<ButtonHolder> {
  @EpoxyAttribute @StringRes int text;
  @EpoxyAttribute OnClickListener clickListener;

  @Override
  public void bind(ButtonHolder holder) {
    holder.button.setText(text);
    holder.button.setOnClickListener(clickListener);
  }

  static class ButtonHolder extends BaseEpoxyHolder {
    @BindView(R.id.button) Button button;
  }
}
```
## Programmatic Views
The base EpoxyModel expects views to be created by inflating an xml layout resource. If you prefer to not use layout resources you can create your views programmatically by subclassing `EpoxyModelWithView`.

For example, this model creates and uses a TextView:
```java
class TextModel extends EpoxyModelWithView<TextView> {
  @Override
  protected TextView buildView(ViewGroup parent) {
    // Modify layout params or other settings here
    return new TextView(parent.getContext(), null);
  }
}
```

The `buildView` method implementation must create a new instance of the view. For normal models Epoxy uses the layout resource as the model's view type. Since that is unavailable for these models, Epoxy generates a unique view type to use for all models of a class. For example, all TextModel instances would have the same view type. This should work for most cases, but you can override `getViewType` to set a manual view type if desired.

## Click Listeners
If an model annotates a `View.OnClickListener` field with `@EpoxyAttribute` then the generated model will include an additional, overloaded method for that click listener. The overloaded method will take a `OnModelClickListener` parameter.

This listener is typed with two parameters: the model's type and the model's view type. Implementations must implement `void onClick(T model, V parentView, View clickedView, int position)`. This callback gives you the model whose view was clicked, the top level view (or view holder if you are using EpoxyModelWithHolder), the view that received the clicked, and the position of the model in the adapter.

You should use the position provided by this listener instead of saving a reference to the model's position when it was added to the adapter/controller. This is because if the model is moved RecyclerView does an optimization to not rebind the new model since it knows the data did not change. This also means that the model returned by `onClick` is not necessarily the most recently created model, if the model did not need to be rebound to the view.

## Grouping Models
`EpoxyModelGroup` is an EpoxyModel that groups other models. It allows you to arbitrarily combine other models into whatever layout configurations you like. The model group is defined by two things:
1. A list of models to use in the group.
2. A layout resource that defines the ViewGroup to add the models to, and how to arrange the models.

`EpoxyModelGroup` can be subclassed, or you can create a new instance of `EpoxyModelGroup` directly and pass the models and layout resource to its constructor.

The layout must have a viewgroup as its top level view; it determines how the view of each model is laid out. There are two ways to specify this:

1. Leave the viewgroup empty. The view for each model will be inflated and added in order. This
works fine if you don't need to include any other views, your model views don't need their layout
params changed, and your views don't need ids (eg for saving state).

For example, if the layout looked like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"/>
```

Then any models in the list would have their views created and added in order. The result would be a horizontal linear layout containing all the models' views.

2. Include a `ViewStub` for each of the models in the list. There should be at least as
many view stubs as models. Extra stubs will be ignored. Each model will be inflated into a view
stub in order of the view stub's position in the view group. That is, the view group's children
will be iterated through in order. The first view stub found will be used for the first model in
the models list, the second view stub will be used for the second model, and so on. A depth first
recursive search through nested viewgroups is done to find these viewstubs.

For example we could use a more complicated layout like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal">

    <FrameLayout
        android:layout_width="64dp"
        android:layout_height="64dp"
        android:animateLayoutChanges="true">

       // The first model's view will be inserted here
        <ViewStub
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="top|left" />
       // The layout parameters set on this view stub 
       // will be transferred to the model's view by default

        // The second model's view will be inserted here
        <ViewStub
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="top|right" />


    </FrameLayout>

    // The third model's view will be inserted here
    <ViewStub
        android:layout_width="match_parent"
        android:layout_height="120dp"
        android:inflatedId="@+id/recycler_view" />
   // We set an inflatedId here so the model's view will 
   // have this id. This allows the model's view to have its 
   // state saved (eg scroll position for this nested RecyclerView) 

</LinearLayout>
```

The layout can be of any ViewGroup subclass, and can have arbitrary other child views besides the
view stubs. It can arrange the views and view stubs however is needed.

Any layout param options set on the view stubs will be transferred to the corresponding model
view by default. If you want a model to keep the layout params from it's own view you
can override `useViewStubLayoutParams(EpoxyModel, int)`

If you want to override the id used for a model's view you can set `
ViewStub#setInflatedId(int)` via xml. That id will be transferred over to the view taking that
stub's place. This is necessary if you want your model to save view state, since without this the
model's view won't have an id to associate the saved state with.

By default this model inherits the same id as the first model in the list. You can manually override the group's id if needed.

The same number of models must always be used for a given layout resource. This is because the
views are only created once and then the model view is recycled between groups with the same
layout. If you want to dynamically change what models are shown you can still include the model in the list but use `EpoxyModel#hide()` to have the associated view be set to GONE.