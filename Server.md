# Server

## Techonologies

## API documentation
GET /api/get_generic
| Attribute | Type | Required | Description |
| --------- | ---- | -------- | ----------- | 
| sensor    | String | Yes | The type of sensor | 
| start | integer | Yes | start timestamp (ms) |
| end | integer | Yes | end timestamp (ms) |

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

