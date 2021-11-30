# Techonologies

## Django

## Arduino

# API documentation

## Get data from a generic sensor type

GET /api/data/generic

For the user to view data stored on the server

Input: urlencoded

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

Example Input: 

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

For the arduino to send generic data to the server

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

## Get data from the pH sensor

GET /api/data/ph

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| start | int (timestamp) | yes | timestamp in ms |
| end | int (timestamp) | yes | timestamp in ms |
| device_id | string | yes | unique device id |
| device_name | string | yes | unique device id |

Output: json 
| Attribute | Type | Required | Description |
| - | - | - | - |
| values | list [timestamp (int), value (float)] | 
| sensor | string | 
| device_id | int |
| device_name | string |

## Post data from the pH sensor

POST /api/data/ph

For the arduino to send data to the server

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| value | float | yes | |
| timestamp | int | yes | timestamp in ms |
| device_id | int | yes | unique device id |
| device name | string | yes | unique device name |

Output: json 

| Attribute | Type | 
| - | - |
| success status | string |

## Get data from the conductivity sensor

GET /api/data/conductivity

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| start | int (timestamp) | yes | timestamp in ms |
| end | int (timestamp) | yes | timestamp in ms |
| device_id | string | yes | unique device id |
| device_name | string | yes | unique device id |

Output: json 
| Attribute | Type | Required | Description |
| - | - | - | - |
| values | list [timestamp (int), value (float)] | 
| sensor | string | 
| device_id | int |
| device_name | string |

## Post data from the conductivity sensor

POST /api/data/conductivity

For the arduino to send data to the server

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| value | float | yes | |
| timestamp | int | yes | timestamp in ms |
| device_id | int | yes | unique device id |
| device name | string | yes | unique device name |

Output: json 

| Attribute | Type | 
| - | - |
| success status | string |

## Get data from the temperature sensor

GET /api/data/temperature

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| start | int (timestamp) | yes | timestamp in ms |
| end | int (timestamp) | yes | timestamp in ms |
| device_id | string | yes | unique device id |
| device_name | string | yes | unique device id |

Output: json 
| Attribute | Type | Required | Description |
| - | - | - | - |
| values | list [timestamp (int), value (float)] | 
| sensor | string | 
| device_id | int |
| device_name | string |

## Post data from the temperature sensor

POST /api/data/temperature

For the arduino to send data to the server

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| value | float | yes | |
| timestamp | int | yes | timestamp in ms |
| device_id | int | yes | unique device id |
| device name | string | yes | unique device name |

Output: json 

| Attribute | Type | 
| - | - |
| success status | string |

## Get data from the light sensor

GET /api/data/light

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| start | int (timestamp) | yes | timestamp in ms |
| end | int (timestamp) | yes | timestamp in ms |
| device_id | string | yes | unique device id |
| device_name | string | yes | unique device id |

Output: json 
| Attribute | Type | Required | Description |
| - | - | - | - |
| values | list [timestamp (int), value (float)] | 
| sensor | string | 
| device_id | int |
| device_name | string |

## Post data from the light sensor

POST /api/data/light

For the arduino to send data to the server

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| value | float | yes | |
| timestamp | int | yes | timestamp in ms |
| device_id | int | yes | unique device id |
| device name | string | yes | unique device name |

Output: json 

| Attribute | Type | 
| - | - |
| success status | string |

## Get data from the humidity sensor

GET /api/data/humidity

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| start | int (timestamp) | yes | timestamp in ms |
| end | int (timestamp) | yes | timestamp in ms |
| device_id | string | yes | unique device id |
| device_name | string | yes | unique device id |

Output: json 
| Attribute | Type | Required | Description |
| - | - | - | - |
| values | list [timestamp (int), value (float)] | 
| sensor | string | 
| device_id | int |
| device_name | string |

## Post data from the humidity sensor

POST /api/data/humidity

For the arduino to send data to the server

Input: urlencoded

| Attribute | Type | Required | Description |
| - | - | - | - |
| value | float | yes | |
| timestamp | int | yes | timestamp in ms |
| device_id | int | yes | unique device id |
| device name | string | yes | unique device name |

Output: json 

| Attribute | Type | 
| - | - |
| success status | string |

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

## Get target value for a given parameter

GET /api/target/generic

For the arduino to update target values for a given parameter, e.g. see that the user has updated the target motor speed, temperature, etc.

Input: urlencoded

| Attribute | Type | Required | Description | 
| -- | -- | -- | -- |
| parameter | String | Yes | the parameter we want a value for |
| device_id | int | yes | |
| device_name | string | yes | |

Output: json

| Attribute | Type |
| - | - |
| parameter | string |
| device_id | int |
| device_name | string |
| value | float |

## Post target value for temperature

POST /api/target/temperature

