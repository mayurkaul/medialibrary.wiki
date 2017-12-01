# Adding ContentListener on MediaSet to detect change

You can attach a ```ContentListener``` object to the MediaSet object to know when it has loaded.

```java
mRootObject.addContentListener(new ContentListener() {
            @Override
            public void onContentDirty() {
                mAdapter.notifyDataSetChanged(); //probably notify your adapter about the change
            }
        });
```