As you probably know, a lot of of Windows phone devices have low-memory profile. It means that these phones have no more than 512 MB of memory. To maintain a quality app experience on all phones you should always limit your app memory limit to 150 MB and avoid to throw `OutofMemoryException `.

In order to profile your app  memory usage and be sure that you do not use more than 150 MB during the development, the ModernApp4Me framework comes with a `M4MMemoryProfiler` which is available into the **WP8 module**. It has been designed for enabling to monitor your application memory usage and display the information as a log into the debugger every 2 seconds.

## How to set up a `M4MMemoryProfiler`

In order to benefit from the `M4MMemoryProfiler` component, you need to take the following steps:

* define a class which extends the `M4MMemoryProfiler`;
* setup this class in the `Launching` method of your `Application` or wherever you want;

The `M4MMemoryProfiler` cannot be personalize yet and invokes the method `WriteReport` every 2 seconds. This method receives a `string` that can be stored into a file, sent to a server, displayed into the debugger, or whatever your want.

##Activation of the `M4MMemoryProfiler`

If you have setup a `M4MMemoryProfiler`, you should invoke the `BeginRecording` in order to start the profiler and display the appropriate message.

## The `M4MMemoryProfiler` interface methods

This component exposes 2 methods. The `BeginRecording` method you be invoked manually by the developer. This method will invoke another method every 2 seconds :

* `WriteReport`: in order to manage the report;
 
## Conclusion

With the `M4MMemoryProfiler` component, you can monitoring the memory usages of your application and be sure that low-memory devices can run it.