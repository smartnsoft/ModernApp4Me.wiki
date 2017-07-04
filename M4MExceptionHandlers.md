When it comes to exceptions in an Windows Phone application, it may become very tedious and cumbersome to systematically handle them properly. Very often, many developers end up in "swallowing" those exception silently, which is obviously a very bad thing, because it takes too much time to investigate for its cause and display the right user interface. However, the quality of a software significantly depends on the way exceptions are handled: good programmers know that, and they also know that handling properly exceptions takes time and prompts them to define consistent policies.

The typical case are exceptions raised due to bad network connectivity: every time a web service service is invoked, that kind of exception may be thrown, and if you want to provide a descent end-user experience, you ought to handle them properly, and not just ignoring them.

Windows phone offers that kind of feature natively through the following `EventHandler` : 
* `UnhandledException` from the `Application` class
* `NavigationFailed` from the `Frame` class.

The ModerApp4Me framework comes with a `M4MExceptionHandlers` class. It has been designed for enabling to centralize in a single place all exceptions thrown by an your application. Whatever the piece of code which causes the exception to be triggered, the `M4MExceptionHandlers` class will be invoked for letting you handle the exception and display a message to the user through a `MessageBox`. The main places where exceptions are thrown is while retrieving business objects, and running some code in a detached thread.

## How to set up a `M4MExceptionHandlers`

In order to benefit from the `M4MExceptionHandlers` component, you need to take the following steps:

* define a class which extends the `M4MExceptionHandlers` class, or use one of the already existing like the `M4MDefaultExceptionHandlers` which is available into the **WP8 module**;
* setup this class in the `Launching` method of your `Application`;

The `M4MExceptionHandlers` has one property that is a `M4Mi18N`. The `M4MDefaultExceptionHandlers` has one more property that is a `PhoneApplicationFrame`.

The `M4Mi18N` class is used to display messages in a i18ned way. It is just a place-holder for keeping a reference on the error messages strings. 

## Activation of the `M4MExceptionHandlers`

If you have setup a `M4MExceptionHandlers`, you should invoke the `AnalyseException` method from the `UnhandledException` method of your `Application` class and from the `NavigationFailed` method of the  `Frame` class in order to launch the analysis of the `Exception` and display the appropriate message.

## The `M4MExceptionHandlers` interface methods

This component exposes 3 methods. The `AnalyseException` method you be invoked manually by the developer. This method will invoke 2 other methods when exceptions are raised:

* `ShowConnectivityMessageBox`: if a `M4MConnectivityException` exception is thrown;
* `ShowMessageBox`: if a `M4MBusinessObjectUnavailableException` exception or another exception is thrown. 

## The `M4MDefaultExceptionHandlers`

This class is a first implementation of an exception handler which can be used out-of-the-box. You may derive to use it as is, or to derive from it. For every handled exception, it analyses it through its `AnalyseException` method. Please, take a look at the source code implementation, in order to tailor yours.

## Conclusion

With the `M4MExceptionHandlers` component, you can now centralize the way to handle all your application exceptions in one place. If you have integrated an error reporting system in your application, it is also a good place for logging to that system. 