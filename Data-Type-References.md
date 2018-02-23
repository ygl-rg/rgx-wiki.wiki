Data Type References
===============

### &nbsp; User
> {
> "id": string,
> "password": string
> "uno": string
> }

uno: root, watcher and operator. only root and operator can switch on/off switches.

### &nbsp; Switch Relay Switch

|field|type|remark|
|---|---|---|
|id|integer||
|groupid|integer|optional|
|name|string||
|gwid|integer|rx gateway id|
|deviceid|string|zigbee device id|
|status|string|"ON","OFF"(default)|

groupid is optional, if you have your own grouping, this field can be omitted safely.


### &nbsp; Sensor

|field|type|remark|
|---|---|---|
|id|integer|unique|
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
|id|integer|unique|
|data_no|string|sensor data type|
|name|string||
|val|float|sensor reading value|
|uts|integer|last updated timestamp|
|val_unit|string|sensor value unit|
|val_precision|integer|sensor value precision|
|min_val|float|sensor minimum value|
|max_val|float|sensor maximum value|
