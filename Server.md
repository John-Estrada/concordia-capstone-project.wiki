# Techonologies

# API documentation
## Get data from a generic sensor type
GET /api/generic
| Attribute | Type | Required | Description |
| --------- | ---- | -------- | ----------- | 
| sensor    | String | Yes | The type of sensor | 
| start | integer | Yes | start timestamp (ms) |
| end | integer | Yes | end timestamp (ms) |

```
curl -X GET -F "sensor=temperature" -F "start=1637100935447" -F "end=1637102935447" http://localhost:8000/api/generic
```

Example Output: 
```
{
    "type": "temperature",
    "values": [19.2, 22.3, 22.1, 20.5]
}
```

## Post data from a generic sensor type 
POST /api/generic
| Attribute | Type | Required | Description |
| --------- | ---- | -------- | ----------- | 
| sensor    | String | Yes | The type of sensor | 
| value | float | Yes | value |


```
curl -X POST -F "sensor=temperature" -F "start=1637100935447" -F "end=1637102935447" http://localhost:8000/api/generic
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

