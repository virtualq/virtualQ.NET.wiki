These methods are used by the call center to communicate with the virtualQ Service.

### Method Parameters

All optional parameters can be set to `null` value.

### Method Results
All method calls are asynchronous and return an object of type `Result` or `Result<T>`.

**Result**

Property  | Type    | Description
---------- | ------- | -----------
| `RequestWasSuccessful` | `bool`  | Overall result of the API call. True if the request was successful, otherwise false.  |
| `Error` | `ErrorResult`  | Contains the error information when `RequestWasSuccessful` is false.   |

**Result\<T\>**

Property  | Type    | Description
---------- | ------- | -----------
| `RequestWasSuccessful` | `bool`  | Overall result of the API call. True if the request was successful, otherwise false.  |
| `Error` | `ErrorResult`  | Contains the error information when `RequestWasSuccessful` is false.   |
| `Value` | `T`  | Value returned by the API call. If `RequestWasSuccessful` is false, `Value` should be ignored. The value's type is defined in each method's definition.  |

**ErrorResult**

Property  | Type    | Description
---------- | ------- | -----------
| `Status` | `int`  | Response error code.  |
| `Code` | `string`  | Code description.  |
| `Title` | `string`  | Error title.  |
| `Description` | `string`  | Error description.  |
   
---
<br>

## `VirtualQ.LineGroups`

### Update line information

Information about the service lines should be send to virtualQ in regular intervals (for example 1 / minute). This information is used to calculate the waiting time for callers. Waiting times are calculated on a per *Line Group* basis. Therefore the *Line Group ID* is needed to call this method. All properties in the parameter `attributes` are optional.

**Method Call**

```cs
    public async Task<Result> LineGroups.UpdateLineGroup(long lineGroupId, UpdateLineGroupParameters attributes)
```

**UpdateLineGroupParameters**

Property  | Type    | Description
---------- | ------- | -----------
| `ServiceEwt` | `Nullable<int>` | Estimated Waiting Time  |
| `ServiceCallersCount` | `Nullable<int>` | Number of callers in waiting field  |
| `ServiceAverageTalkTime` | `Nullable<int>` | Average Talk or Handling Time  |
| `ServiceAgentsCount` | `Nullable<int>`  | Number of Agents currently active  |
| `ServiceAgentList` | `IEnumerable<string>` | List of agent IDs for currently active agents |
| `ServiceOpen` | `Nullable<bool>` | Service currently open |

**API Request**

> http://docs.virtualq.io/#update-a-line-group
   
---
<br>

## `VirtualQ.Lines`

### Check if virtualQ is active
In order to offer virtualQ to callers in a service line, the call center should check if virtualQ is currently active for that line. virtualQ could be active or in-active for several reasons, for example the current expected waiting time, the number of agents present, or if the service is closed. The following method queries virtualQ about the state of the service.

**Method Call**

```cs
    public async Task<Result<bool>> Lines.IsVirtualQActive(long lineId)
```

**Response**

| Value | Description |
| ------------- | ------------- |
| `true`  | active  |
| `false`  | in-active |

**API Request**

> http://docs.virtualq.io/#show-a-line
  
---
<br>

## `VirtualQ.Callers`

### Line up a caller
When a caller decides to use virtualQ, the call center needs to "line up" the caller with virtualQ. For this purpose the _phone number_ and a _notification channel_ should be passed to virtualQ. Once lined up, the caller is registered with virtualQ and will be notified when up.

**Method Call**

```cs
    public async Task<Result> Callers.LineUpCaller(LineUpCallerParameters attributes)
```

**LineUpCallerParameters**

Property  | Type    | Description
---------- | ------- | -----------
**`LineId`**    | `long` | (Required) The ID of the line to join
**`Phone`**     | `string`  | (Required) The callers phone number including country code, e.q. `+40 171 1111 22 33`
**`Channel`**   | `string`  | (Required) A string describing if the waiter expects a `CallBack` or if he will receive a SMS and will `CallIn` again
**`Source`**     | `string`  | (Required) A string describing the source where the caller came from, e.q. `Widget`, `Phone`
`Lang`      | `string`  | A two letter language code, used when sending SMS to the waiter, e.q. `de`, `en`

**API Request**

> http://docs.virtualq.io/#create-a-waiter
  
---
<br>

### Verify a caller
A caller who has been notified by SMS will call again and served with the highest priority. However, in order to prevent misuse, the call center should verify with virtualQ if the caller is currently up.

**Method Call**

```cs
    public async Task<Result<bool>> Callers.VerifyCaller(CallerParameters attributes)
```

**CallerParameters**

Parameter  | Type    | Description
---------- | ------- | -----------
`LineId`    | `long`  | Line ID 
`Phone`    | `string`  | phone number of caller 


