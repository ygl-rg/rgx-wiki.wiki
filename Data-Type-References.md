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
|-|-|-|
|id|integer|switch id, unique|

> {

> "id": integer,

> "nid": integer 

> "name": string,

> "device_no": string, device type see [here](https://github.com/ygl-rg/rxg-wiki/wiki/Zigbee-Device-Type)

> "vals": array of values, see [here](https://github.com/ygl-rg/rxg-wiki/wiki/Zigbee-Device-Type)

> "uts": updated timestamp

> "uts": latest updated timestamp

> }

nid is network id, every joined network device has a network id.


### &nbsp; DeviceData

> {

> "deviceid": string,

> "vals": array of values

> "cts": timestamp, created time

> }
