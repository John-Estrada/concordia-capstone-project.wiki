# Server

## Techonologies

## API documentation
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

POST /api/add_device
| Attribute | Type | Required | Description |
| ----------| -------| -------- | ----------- | 
| Device ID | int | yes | device id | 

