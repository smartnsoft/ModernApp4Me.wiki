From our experience in Windows Phone development, invoke web service is quite complex. It is important to understand and manage many workflows in order to develop good applications such as a 404 error or a network issue. In order to ease the web services consumption, we have created the `M4MBaseWebServiceCaller` and the `M4MWebServiceCaller` that is an abstract implementation.

**Note : this class uses the RestSharp.Portable third party library**.

## How to use the your own web service caller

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

## The `M4MWebServiceCaller` interface methods

This component exposes 4 methods :

* `ExecuteHttpRequest`: this method executes a HTTP request and returns the data as a byte array. If after the first call, the HTTP status code of the response is not OK, it will automatically try to perform the HTTP request a second time. If the HTTP status code is not OK again, the method `OnHttpStatusCodeNotOk()` is invoked.
* `OnHttpStatusCodeNotOk`: this method analyses the HTTP status code in order to throw a best Exception. If the HTTP status code is NotFound and the device does not have an internet access, a `M4MConnectivityException` is thrown. Otherwise, a `M4MCallException` is thrown.
* `Debug`: this method has to be implemented in your own web service caller implementation. It is invoked in order to display debug messages.
* `Error`: this method has to be implemented in your own web service caller implementation. It is invoked in order to display error messages.

## Consume a web service method

For each web service method you would like to consume, you have to extend the `M4MBackedWSUriStringParser` class that extends the `M4MBaseBackedWSUriStringParser` class.

These generic classes have to been configure with :
* `TResult` that is the business object the web service method returns;
* `TParameter` that is the parameters (`string`, `int`, `List`, etc.) using in your request (such as GET or POST parameters);
* `TWebServiceCaller` that is your web service caller implementation.

This component has 1 property. It is the `WebServiceCaller` that should be an instance of your own web service caller. It will be used in order to invoke the `ExecuteHttpRequest()` method.

This component exposes 4 methods :

* `ComputeRestRequest`: this method should be implemented in order to configure the HTTP request. it should return an instance of a `RestRequest`;
* `Parse`: this method is invoked when the HTTP request has been performed and has for parameter the raw response as a bytes array;
* `DeserializeObject`: this method has a default implementation that transforms the a bytes array into a business object `TResult`;
* `GetValue`: this method should be invoked in order to perform the HTTP request;
* `GetRetentionValue`: this method should be invoked in order to perform the HTTP request if data are not into the cache.

Here an example :

```csharp
public sealed class WeatherBackedWSUriStreamParser : M4MBackedWSUriStringParser<Weather, string, Services>
{

  protected override RestRequest ComputeRestRequest(string parameter)
  {
    var request = new RestRequest("forecast?q={q}&mode=json", HttpMethod.Get);
    request.AddUrlSegment("q", parameter);
        
    return request;
  }

  protected override Weather Parse(byte[] response)
  {
    return DeserializeObject(response);
  }
}
```

Here a full example of the a web service caller implementation:

```csharp
public sealed class Services : M4MWebServiceCaller
{

  public sealed class WeatherBackedWSUriStreamParser : M4MBackedWSUriStringParser<Weather, string, Services>
  {

    protected override RestRequest ComputeRestRequest(string parameter)
    {
      var request = new RestRequest("forecast?q={q}&mode=json", HttpMethod.Get);
      request.AddUrlSegment("q", parameter);
          
      return request;
    }

    protected override Weather Parse(byte[] response)
    {
      return DeserializeObject(response);
    }
  }

  private const string URL_BASE = "http://api.openweathermap.org/data/2.5";

  private static volatile Services instance;

  private static readonly object InstanceLock = new Object();

  private readonly WeatherBackedWSUriStreamParser weatherParser;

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
    weatherParser = new WeatherBackedWSUriStreamParser() { WebServiceCaller = this };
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

  public async Task<Weather> GetWeather(string city)
  {
    return await weatherParser.GetValue(city);
  }

  public async Task<Weather> GetRetentionWeather(string city)
  {
    return await weatherParser.GetRetentionValue(true, DateTime.Now.AddMinutes(10), city);
  }

}
```