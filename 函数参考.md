Function References
===================

### Open Elastic Monitoring API


api is based on http(via POST method), data format is [json](http://json.org), rpc is [jsonrpc 1.0](http://www.jsonrpc.org/specification_v1)


url: http://localhost:8001/rgx/api/openem, "id" is always 1

format: {"method": "METHOD_NAME", "params":[param,...], "id": 1}

"id" is always 1

params is an array of parameters. All functions listed here uses the first element only.

example: {"method": "ListSwitch", "params":[{"uid":"a","pwd":"a"}], "id":1}

#### &nbsp; ListSwitch

list relay switches

|arg|type|remark|
|---|---|---|
|uid|string|user id|
|pwd|string|password|
|switchids|array of integer|optional, if no switchids provided, function will return all switches|

return: {"switches": array of switch}

example: {"method": "ListSwitch", "params":[{"uid":"a","pwd":"a", "switchids":[1,2,3]}], "id":1}


&nbsp;


#### &nbsp; OpenSwitch

turn on switches

|arg|type|remark|
|---|---|---|
|uid|string|user id|
|pwd|string|password|
|switchids|array of integers||
|working_seconds|integer|switches working seconds|

return "ok"

example: {"method": "OpenSwitch","params":[{"uid": "a","pwd":"a","switchids":[1,2],"working_seconds":120}],"id":1}


&nbsp;

#### &nbsp; CloseSwitch

turn off switches

|arg|type|remark|
|---|---|---|
|uid|string|user id|
|pwd|string|password|
|switchids|array of integers||

return "ok"

example: {"method": "CloseSwitch","params":[{"uid": "a","pwd":"a","switchids":[1,2]}],"id":1}

&nbsp;


#### &nbsp; AddSchedule

adding a new switch schedule

|arg|type|remark|
|---|---|---|
|uid|string|user id|
|pwd|string|password|
|schedule|Schedule|Schedule Type see [here](https://github.com/ygl-rg/rgx-wiki/wiki/Data-Type-References)|

return: {"switchids": array of integers, "data_tbl":{switchid: array of scheduleids}}

if length of switchids == 0, it means the operation is successful otherwise it means there are conflictions among schedules. Conflicting schedules are stored in data_tbl. 


example: {"method": "AddSchedule", "params": [{"uid":"a","pwd":"a","schedule":{}],"id":1}


&nbsp;


#### &nbsp; RemoveSchedule

removing schedules

|arg|type|remark|
|---|---|---|
|uid|string|user id|
|pwd|string|password|
|scheduleids|array of string||

return "ok"

example: {"method": "RemoveSchedule", "params": [{"uid":"a","pwd":"a","scheduleids":[]],"id":1}


&nbsp;


#### &nbsp; ListSchedule

listing schedules

|arg|type|remark|
|---|---|---|
|uid|string|user id|
|pwd|string|password|
|list_no|string|"all","valid","invalid"|

return: array of schedules

example: {"method": "ListSchedule", "params": [{"uid": "a", "pwd": "a","list_no":"all"}, "id": 1], "id":1}


&nbsp;


#### &nbsp; ListSensor

list sensors

|arg|type|remark|
|---|---|---|
|uid|string|user id|
|pwd|string|password|
|sensorids|array of integer|optional, if no sensors provided, function will return all sensors|

return: {"sensors": array of sensors}

example: {"method": "ListSensor", "params":[{"uid":"a","pwd":"a", "sensorids":[1,2,3]}], "id":1}


&nbsp;


#### &nbsp; FindSensorMinsAvgLog

|field|type|remark|
|---|---|---|
|sensorids|array of integer||
|start_ts|integer||
|stop_ts|integer||
|hours|integer|when use hours, start_ts and stop_ts can be omitted|
|mins_interval|integer|sampling interval (unit: minutes)|

return: {"log_tbl": {sensorid->[log data]}}

definition of log data

|field|type|remark|
|---|---|---|
|cts|integer|created timestamp|
|avg_val|float|average value|
|sensorid|integer||
|data_no|string|sensor data type|
|data_cfg_id|integer|sensor data config id|


due to json requires the key must be string type, so sensorid in log_tbl is a string.

example: {"method": "FindSensorMinsAvgLog", "params": [{"sensorids":[1,2], "hours": 3, "mins_interval": 1}, "id": 1]

> In this example, We are asking system to return last 3 hours data with 1 minutes sampling interval.

&nbsp;

#### &nbsp; ListSwitchActionTrigger

listing switch action trigger

|field|type|remark|
|---|---|---|
|uid|string||
|pwd|string||

return: array of SwitchActionTrigger(no sensors and switches)

example: {"method":"ListSwitchActionTrigger","params":[{"uid":"a","pwd":"a"}],"id":1}

&nbsp;

#### &nbsp; SetSwitchActionTrigger

add/update switch action trigger

|field|type|remark|
|---|---|---|
|uid|string||
|pwd|string||
|trigger|SwitchActionTrigger|see [here](https://github.com/ygl-rg/rgx-wiki/wiki/Data-Type-References)|

return trigger id

example: {"method":"SetSwitchActionTrigger","params":[{"uid":"a","pwd":"a", "trigger":{}}],"id":1}

If the trigger contains an id, system will update the existing trigger.

&nbsp;

#### &nbsp; RemoveSwitchActionTrigger

removing triggers

|field|type|remark|
|---|---|---|
|uid|string||
|pwd|string||
|triggerids|array of integer||

return "ok"

example: {"method":"RemoveSwitchActionTrigger","params":[{"uid":"a","pwd":"a", "triggerids":[1,2]}],"id":1}

&nbsp;

#### &nbsp; GetSwitchActionTrigger

get a trigger with detail info

|field|type|remark|
|---|---|---|
|uid|string||
|pwd|string||
|triggerid|integer||

return SwitchActionTrigger

example: {"method":"GetSwitchActionTrigger","params":[{"uid":"a","pwd":"a", "triggerid":1}],"id":1}




