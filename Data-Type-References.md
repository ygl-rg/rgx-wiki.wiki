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
|id|integer|switch id, unique|
|groupid|integer|optional|
|name|string||
|gwid|integer|rx gateway id|
|deviceid|string|zigbee device id|
|status|string|"ON","OFF"(default)|


### &nbsp; DeviceData

> {

> "deviceid": string,

> "vals": array of values

> "cts": timestamp, created time

> }
