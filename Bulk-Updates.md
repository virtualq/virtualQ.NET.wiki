Methods to Update Lines and Line Groups in Bulk

### Update line information

Information about the service lines should be send to virtualQ in regular intervals (for example 1 / minute). This information is used to calculate the waiting time for callers. Waiting times are calculated on a per *Line Group* basis. Therefore the *Line Group ID* is needed to call this method. All properties in the parameter `attributes` are optional.

**Method Call**

```cs
    public async Task<Result> UpdateLineGroup(long lineGroupId, UpdateLineGroupParameters attributes)
```

**UpdateLineGroupParameters**

Property  | Type    | Description
---------- | ------- | -----------
| `ServiceEwt` | `Nullable<int>` | Estimated Waiting Time  |
| `ServiceCallersCount` | `Nullable<int>` | Number of callers in waiting field  |
| `ServiceAverageTalkTime` | `Nullable<int>` | Average Talk or Handling Time  |
| `ServiceAgentsCount` | `Nullable<int>`  | Number of Agents that could answer the call  |
| `ServiceAgentList` | `IEnumerable<string>` | List of agent IDs that could answer the call |
| `ServiceOpen` | `Nullable<bool>` | Service currently open |

**API Request**

> http://docs.virtualq.io/#update-a-line-group
   
---
<br>