# Splunk Failed Login Detection

Splunk search to detect successful logins after repeated failures, using simulated authentication logs.

> Status: in progress. The search has not yet been tested.

## Search

```
source="*authentication_logs.csv"
| stats count(eval(EventID=4625)) AS failures earliest(eval(if(EventID=4625,_time,null()))) AS first_failure latest(eval(if(EventID=4624,_time,null()))) AS last_success BY SourceIP, Username
| where failures>=5 AND last_success>first_failure
```

## Limitation

This does not limit the time window or require all failures to come before the success.
