The Windows Phone `PhoneApplicationPage` life cycle is quite rich and complex. It is utterly important to understand and integrate it, in order to develop good applications. However, having to override the right methods on every `PhoneApplicationPage` is a bit tedious, especially when it comes to run code (typically, invoking web services) from a detached thread.

From our experience in Windows Phone development, we have identified a very usual pattern, and we have decided to capture it through a typical life cycle that has been implemented into our `M4MPhoneApplicationPage` component.

##The Life cycle

If you think of a `PhoneApplicationPage` life cycle, you may probably conclude that the way it is built and fulfilled is very often the same:

* you retrieve your navigation parameters through the `NavigationContext.QueryString` property ;
* you retrieve the necessary business objects ;
* once the business objects are available, you bind the widgets to the business objects, so that the entity graphical state reflects them ;
* sometimes, you need to update that binding . 

This pattern is not universal, but applies to a very vast majority of `PhoneApplicationPage`. The framework `M4MPhoneApplicationPage` component captures this pattern through callback methods which will be invoked at runtime.

The 4 previously described stages are successively:

* `LoadQueryString()`: this method is responsible for retrieving the navigation parameters;
* `ComputeViewModel()`: this method is responsible for getting the business objects which are handled by the entity. This method can be awaited so you can invoke it as an asynchronous method. It is allowed to throw a `M4MBusinessObjectUnavailableException` exception, to express that some of the business objects could not be loaded, and that the entity cannot recover from that status;
* `OnFullfillDisplayObjects()`: this method is responsible for binding a first time the widgets with the retrieved business objects. Typically, you can set the `DataContext` with you class that extends `M4MBaseViewModel` here;
* `Refresh()`: this method is responsible for refreshing your business objects and your UI. This method invokes the `RefreshViewModel()` method in which one you can update the business objects and the view model in order yo update the view. Once again, this method can be awaited so you can invoke it as an asynchronous method. It is allowed to throw a `M4MBusinessObjectUnavailableException` exception, to express that some of the business objects could not be loaded, and that the entity cannot recover from that status;

In addition to these 4 main stages you may also configure some class attributes... : 
* the boolean `isMVVMUsed` with the default value to `true` can be used in order to inbdicate if your `M4MPhoneApplicationPage` implementation uses the MVVM pattern or not;
* the boolean `isManagingProgressIndicatorItself` with the default value to `false` can be used in order to indicate if your `M4MPhoneApplicationPage` implementation uses a `ProgressIndicator` or not. If a a `ProgressIndicator` is used, it will be automatically set the visible or invisible according to the life cycle state.

... and implement other callbacks : 
* `RetrieveProgressIndicator()`: this method is responsible for retrieving the `ProgressIndicator` owned by the page in order to be managed automatically according to the `M4MPhoneApplicationPage` life cycle state;
* `SendPage()`: this method can be used in order to manage some analytics and tells to your tools that a page has been visited;
* `RetrieveMainContainer()`: this method is responsible for retrieving the main `Panel` of the page. It means the `Panel` in which one the data are displayed. This is necessary to automatically set it to visible when the `DataContext` of the page has been set;
* `RetrieveConnectivityContainer()`: this method is responsible for retrieving the connectivity `Panel` of the page. It means the `Panel` which will be display if the business objects cannot be retrieved because of a network issue. This is necessary to automatically set it to visible or invisible according to the `M4MPhoneApplicationPage` life cycle state;

Note that the `M4MPhoneApplicationPage` component manages the tombstoned state.

##A technico-functional workflow

When deriving from the framework `M4MPhoneApplicationPage` class, you just need to override the life cycle callbacks, and not the traditional `OnNavigatedTo`, `OnNavigatingFrom` and `OnNavigatedFrom` methods, even if you can still override them if necessary. This means that you just need to focus on the provided workflow. This workflow forces to structure in a systematic way your entity, and prompts the developer to focus on how splitting the responsibility of each key stage.

However, the previously described workflow is rather abstract and does not indicate how it integrates with the built-in `OnNavigatedTo`, `OnNavigatingFrom` and `OnNavigatedFrom` methods. During the entity first display, here is some detail about when those callbacks are being invoked:

    onRetrieveDisplayObjects() is invoked during the entity onCreate() method execution. This involves that this callback will be invoked only once during the entity entire life cycle ;
    onRetrieveBusinessObjects() is invoked after the entity onResume() method execution has started, necessarily after the previous onRetrieveDisplayObjects() has successfully returned ;
    onFulfillDisplayObjects() is invoked after the entity onResume() method execution has started, necessarily after the previous onRetrieveBusinessObjects() has successfully returned ;
    onSynchronizeDisplayObjects() is invoked after the entity onResume() method execution has started, necessarily after the previous onFulfillDisplayObjects() has successfully returned. 

This interface also enables to reload the entity through the refreshBusinessObjectsAndDisplay() method: this method invokes successively the entity onRetrieveBusinessObjects() and onSynchronizeDisplayObjects() methods.It is especially useful when the entity needs to be reloaded, and prevents from having to code a specific method for retrieving the business objects, and then update the display accordingly.
Technical implementation details

In the framework, the classes inheriting from that interface are responsible for respecting the hereby described workflow, just like the Smartable interface. Some extra care has been brought to those interface, so that they handle the potential exceptions through the ExceptionHandler, and that all background threads are taken from an internal efficient worker threads pool, just like in the SmartCommands. 