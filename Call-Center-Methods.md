These methods are used by the call center to communicate with the virtualQ Service.

### Update line information

Information about the service lines should be send to virtualQ in regular intervals (for example 1 / minute). This information is used to calculate the waiting time for callers. Waiting times are calculated on a per _Line Group_ basis. Therefore the Line Group ID is needed to call this method. All parameters are optional.

**Method Call**

    UpdateLineGroup(line_group_id, {parameters})

**Parameters**

Parameter  | Type    | Description
---------- | ------- | -----------
| `service_agents_count` | integer  | Number of Agents currently active  |
| `service_average_talk_time` | integer | Average Talk or Handling Time  |
| `service_ewt` | integer | Estimated Waiting Time  |
| `service_open` | boolean | Service currently open |
| `service_waiters_count` | integer | Number of callers in waiting field  |
| `service_agent_list` | hash | List of agent IDs for currently active agents |

**API Call**

> http://docs.virtualq.io/#update-a-line-group
   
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

**API Call**

> http://docs.virtualq.io/#show-a-line
  
***

### Line up a caller
When a caller decides to use virtualQ, the call center needs to "line up" the caller with virtualQ. For this purpose the _phone number_ and a _notification channel_ should be passed to virtualQ. Once lined up, the caller is registered with virtualQ and will be notified when up.

**Method Call**

    LineUpCaller(line_id, phone, {parameters})

**Parameters**

Parameter  | Type    | Description
---------- | ------- | -----------
**`line_id`**    | Integer | (Required) The ID of the line to join
**`phone`**     | String  | (Required) The callers phone number including country code, e.q. `+40 171 1111 22 33`
**`channel`**   | String  | (Required) A string describing if the waiter expects a `CallBack` or if he will receive a SMS and will `CallIn` again
`lang`      | String  | A two letter language code, used when sending SMS to the waiter, e.q. `de`, `en`
`properties` | Hash    | used by the service only
`skills`     | Array   | used by the service only
`source`     | String  | A string describing the source where the caller came from, e.q. `Widget`, `Phone`

**API Call**

> http://docs.virtualq.io/#create-a-waiter
  
***

### Verify a caller
A caller who has been notified by SMS will call again and served with the highest priority. However, in order to prevent misuse, the call center should verify with virtualQ if the caller is currently up.

**Method Call**

    VerifyCaller(line_id, phone)

**Parameters**

Parameter  | Type    | Description
---------- | ------- | -----------
`line_id`    | integer  | Line ID 
`phone`    | string  | phone number of caller 


**Response**

| Name | Value |
| ------------- | ------------- |
| `true`  | valid call, serve with priority  |
| `false`  | in-valid call, transfer to waiting field |


**API Call**

> http://docs.virtualq.io/#list-waiters
  
***

### Notify that a caller has connected
After verification virtualQ should be notified that the caller has called in. This information will be displayed in interfaces to the caller (e.g. App, Web), and will be stored for reporting.

**Method Call**

    NotifyCallerConnected(line_id, phone, {parameters})

**Parameters**

Parameter  | Type    | Description
---------- | ------- | -----------
**`line_id`**    | integer  | (required) Line ID 
**`phone`**    | string  | (required) phone number of caller 
**`service_waiter_state`**    | string  | (required) use `Connected` 
`wait_time_when_up` | integer | time waited before being transferred to agent
`agent_id` | string | agent caller was connected with

**API Call**

> http://docs.virtualq.io/#update-a-waiter
 
***

### Notify that a caller has been transferred
Notify virtualQ that a caller has been transferred to an agent and is now speaking. This information will be displayed in interfaces to the caller (e.g. App, Web), and will be stored for reporting.

If `NotifyCallerConnected` has been called previously, the parameter `wait_time_when_up` will be calculated by virtualQ and does not need to be supplied.

**Method Call**

    NotifyCallerTransferred(line_id, phone, {parameters})

**Parameters**

Parameter  | Type    | Description
---------- | ------- | -----------
**`line_id`**    | integer  | (required) Line ID 
**`phone`**    | string  | (required) phone number of caller 
**`service_waiter_state`**    | string  | (required) use `Finished` 
`wait_time_when_up` | integer | time waited before being transferred to agent
`agent_id` | string | agent caller was connected with

**API Call**

> http://docs.virtualq.io/#update-a-waiter
 
***
