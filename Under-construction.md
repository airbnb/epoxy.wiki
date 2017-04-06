* [Overview](#overview)
* [Basic Usage](#basic-usage)
* [Sample App](#sample-app)

## Overview

## Basic Usage

Create a class that extends `EpoxyController` and implement `buildModels` to specify which models to add, and in what order.  Call `EpoxyController#getAdapter()` to get the backing adapter to add to your `RecyclerView`. Call `setData` on the controller whenever your data changes and you would like the models to be rebuilt.

Create `EpoxyModels` to specify how your data is bound to views. Epoxy will handle inflating your views and binding them to your models.

As an example, our `PhotoController` shows a header, a list of photos, and a loader (if more photos are being loaded). The controller's `setData(photos, loadingMore)` method is called whenever photos are loaded, which triggers a call to `buildModels` so models representing the state of the new data can be built. After models are rebuilt, Epoxy notifies the RecyclerView of any changes between the previous models and the new models. Epoxy manages creating new views and binding them to the corresponding model when necessary.

```java
public class PhotoController extends Typed2EpoxyController<List<Photo>, Boolean> {
    @AutoModel HeaderModel_ headerModel;
    @AutoModel LoaderModel_ loaderModel;

    @Override
    protected void buildModels(List<Photo> photos, Boolean loadingMore) {
      headerModel
          .title("My Photos")
          .addTo(this);

      for (Photo photo : photos) {
        add(new PhotoModel(photo));
      }

      loaderModel
          .addIf(loadingMore, this);
    }
  }
```

## Sample App
<p align="center">
<img alt="Sample app demo gif" src="https://github.com/airbnb/epoxy/raw/master/epoxy-sample/epoxy_sample_app.gif" width="200" height="354" />
</p>

[Check out the code](/epoxy-sample)
