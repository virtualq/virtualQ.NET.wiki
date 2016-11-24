These methods are used by the call center to communicate with the virtualQ Service.

### Update Line Information

Information about the service lines should be send to virtualQ in regular intervals (for example 1 / minute). This information is used to calculate the waiting time for callers. Waiting times are calculated on a per _Line Group_ basis. Therefore the Line Group ID is needed to call this method. All parameters are optional.

**Method Call**

    UpdateLineGroup(line_group_id, {parameters})

**Parameters**

| Name | Value |
| ------------- | ------------- |
| `service_agents_count`  | Number of Agents currently active  |
| `service_average_talk_time`  | Average Talk or Handling Time  |
| `service_ewt`  | Estimated Waiting Time  |
| `service_open`  | Service currently open - true/false  |
| `service_waiters_count`  | Number of callers in waiting field  |
   
***

### Check if virtualQ is active
In order to offer virtualQ to callers in a service line, the call center should check if virtualQ is currently active for that line. virtualQ could be active or in-active for several reasons, for example the current expected waiting time, the number of agents present, or if the service is closed. The following method queries virtualQ about the state of the service.

**Method Call**

    IsVirtualQActive?(line_id)

**Response**

| Name | Value |
| ------------- | ------------- |
| `true`  | active  |
| `false`  | in-active |

***



### Line up a caller

### Verify a caller

### Notify that a caller has connected


***

***
