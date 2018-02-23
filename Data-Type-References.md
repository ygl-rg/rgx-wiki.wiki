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
|name|string||
|gwid|integer|rx gateway id|
|deviceid|string|zigbee device id|
|status|string|"ON","OFF"(default)|
|remaining_seconds|integer|optional, when status is "ON", remaining_seconds indicated how many seconds left|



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
|id|integer||
|data_no|string|sensor data type|
|name|string||
|val|float|sensor reading value|
|uts|integer|last updated timestamp|
|val_unit|string|sensor value unit|
|val_precision|integer|sensor value precision|
|min_val|float|sensor minimum value|
|max_val|float|sensor maximum value|
