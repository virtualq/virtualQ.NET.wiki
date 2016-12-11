## Usage

Create a virtualQ client by instantiating a VirtualQ class as follows:

```cs
        var apiKey = "YOUR-API-KEY";
        using (IVirtualQ client = new VirtualQ(apiKey))
        {
            // Rest of the code ...
        }
```

You can provide additional information to set up a proxy or time out configuration using the `VirtualQClientConfiguration` class as folows:

```cs
        string proxyAddress = "XXXXXXXXX"; // Proxy's URL or IP Address
        int proxyPort = 59784; // Proxy's port (optional)
        VirtualQClientConfiguration configuration = new VirtualQClientConfiguration
        {
            ApiBaseAddress = "https://api.example.com" // Overrides the default API base Url
            Timeout = TimeSpan.FromMilliseconds(1500), // Sets Timeout to 1.5 seconds
            ProxyConfiguration = new WebProxy(proxyAddress, proxyPort)        // Sets proxy configuration using a WebProxy class
        };

        var apiKey = "YOUR-API-KEY";
        using (IVirtualQ client = new VirtualQ(apiKey, configuration))
        {
            // Rest of the code ...
        }
```

If credentials are needed for proxy configuration set them using the `WebProxy.Credentials` property as follows:

```cs
        string proxyAddress = "XXXXXXXXX"; // Proxy's URL or IP Address
        WebProxy proxy = new WebProxy(proxyAddress);
        string username = "YYYYYYYY";
        string password = "ZZZZZZZZ";
        proxy.Credentials = new NetworkCredential(username, password);
        VirtualQClientConfiguration configuration = new VirtualQClientConfiguration
        {
            ProxyConfiguration = new WebProxy(proxyAddress, proxyPort)        // Sets proxy configuration using a WebProxy class
        };
```

> All properties in `VirtualQClientConfiguration` class are optional.

For more information:
[TimeSpan](https://msdn.microsoft.com/en-us/library/system.timespan(v=vs.110).aspx),
[WebProxy](https://msdn.microsoft.com/en-us/library/system.net.webproxy(v=vs.110).aspx)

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