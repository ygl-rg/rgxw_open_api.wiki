Data Type References
===============

### &nbsp; Group
> {
> "id": string,
> "name": string
> }

### &nbsp; Tracker
> {

> "id": string, usually length is between 8 and 32,

> "name": string, might be empty,

> "name1": string, tracker alias,

> "timezone": string, default value is UTC

> }

### &nbsp; User
> {
> "id": user id/account,
> "groupids": [a list of groupid]
> }

### &nbsp; GroupInfo

> {

> "ids": [a list of groupids],

> "groups": [a list of group objects],

> "group_trackers": {key-> groupid value -> a list of tracker objects binding to this group}

> "features": [a list of features, it is empty]

> }

### &nbsp; TrackerEvent

> {

> "id": string, unique id

> "trackerid": string,

> "gps_time": string, time format "yyyy-MM-ddTHH:mm:ssZ",

> "trace_valid": bool true -> gps data is valid otherwise invalid,

> "time_diff": double, if trace invalid, this field will be absent,

> "lon": double longitude,

> "lat": double latitude,

> "direction": int 0-360 degrees,

> "distance": double distance between two valid points... unit: km,	

> "running": bool indicates whether vehicle is running,

> "acc_on": bool true for acc is on false for acc is off,

> "engine_on": bool true for engine is on false for engine is off,

> "speed": double

> }

&nbsp; Tracker Event has many missing fields. Fields availability depends upon trackers.

