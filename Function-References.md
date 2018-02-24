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

return: {"sensorids": [], "log_tbl": {sensorid->[log data]}, "sensors_tbl":{sensorid->sensor},
         "ts_series": series of timestamp}

> format: {"method": "FindSensorMinsAvgLog", "params": [{"deviceids":[], "hours": integer, "mins_interval": integer}, "id": 1]

> return: {"sensorids":[], "log_tbl": {sensorid->[mins data,...]},
           "sensors_tbl": {sensorid->sensor tbl}, "ts_series": [series of timestamp]}

> this function returns last specified hours sensor average record with sepecified minutes interval.
> sensor id herein refers to device id.

> example (python): 

> resp = requests.post(url, json={"method": "FindSensorMinsAvgLog", "params": [{"deviceids": ["0121221","1212111"], "hours": 24, "mins_interval": 5}], "id": 1})

> res = resp.json()

> print res['result'], res['error']

> in this example, We are asking for system returning last 24 hours data with 5 minutes interval.