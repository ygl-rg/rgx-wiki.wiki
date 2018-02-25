Data Type References
===============

### &nbsp; User

|field|type|remark|
|---|---|---|
|id|string||
|password|string||
|uno|string|user type: "root","watcher" and "operator", only "root" and "operator" can switch on/off switches|


&nbsp;


### &nbsp; Switch Relay Switch

|field|type|remark|
|---|---|---|
|id|integer||
|name|string||
|gwid|integer|rx gateway id|
|deviceid|string|zigbee device id|
|status|string|"ON","OFF"(default)|
|remaining_seconds|integer|optional, when status is "ON", remaining_seconds indicate how many seconds left|



### &nbsp; Sensor

|field|type|remark|
|---|---|---|
|id|integer||
|data_no|string|sensor data type|
|name|string||
|val|float|sensor reading value|
|uts|integer|last updated timestamp|
|val_unit|string|sensor value unit|
|val_precision|integer|sensor value precision|
|min_val|float|sensor minimum value|
|max_val|float|sensor maximum value|


### &nbsp; Schedule

|field|type|remark|
|---|---|---|
|id|string||
|local_start_time|string|local start time|
|local_stop_time|string|local stop time|
|start_ts|integer|start timestamp|
|stop_ts|integer|stop timestamp|
|hour|integer|0-12|
|minute|integer|0-59|
|second|integer|0-59|
|prev_run_ts|integer|previous schedule running timestamp, optional|
|next_run_ts|integer|next schedule running timestamp|
|next_run_until_ts|integer|next schedule running timestamp+working_seconds|
|local_next_run_time|string|local next schedule running time|
|action_no|string|always "ON"|
|timezone|string|timezone|
|working_seconds|integer|seconds of turning on switches|
|switchids|array of integers|switches in this schedule|

Schedule is timezone awared. The timezone is retrieved from system config, so please choose the correct timezone otherwise the schedule function might not work correctly.

&nbsp;

### &nbsp; SwitchActionTrigger

|field|type|remark|
|---|---|---|
|id|integer||
|groupid|integer|optional|
|matched_expr|string|matched expression|
|matches|integer|the number of matched_expr returning true|
|start_ts|integer|starting timestamp of trigger, optional|
|stop_ts|integer|stopping timestamp of trigger, optional|
|switches|array of SwitchActionTrigger.Switch||
|sensors|array of SwitchActionTrigger.Sensors||

&nbsp;


definition of SwitchActionTrigger.Switch

|field|type|remark|
|---|---|---|
|switchid|integer||
|action_no|string|"ON" or "OFF"|
|working_seconds|integer|when action_no=="OFF", it will be null|

&nbsp;


definition of SwitchActionTrigger.Sensor

|field|type|remark|
|---|---|---|
|sensorid|integer||
|var_name|string|variable name in matched_expr|


