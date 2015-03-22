Version 3 includes breaking changes. To upgrade, you will need to make a few simple changes to your activities and subclasses.

### What's new

* Support for preview images, allowing a low resolution preview to be displayed and gestures to be enabled while base layer tiles of the full size image are loaded. This is useful for very big images (over 10,000px).

* Revised lifecycle events, so you can display a loading message until the base layer is fully loaded.

* A listener interface to allow activities to respond to lifecycle events and image loading errors.

* `ScaleImageView` has been merged into `SubsamplingScaleImageView`, which now supports display of large images with tiling, and small images without tiling or from a bitmap object.

### Migrating to version 3

**1)** Change the method for setting the image source.

| Old method | New method |
| ---------- | ---------- |
| `view.setImageAsset("map.png")` | `view.setImage(ImageSource.asset("map.png"))` |
| `view.setImageResource(R.drawable.map)` | `view.setImage(ImageSource.resource(R.drawable.map))` |
| `view.setImageUri("/sdcard/map.png")` | `view.setImage(ImageSource.uri("/sdcard/map.png"))` |
| `view.setImageBitmap(map)` | `view.setImage(ImageSource.bitmap(map))` |

**2)** Replace uses of `ScaleImageView` with `SubsamplingScaleImageView` and disable tiling if required. For example:

    SubsamplingScaleImageView view = (SubsamplingScaleImageView)findViewById(id.imageView);
    view.setImage(ImageSource.asset("map.png").tilingDisabled());
    
**3)** Replace uses of `isImageReady()` with `isReady()`.

**4)** In subclasses, replace overrides of `onImageReady()` with `onReady()`.