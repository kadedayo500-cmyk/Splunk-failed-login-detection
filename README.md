# Splunk Failed Login Detection

Splunk search to detect successful logins after repeated failures, using simulated authentication logs.

> Status: tested in Splunk on 14 sample events.

## Search

```
source="authentication_logs.csv"
| stats count(eval(event_id=4625)) AS failures earliest(eval(if(event_id=4625,_time,null()))) AS first_failure latest(eval(if(event_id=4624,_time,null()))) AS last_success BY source_ip, username
| where failures>=5 AND last_success>first_failure
| convert ctime(first_failure) ctime(last_success)
```

## Result

One match: the `admin` account had 5 failed logins starting at 08:10:12, then a successful login at 08:16:01 from the same source IP.

MITRE ATT&CK: T1110 (Brute Force)

![Splunk detection result](Screenshot%202026-12-30%20223138.png)

## Limitations

This does not limit the time window or require all failures to come before the success.