**Response**

| Value | Description |
| ------------- | ------------- |
| `true`  | valid call, serve with priority  |
| `false`  | in-valid call, transfer to waiting field |


**API Request**

> http://docs.virtualq.io/#list-waiters
  
---
<br>

### Notify that a caller has connected
After verification virtualQ should be notified that the caller has called in. This information will be displayed in interfaces to the caller (e.g. App, Web), and will be stored for reporting.

**Method Call**

```cs
    public async Task<Result<CallerResult>> Callers.NotifyCallerConnected(CallerParameters attributes)
```

**CallerParameters**

Parameter  | Type    | Description
---------- | ------- | -----------
**`LineId`**    | `long`  | (required) Line ID 
**`Phone`**    | `string`  | (required) phone number of caller 

**CallerResult**

Parameter  | Type    | Description
---------- | ------- | -----------
`Id`    | `long`  | Caller ID
`ActionVcc`    | `string`  | Action Vcc
`Channel`    | `string`  | A string describing if the waiter expects a `CallBack` or if he will receive a SMS and will `CallIn` again
`ConnectedAt`    | `Nullable<DateTime>`  | Date when the waiter was connected
`CreatedAt`    | `Nullable<DateTime>`  | Date when the waiter was lined up
`EstimatedUpTimeAt`    | `Nullable<DateTime>`  | Date when the waiter called in
`Ewt`    | `Nullable<int>`  | Estimated wait time
`Message`    | `string`  | Message
`NotifiedAt`    | `Nullable<DateTime>`  | Date when the waiter was notified
`Phone`    | `string`  | The callers phone number including country code, e.q. `+40 171 1111 22 33`
`Source`    | `string`  | A string describing the source where the caller came from, e.q. `Widget`, `Phone`
`Token`    | `string`  | Token
`UpdatedAt`    | `Nullable<DateTime>`  | Date when the call was updated
`VirtualQCallerState`    | `string`  | The waiter's state
`WaitTime`    | `Nullable<int>`  | Wait time
`WaitingTimeInSeconds`    | `Nullable<int>`  | Wait time in seconds
`LineId`    | `Nullable<long>`  | The ID of the joined line
`LineName`    | `string`  | The name of the joined line

**API Request**

> http://docs.virtualq.io/#update-a-waiter
 
---
<br>

### Notify that a caller has been transferred
Notify virtualQ that a caller has been transferred to an agent and is now speaking. This information will be displayed in interfaces to the caller (e.g. App, Web), and will be stored for reporting.

If `NotifyCallerConnected` has been called previously, the property `WaitTimeWhenUp` will be calculated by virtualQ and does not need to be supplied.

**Method Call**

```cs
    public async Task<Result<CallerResult>> Callers.NotifyCallerTransferred(NotifyCallerTransferredParameters attributes)
```

**NotifyCallerTransferredParameters**

Parameter  | Type    | Description
---------- | ------- | -----------
**`LineId`**    | `long`  | (required) Line ID 
**`Phone`**    | `string`  | (required) phone number of caller 
`WaitTimeWhenUp` | `Nullable<int>` | time waited before being transferred to agent
`AgentId` | `string` | agent caller was connected with

**CallerResult**

Parameter  | Type    | Description
---------- | ------- | -----------
`Id`    | `long`  | Caller ID
`ActionVcc`    | `string`  | Action Vcc
`Channel`    | `string`  | A string describing if the waiter expects a `CallBack` or if he will receive a SMS and will `CallIn` again
`ConnectedAt`    | `Nullable<DateTime>`  | Date when the waiter was connected
`CreatedAt`    | `Nullable<DateTime>`  | Date when the waiter was lined up
`EstimatedUpTimeAt`    | `Nullable<DateTime>`  | Date when the waiter called in
`Ewt`    | `Nullable<int>`  | Estimated wait time
`Message`    | `string`  | Message
`NotifiedAt`    | `Nullable<DateTime>`  | Date when the waiter was notified
`Phone`    | `string`  | The callers phone number including country code, e.q. `+40 171 1111 22 33`
`Source`    | `string`  | A string describing the source where the caller came from, e.q. `Widget`, `Phone`
`Token`    | `string`  | Token
`UpdatedAt`    | `Nullable<DateTime>`  | Date when the call was updated
`VirtualQCallerState`    | `string`  | The waiter's state
`WaitTime`    | `Nullable<int>`  | Wait time
`WaitingTimeInSeconds`    | `Nullable<int>`  | Wait time in seconds
`LineId`    | `Nullable<long>`  | The ID of the joined line
`LineName`    | `string`  | The name of the joined line

**API Request**

> http://docs.virtualq.io/#update-a-waiter
 
---
<br>
