API References
===================

### Tenant API

#### &nbsp; GeoFindTrafficEvents

> format: {"method": "GeoFindTrafficEvents", "params": [api_key, arg], "id": 1}

> return: a list of TrafficEvent

> arg -> {"start_ts": timestamp, "stop_ts": timestamp, "coordinates":[[lon, lat], ...]}

> arg["coordinates"] is the exterior coordinates of a polygon which usually represents a zone, a part of

> a road or similar things.



 