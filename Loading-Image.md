You can load image from and MediaSet by doing the following:

```java
mfuture = mContext.getThreadPool().submit(item.requestImage(MediaItem.TYPE_THUMBNAIL), future -> mImage.post(() -> {
            mImage.setImageBitmap(future.get());
            mText.setText(item.getName());
        }));
```

Be sure to use the threadpool from From main Threadpool and not from the Android's threadpool that you instantiated in the Main Activity for better thread management.

You can either use ```MediaItem.TYPE_THUMBNAIL``` or ```MediaItem.TYPE_MICROTHUMBNAIL``` based on your requirement.