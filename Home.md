## Usage

Create a virtualQ client by instantiating a VirtualQ class as follows:

```cs
        var apiKey = "YOUR-API-KEY";
        using (IVirtualQ client = new VirtualQ(apiKey))
        {
            // Rest of the code ...
        }
```

VirtualQ class inherits from IDisposable. If the VirtualQ client is not instantiated inside of a `using` block, the Dispose method must be called in order to release managed resources when the client is no longer used.

```cs
        client.Dispose();
```

IVirtualQ is the interface of the VirtualQ class and defines several properties that represent a handler that matches an end point in the API:

```cs
        ILinesHandler Lines { get; }
        ILineGroupsHandler LineGroups { get; }
        ICallerHandler Callers { get; }
```
<br>

## Configuration

You can provide additional information using the `VirtualQClientConfiguration` class as follows:

```cs
        VirtualQClientConfiguration configuration = new VirtualQClientConfiguration
        {
            ApiBaseAddress = "https://api.example.com"                   // Overrides the default API base Url
            Timeout = TimeSpan.FromMilliseconds(1500),                   // Sets Timeout to 1.5 seconds
        };

        var apiKey = "YOUR-API-KEY";
        using (IVirtualQ client = new VirtualQ(apiKey, configuration))
        {
            // Rest of the code ...
        }
```

> All properties in `VirtualQClientConfiguration` class are **optional**.

<br>

## Proxy

If credentials are needed for proxy configuration set them using the `WebProxy.Credentials` property as follows:

```cs
        string proxyAddress = "proxy.example.com";                  // Proxy URL or IP Address
        int proxyPort = 59784;                                      // Proxy port (optional)
        proxy = new WebProxy(proxyAddress, proxyPort)               // Sets proxy configuration using a WebProxy         
        string username = "USERNAME";
        string password = "PASSWORD";
        proxy.Credentials = new NetworkCredential(username, password);

        VirtualQClientConfiguration configuration = new VirtualQClientConfiguration
        {
            ProxyConfiguration = proxy                              // Sets proxy configuration using a WebProxy class
        };
```
For more information:
[TimeSpan](https://msdn.microsoft.com/en-us/library/system.timespan(v=vs.110).aspx),
[WebProxy](https://msdn.microsoft.com/en-us/library/system.net.webproxy(v=vs.110).aspx)

<br>

## Examples

All methods in the handler interfaces are asynchronous. Here are some examples on how to use them.

### ILinesHandler

`ILinesHandler` interface defines functionality that affects Lines API end point.

```cs
        Task<Result<bool>> IsVirtualQActive(long lineId);
```

Returns true if a line that matches the `lineId` parameter is active, otherwise  returns false.

```cs
        bool isVirtualQActive;
        long lineId = 3;

        var result = async client.Lines.IsVirtualQActive(lineId);

        if(result.RequestWasSuccessful) 
        {
            // You can collect the value returned by the API
            isVirtualQActive = result.Value;
        }
        else
        {
            // Something went wrong, verify the error object assigned to the Error property
            YourCustomErrorHandling(result.Error);
        }
```

### ILineGroupsHandler

`ILineGroupsHandler` interface defines functionality that affects Line Groups API end point.

```cs
        Task<Result> UpdateLineGroup(long lineGroupId, UpdateLineGroupParameters attributes);
```

Updates a Line Group that matches `lineGroupId` parameter with the information supplied in the `attributes` parameter. This method doesn't return a value from the API.

```cs
        long lineGroupIdToUpdate = 185;
        UpdateLineGroupParameters attributes = new UpdateLineGroupParameters
        {
            ServiceEwt = 300,
            ServiceCallersCount = 2,
            ServiceAverageTalkTime = 35,
            ServiceAgentsCount = 3,
            ServiceAgentList = new string[] { "A", "B", "C" }
        };

        Result result = async client.LineGroups.UpdateLineGroup(lineGroupIdToUpdate, attributes);

        if(!result.RequestWasSuccessful)
        {
            // Something went wrong, verify the error object assigned to the Error property
            YourCustomErrorHandling(result.Error);
        }
```
<br>