# Basic

HNNativeEngine is the main interface interacting with HtmlNative. 
First, initiate HNativeEngine in your application. And don't forget to terminate when this application is shut down.

```java
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        // initiate the HNativeEngine
        HNativeEngine.init(this);
    }

    @Override
    public void onTerminate() {
        super.onTerminate();
        HNativeEngine.getInstance().destroy();
    }
```

Once you have start HNativeEngine, you can render HTML input stream into native view.

For example, in MainActivity.java, render HTML from asset:

```java
             HNativeEngine.getInstance().loadView(mActivity, mActivity.getAssets().open(fileName), new
                    HNativeEngine.OnHNViewLoaded() {

                @Override
                public void onViewLoaded(View v) {
                    // because the render process runs asynchronously, so don't forget the test the activity lifecycle.
                    if (mActivity != null && !mActivity.isDestroyed()) {
                        mActivity.setContentView(v);
                    }
                }

                @Override
                public void onError(Exception e) {
                    //called when an error happens.
                }

                @Override
                public void onHead(HNHead head) {
                    // This is called when render complete, in which you can retrive the information inside of the <head> tag, such as <title> or <meta> elements.
                    if (mActivity.getActionBar() != null) {
                        mActivity.getActionBar().setTitle(head.getTitle());
                    } else if (mActivity instanceof AppCompatActivity) {
                        if (((AppCompatActivity) mActivity).getSupportActionBar() != null) {
                            ((AppCompatActivity) mActivity).getSupportActionBar().setTitle(head
                                    .getTitle());
                        }
                    }
                }
            });
```

# ```<img src>```

HtmlNative will not request remote images supplied by ```src``` property of ```<img>``` by default, so you have to set an ```ImageViewAdapter``` to handle the image HTTP request yourself. You can use whatever third-party library to handle the image loading process.

Below is an example using Glide:

```java
        // call this inside your Application onCreate right after HNativeEngine.init();
        HNativeEngine.getInstance().setImageViewAdapter(new ImageViewAdapter() {
            @Override
            public void setImage(String src, final BackgroundViewDelegate imageView) {
                Glide.with(DemoApplication.this).load(src).asBitmap().into(new SimpleTarget<Bitmap>() {

                    @Override
                    public void onResourceReady(Bitmap resource, GlideAnimation<? super Bitmap>
                            glideAnimation) {
                        Log.d("GlideTest", "onResourceReady");
                        imageView.setBitmap(resource);
                    }
                });

            }
        });
```

# ```<a href>```

Similar to ```<img src>```, you can hook ```<a href>``` parameter when this element is clicked by setting a ```HrefLinkHandler```.

```java
        HNativeEngine.getInstance().setHrefLinkHandler(new HrefLinkHandler() {
            @Override
            public void onHref(String url, View view) {
                // when <a> with href is clicked, app will open browser to show this.
                Toast.makeText(DemoApplication.this, url, Toast.LENGTH_SHORT).show();

                Intent i = new Intent(Intent.ACTION_VIEW, Uri.parse(url));
                i.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                startActivity(i);
            }
        });
```