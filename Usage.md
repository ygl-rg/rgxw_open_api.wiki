# HowTo

&nbsp; use any http client to send json encoded body to server and wait for response. Only POST method
is supported.

Examples: 

we want to find some traffic events for the last hour on preah monivong blvd (Phnom Penh)

Python version:

    import requests
    
    import datetime, time
    
    curr = datetime.datetime.utcnow()
    
    past = curr - datetime.timedelta(hours=1)
 
    arg = {"start_ts": time.mktime(past.timetuple()), 
           "stop_ts": time.mktime(curr.timetuple(),
           "coordinates": [[104.9288883805275, 11.530217579716318],
                           [104.93073374032974, 11.530643328432644],
                           [104.9308168888092, 11.530446222625688],
                           [104.92882400751114, 11.530017845528223],
                           [104.92886692285538, 11.530262257081056],
                           [104.9288883805275, 11.530217579716318]]}
    api_key = "your api key"
    resp = requests.post("service_host", json={"method": "GeoFindTrafficEvent", "params": [api_key, arg], "id": 1})
    res = resp.json()
    print res['result'], res['error']

client ought to check result['error']. If nothing happens, result['error'] will always be null otherwise 
there will be a json object which indicates what happened.

Note: the first element of a coordinates array must be the same as the last element otherwise this function won't work.



