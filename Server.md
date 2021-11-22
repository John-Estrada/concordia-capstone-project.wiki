# Techonologies

# API documentation
## Get data from a generic sensor type
GET /api/data/generic
Parameters must be placed in the query string, output is a list of [timestamp, value] pairs with the status of the request and the name of the sensor.
Input:
| Attribute | Type | Required | Description |
| --------- | ---- | -------- | ----------- | 
| sensor    | String | Yes | The type of sensor | 
| start | integer | Yes | start timestamp (ms) |
| end | integer | Yes | end timestamp (ms) |
| device_id | int | yes | id of the device |
| device_name | string | yes | unique name of the device

Output: json
| Attribute | Type |
| - | - |
| values | List \[\[timestamp (int), value (float)\]\]
| sensor | string |
| device_id | int |
| device_name | string |


```
curl -X GET "http://localhost:8000/api/data/generic?sensor=temperature&start=1637105911&end=1637158523&device_id=6&device_name=concordia_greenhouse"
```

Example Output: 
```
{
    values: [[111, 19.2], [112, 20.5], [118, 20.2]],
    sensor: temperature,
    device_id: 6,
    device_name: "concordia_greenhouse",
}

```

## Post data from a generic sensor type 
POST /api/data/generic
Parameters are sent as form values. 
Input: 
| Attribute | Type | Required | Description |
| --------- | ---- | -------- | ----------- | 
| sensor    | String | Yes | The type of sensor | 
| value | float | Yes | value |
| timestamp | int | yes | time the data was collected (in milliseconds) |
| device_id | int | yes | id of the device reporting the data |
| device_name | string | yes | unique name of the device |

Output: 
| Attribute | Type |
| - | - |
| status | string |

## Generate a key for a new device
POST /api/new_device
| Attribute | Type | Required | Description |
| ----------| -------| -------- | ----------- | 

```
curl -X POST -F "sensor=temperature" "value=19.5" http://localhost:8000/api/generic
```

Example Output: 
```
{
    "id": "123",
    "key": "xhRqI6uA8RLbgC6c5ipb92O_PAP2aOEnzG-CY85b8Go"
}
```

## Post target value for a given parameter (for example temperature, pH, motor on/off)
POST /api/target/generic
For user to set the target value that they want, e.g. set the speed of a motor, target temperature, pump speed, etc.
| Attribute | Type | Required | Description | 
| -- | -- | -- | --|
| type | String | Yes | which value you want to change | 
| value | float | Yes | The new target value | 
| device_id | int | yes | the unique id of the device this parameter is for |
| device_name | string | yes | the unique name of the device this is for |

```
curl -X POST -F "type=motor_speed" -F "value=1.0" -F "device_id=6" -F "device_name=concordia_greenhouse" "http://localhost:8000/api/target"
```

## Get target value for a given parameter
GET /api/target/generic
For the arduino to update target values for a given parameter, e.g. see that the user has updated the target motor speed, temperature, etc.
| Attribute | Type | Required | Description | 
| -- | -- | -- | -- |
| sensor | String | Yes | the sensor you want the value for |
| device_id | int | yes | |
| device_name | string | yes | |

## Get a list of available devices
GET /api/devices
For the user to see what devices are available
Input: 
|Attribute|Type|Required|Description|
|-|-|-|-|

Output: 
| Attribute | Type |
|-|-|
| Devices | List \[\[device_name, device_id\]\] |

## Post a new device
POST /api/devices
Input: 
| Attribute | Type | Required |
|-|-|-|
| device_name | string | Yes |

Output: json 
| Attribute | Type |
|-|-|
| status | string |
| device_id | int |
| device_name | string |
| key | AES key |