From our experience in Windows Phone development, invoke web service is quite complex. It is important to understand and manage many workflows in order to develop good applications such as a 404 error or a network issue. In order to ease the web services consumption, we have created the `M4MBaseWebServiceCaller` and the `M4MWebServiceCaller` that is an abstract implementation.

**Note : this class uses the RestSharp.Portable third party library**.

##How to use the your own web service caller

Here are the steps that you need to take:

* define a class which extends the `M4MWebServiceCaller` class available into the **WP8 module**;
* this class must implements the singleton pattern and implements the `Debug()` and `Error()` methods that are invoked in order to allow you to display logs into your app.

Here an implementation example : 

```csharp
public sealed class Services : M4MWebServiceCaller
{

  private const string URL_BASE = "http://mybaseuri.com";

  private static volatile Services instance;

  private static readonly object InstanceLock = new Object();

  public static Services Instance
  {
    get
    {
      if (instance == null)
      {
        lock (InstanceLock)
        {
          if (instance == null)
          {
            instance = new Services();
          }
        }
      }

      return instance;
    }
  }

  private Services()
    : base(Services.URL_BASE)
  {
  }

  protected override void Debug(string message)
  {
    if (Logger.Instance.IsDebugEnabled() == true)
    {
      Logger.Instance.Debug(message);
    }
  }

  protected override void Error(string message)
  {
    if (Logger.Instance.IsErrorEnabled() == true)
    {
      Logger.Instance.Error(message);
    }
  }

}
```

##The `M4MWebServiceCaller` interface methods
