## timestamps of events during rocket launches

## Event timestamps From a Launch
#### Get timestamp  of a single launch.
Supply a launch provider using the `company` (see `Company` endpoint) parameter and identify the launch using `flight_number`, `mission_id` or `launch_library_id` query parameter. You can also ommit the `company` parameter by supplying only the `launch_library_id` query parameter.

### Query format

* `https://api.launchdashboard.space/v1/events/{company}?flight_number={flight_number}`
* `https://api.launchdashboard.space/v1/events/{company}?mission_id={mission_id}`
* `https://api.launchdashboard.space/v1/events/{company}?launch_library_id={launch_library_id}`
* `https://api.launchdashboard.space/v1/events?launch_library_id={launch_library_id}`


### Query Parameters

|Param|Sample|Type|Description|
|---|---|---|---|
|company|`spacex`|`string`|The launch provider's name. Used for identification|
|mission_id|`crs-18`|`string`|Identification using the mission name (requires the `company` parameter)|
|flight_number|`26`|`number`|Identification using the flight number from the launch provider's first flight (requires the `company` parameter|
|launch_library_id|`1337`|`number`|Identification using the id used in the launch library API|

### Examples

<u>**Example**</u>

Get all available telemetry from SpaceX's 83rd flight (AMOS-17)

<u>**Query**</u>

`curl -s https://api.launchdashboard.space/v1/events/spacex?flight_number=83 | jq`

<u>**Response**</u>
```javascript
{
  "mission_id": "amos-17",
  "name": "Amos-17",
  "flight_number": 83,
  "launch_library_id": 1388,
  "events": [
    { "key": "maxq", "time": 66 },
    { "key": "throttle_down_start", "time": 45 },
    { "key": "throttle_down_end", "time": 91 },
    { "key": "meco", "time": 169 },
    ...
  ]
}
```