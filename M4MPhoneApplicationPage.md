The Windows Phone `PhoneApplicationPage` life cycle is quite rich and complex. It is utterly important to understand and integrate it, in order to develop good applications. However, having to override the right methods on every `PhoneApplicationPage` is a bit tedious, especially when it comes to run code (typically, invoking web services) from a detached thread.

From our experience in Windows Phone development, we have identified a very usual pattern, and we have decided to capture it through a typical life cycle that has been implemented into our `M4MPhoneApplicationPage` component.
 