For user to set the target value that they want, e.g. set the speed of a motor, target temperature, pump speed, etc.

Input: urlencoded 

| Attribute | Type | Required | Description | 
| -- | -- | -- | --|
| value | float | Yes | The new target value | 
| device_id | int | yes | the unique id of the device this parameter is for |
| device_name | string | yes | the unique name of the device this is for |

Output: json 
| Attribute | Type |
| success status | string |

## Get target value for temperature

GET /api/target/temperature

For the arduino to update target values for a given parameter, e.g. see that the user has updated the target motor speed, temperature, etc.

Input: urlencoded

| Attribute | Type | Required | Description | 
| -- | -- | -- | -- |
| device_id | int | yes | |
| device_name | string | yes | |

Output: json

| Attribute | Type |
| - | - |
| device_id | int |
| device_name | string |
| value | float |

## Post target value for humidity

POST /api/target/humidity

For user to set the target value that they want, e.g. set the speed of a motor, target temperature, pump speed, etc.

Input: urlencoded 

| Attribute | Type | Required | Description | 
| -- | -- | -- | --|
| value | float | Yes | The new target value | 
| device_id | int | yes | the unique id of the device this parameter is for |
| device_name | string | yes | the unique name of the device this is for |

Output: json 
| Attribute | Type |
| success status | string |

## Get target value for humidity

GET /api/target/humidity

For the arduino to update target values for a given parameter, e.g. see that the user has updated the target motor speed, temperature, etc.

Input: urlencoded

| Attribute | Type | Required | Description | 
| -- | -- | -- | -- |
| device_id | int | yes | |
| device_name | string | yes | |

Output: json

| Attribute | Type |
| - | - |
| device_id | int |
| device_name | string |
| value | float |

## Post target value for light level

POST /api/target/light

For user to set the target value that they want, e.g. set the speed of a motor, target temperature, pump speed, etc.

Input: urlencoded 

| Attribute | Type | Required | Description | 
| -- | -- | -- | --|
| value | float | Yes | The new target value | 
| device_id | int | yes | the unique id of the device this parameter is for |
| device_name | string | yes | the unique name of the device this is for |

Output: json 
| Attribute | Type |
| success status | string |

## Get target value for light level

GET /api/target/light

For the arduino to update target values for a given parameter, e.g. see that the user has updated the target motor speed, temperature, etc.

Input: urlencoded

| Attribute | Type | Required | Description | 
| -- | -- | -- | -- |
| device_id | int | yes | |
| device_name | string | yes | |

Output: json

| Attribute | Type |
| - | - |
| device_id | int |
| device_name | string |
| value | float |

## Post target value for motor

POST /api/target/motor

For user to set the target value that they want, e.g. set the speed of a motor, target temperature, pump speed, etc.

Input: urlencoded 

| Attribute | Type | Required | Description | 
| -- | -- | -- | --|
| value | float | Yes | The new target value | 
| device_id | int | yes | the unique id of the device this parameter is for |
| device_name | string | yes | the unique name of the device this is for |

Output: json 
| Attribute | Type |
| success status | string |

## Get target value for motor

GET /api/target/motor

For the arduino to update target values for a given parameter, e.g. see that the user has updated the target motor speed, temperature, etc.

Input: urlencoded

| Attribute | Type | Required | Description | 
| -- | -- | -- | -- |
| device_id | int | yes | |
| device_name | string | yes | |

Output: json

| Attribute | Type |
| - | - |
| device_id | int |
| device_name | string |
| value | float |

## Post target value for depth sensor

POST /api/target/depth

For user to set the target value that they want, e.g. set the speed of a motor, target temperature, pump speed, etc.

Input: urlencoded 

| Attribute | Type | Required | Description | 
| -- | -- | -- | --|
| value | float | Yes | The new target value | 
| device_id | int | yes | the unique id of the device this parameter is for |
| device_name | string | yes | the unique name of the device this is for |

Output: json 
| Attribute | Type |
| success status | string |

## Get target value for depth sensor

GET /api/target/depth

For the arduino to update target values for a given parameter, e.g. see that the user has updated the target motor speed, temperature, etc.

Input: urlencoded

| Attribute | Type | Required | Description | 
| -- | -- | -- | -- |
| device_id | int | yes | |
| device_name | string | yes | |

Output: json

| Attribute | Type |
| - | - |
| device_id | int |
| device_name | string |
| value | float |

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
| key | AES key |# Techonologies

## Generate a key for a new device
POST /api/new_device
| Attribute | Type | Required | Description |
| ----------| -------| -------- | ----------- | 

```
curl -X POST -F "sensor=temperature" "value=19.5" http://localhost:8000/api/new_device
```

Example Output: 
```
{
    "id": "123",
    "key": "xhRqI6uA8RLbgC6c5ipb92O_PAP2aOEnzG-CY85b8Go"
}
```