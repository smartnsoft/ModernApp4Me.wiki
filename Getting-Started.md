## Introduction

In order to integrate the framework to your application, you need add it as a NuGet dependencies.

If you do not have access to the source code, please refer to the documentation available on the `doc` directory of each module.

## Configuration of the `Application`

The very thing you should do when designing an application powered by ModernApp4Me is to declare and configure some elements of the framework into the `App.xaml.cs` of your project app such as : 

* the [`M4MExceptionHandlers`](https://github.com/smartnsoft/ModernApp4Me/wiki/M4MExceptionHandlers)
* the [`M4MBitmapDownloader`](https://github.com/smartnsoft/ModernApp4Me/wiki/M4MBitmapDownloader)
* the [`M4MMemoryProfiler`](https://github.com/smartnsoft/ModernApp4Me/wiki/M4MMemoryProfiler)

## Derive from the `M4MPhoneApplicationPage`

The Windows Phone `PhoneApplicationPage` life cycle is quite rich and complex. It is utterly important to understand and integrate it, in order to develop good applications. However, having to override the right methods on every `PhoneApplicationPage` is a bit tedious, especially when it comes to run code (typically, invoking web services) from a detached thread.

From our experience in Windows Phone development, we have identified a very usual pattern, and we have decided to capture it through a typical life cycle that has been implemented into our [`M4MPhoneApplicationPage`](https://github.com/smartnsoft/ModernApp4Me/wiki/M4MPhoneApplicationPage) component. Read the dedicated wiki page in order to understand how it works. 

## Easing the web services consumption

From our experience in Windows Phone development, invoke web service is quite complex. It is important to understand and manage many workflows in order to develop good applications such as a 404 error or a network issue. In order to ease the web services consumption, we have created the `M4MBaseWebServiceCaller` and the `M4MWebServiceCaller` that is an abstract implementation. Please read the dedicated [wiki page](https://github.com/smartnsoft/ModernApp4Me/wiki/M4MBaseWebServiceCaller) in order to understand how these class work. 

## Miscellaneous

* Persistence
* Tile
* Media
* Metadata
* Converter
* Template selector
* Resolution Image Helper