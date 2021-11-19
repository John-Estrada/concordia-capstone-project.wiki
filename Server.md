# Techonologies

# API documentation
## Get data from a generic sensor type
GET /api/generic
Parameters must be placed in the query string, output is a list of [timestamp, value] pairs with the status of the request and the name of the sensor.
| Attribute | Type | Required | Description |
| --------- | ---- | -------- | ----------- | 
| sensor    | String | Yes | The type of sensor | 
| start | integer | Yes | start timestamp (ms) |
| end | integer | Yes | end timestamp (ms) |

```
curl -X GET "http://localhost:8000/api/generic?sensor=temperature&start=1637105911&end=1637158523"
```

Example Output: 
```
{
    "status": "success", 
    "results": [["2021-11-17T08:20:37.806Z", "19.50"], ["2021-11-17T08:20:54.473Z", "19.50"], ["2021-11-17T08:20:59.264Z", "19.50"], ["2021-11- 
    17T09:14:36.066Z", "32.50"]], 
    "sensor": "temperature"
}

```

## Post data from a generic sensor type 
POST /api/generic
Parameters are sent as form values. 
| Attribute | Type | Required | Description |
| --------- | ---- | -------- | ----------- | 
| sensor    | String | Yes | The type of sensor | 
| value | float | Yes | value |


```
curl -X POST -F "sensor=temperature" -F "value=32.50" "http://localhost:8000/api/generic"
```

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
POST /api/target
For user to set the target value that they want, e.g. set the speed of a motor, target temperature, pump speed, etc.
| Attribute | Type | Required | Description | 
| -- | -- | -- | --|
| value_type | String | Yes | which value you want to change | 
| value | float | Yes | The new target value | 

```
curl -X POST -F "value_type=motor_speed" -F "value=1.0" http://localhost:8000/api/target
```

## Get target value for a given parameter
GET /api/target
For the arduino to update target values for a given parameter, e.g. see that the user has updated the target motor speed, temperature, etc.
| Attribute | Type | Required | Description | 
| -- | -- | -- | -- |
| sensor | String | Yes | the sensor you want the value for |
|