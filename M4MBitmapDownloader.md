Many Windows Phone applications do not embed all graphical resources inside the .xap installation package, and need to download efficiently dynamically bitmaps from Internet. Moreover, most of the time, those bitmaps need to be persisted locally, in order to prevent to download them every time they need to be displayed.

We have designed the `M4MBitmapDownloader` component, based on the Andreas Saudemont's work into his [Kawagoe Toolkit](https://kawagoe.codeplex.com/), which is both efficient and flexible.

##How to use the `M4MBitmapDownloader` component

Here are the steps that you need to take:

Set up the `M4MBitmapDownloader` static configuration property which is a `BitmapDownloaderConfiguration`  with : 
* a `BitmapDownloaderType` which is an enumeration. Choose `SystemImageCache` in order to use the default cache system and `PersistentImageCache` in order to use a persistent cache system;
* a name which is a `string`;
* an expiration delay which is a `TimeSpan` in order to configure the retention delay of the bitmaps;
* a memory cache capacity which is an `int` in order to configure the number of images you would like to keep in memory.

A typical location where to tune those parameters is the `Launching` method of your `Application`.

The component will handle everything for you, and in particular, if the bitmap is already in memory, no HTTP request will be performed.

##The `M4MBitmapDownloader` interface methods

This component exposes 2 methods. The AnalyseException method you be invoked manually by the developer. This method will invoke 2 other methods when exceptions are raised:

Running a synchronous BitmapDownloader.get() job

If, for some reason like automatically downloading some content for further off-line access, you need to download a bitmap in a synchronous way, the BitmapDownloader component offers an alternate get() method for running that job, which takes two boolean first arguments:

    isPreBlocking: this flag indicates whether the first command of the job should be performed from the calling thread ;
    isDownloadBlocking: this flag indicates whether the second command of the job, if any, should executer in the same thread as the calling job thread. 

    If you invoke the get(true, true, null, ...) job, you are ensured that the whole download and binding job is done from the current thread, and this enables to pre-fetch the bitmap, and have it available in the cache (persistence and/or memory). 

##Conclusion

In a stressed environment, it is important that the component behaves properly, and we have done our best to handle this situation properly. The component takes great care about:

* optimization: invoking many times that component, and especially for the same View for different URLs or for the same URL, should not incur useless operations, like retrieving the actual bitmap from the persistence, from the Internet, like binding the bitmap to the view ;
* end-user experience: no matter how the end-user interacts with the User Interface, his screen should be always as much as possible up-to-date regarding the displayed images.